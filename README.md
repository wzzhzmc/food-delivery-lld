# Design Food Delivery System LLD: Requirements, Service Split, Design Patterns, and the Concurrency Trap That Fails Most Candidates (With Code Walkthrough)

The winning answer to a food delivery system LLD question follows a predictable shape: three roles, two subsystems with an Order Manager in between, four design patterns in fixed positions, and an order state machine protected by transition guards plus atomic driver acquisition. Interviewers in machine coding rounds don't grade you on inventing something novel. They grade you on whether you hit those five pieces, in order, without freezing when they ask "what happens if two orders grab the same driver at the same time?"

This article walks through the full framework with concrete code decisions, then closes with a structured prep option for people who want to drill this round properly.

> **Quick pick for interview prep:** if you're prepping machine coding rounds specifically, AlgoMonster's Pro plan bundles a dedicated Low-Level Design course with its pattern-based DSA system (~48 templates, 300 curated problems). The current pricing shows **Pro Yearly at $99/year and Pro Lifetime at $189 one-time**, both listed at 50% off, with a free plan for sampling the content. 👉 [Check AlgoMonster Pro's current plans](https://algo.monster/subscribe?fpr=li69)

## AlgoMonster plans at a glance

| Plan | What you get | Price | Billing | Buy |
| --- | --- | --- | --- | --- |
| Free | Free content only, limited AI usage | $0 | N/A | [Open the free plan](https://algo.monster?fpr=li69) |
| Pro Yearly | Full Pro: ~48 templates, 300 curated problems, Low-Level Design course, company question banks, AI assistant, Discord | $99/year (listed at 50% off) | Annual | [Start Pro Yearly](https://algo.monster/subscribe?fpr=li69) |
| Pro Lifetime | Same content as Pro Yearly, plus free updates, paid once | $189 one-time (promotional price) | Lifetime | [Get Pro Lifetime](https://algo.monster/subscribe?fpr=li69) |

Three caveats before you pay: there is **no monthly plan** (full access means at least a year up front), AlgoMonster's own pages have disagreed on the yearly price at times ($119 in one blog post vs. $99 on the pricing page), and prices move with seasonal sales, so treat whatever you see as that day's price. Partner courses like Quant SWE Interview Prep are sold separately.

## Start with the requirements, not the class diagram

The functional requirements split cleanly across three roles, and listing them out loud in the first five minutes buys you time and structure:

- **User:** search dishes and restaurants, add items to a cart, apply coupons, choose a delivery address, place or cancel orders, pay by credit card or wallet, and see real-time status updates (accepted, picked up, delivered) plus order history.
- **Restaurant:** register, maintain the menu, view incoming orders, and accept or reject them based on kitchen capacity.
- **Delivery agent:** view assigned pickup and drop-off tasks and look up past deliveries by ID.

The non-functional requirement that actually changes your design is **high concurrency**. Orders and deliveries run simultaneously, and driver assignment has to optimize delivery time using proximity and current load. Everything else is negotiable; this one drives the locking and state machine work later.

## Split into two subsystems, then draw an information line

A common mistake is dumping every entity into one giant service layer. A cleaner split divides the system into a **food subsystem** (menus, restaurant availability, order contents) and a **delivery subsystem** (agent assignment, tracking), with an **Order Manager** as the orchestrator between them.

The design judgment worth stating explicitly: each subsystem should only receive the data it needs. The delivery subsystem has no reason to know what dishes are in the order. The food subsystem doesn't need the customer's address. And since requirements evolve (tomorrow you might want restaurants to call customers for feedback, or let agents bundle multiple orders), the data payloads passed between them should be structured for extension, not hardcoded to today's needs.

## Place the four design patterns where interviewers expect them

**Strategy pattern** appears twice, and pointing that out scores well:

1. **Driver assignment.** A `DeliveryAssignmentStrategy` interface isolates matching logic from the order lifecycle, so you can swap algorithms at runtime:

java
interface DeliveryAssignmentStrategy {
    Driver findDriver(Order order, List<Driver> drivers);
}

class NearestDriverStrategy implements DeliveryAssignmentStrategy { /* min distance */ }

class HighestRatedDriverStrategy implements DeliveryAssignmentStrategy {
    Driver findDriver(Order order, List<Driver> drivers) {
        double maxRating = 0;
        Driver selected = null;
        for (Driver d : drivers) {
            if (d.isAvailable()) {
                double dist = d.getLocation().distanceTo(order.getRestaurantLocation());
                if (dist < 10.0 && d.getRating() > maxRating) {  // within 10km limit
                    maxRating = d.getRating();
                    selected = d;
                }
            }
        }
        return selected;
    }
}


2. **Pricing and coupons.** A `PricingStrategy` computes delivery fees (a base strategy might do flat fee + distance × rate, with a `SurgePricing` variant wrapping it and multiplying by 1.5). Coupons follow the same shape: a percentage coupon with a max-discount cap, a fixed-amount coupon that never exceeds the bill, both checked against an expiration date.

**Observer pattern** handles live status broadcasting. Customer alert listeners and restaurant kitchen dashboards subscribe to an order and react to transitions, which keeps notification behavior open for extension without touching order logic (the Open-Closed Principle, worth naming out loud).

**Command pattern** fits cart operations (add/remove items) and order operations (place/cancel), each command as its own object.

**Singleton and Factory** round it out: a `RestaurantManager` or `DriverPool` as a singleton (or per-region pools if you want to discuss scale), and a factory for constructing restaurant objects. For chain restaurants, be ready to draw the line between modeling each branch as its own object versus introducing a `RestaurantChain` parent. Interviewers don't need one right answer; they need to see you make a call.

## The state machine and the double-assignment trap

This is where most candidates lose the round. Define an order status enum with a strict sequence:

java
enum OrderStatus { PLACED, CONFIRMED, PREPARING, PICKED_UP, DELIVERED }


Enumerations vary across implementations (some add `READY_FOR_PICKUP` or `CANCELLED`), and that's fine. What matters is the **transition guard**: only allow forward movement one step at a time, so no order jumps from `PLACED` straight to `PICKED_UP`.

java
class Order {
    private final String id;
    private OrderStatus status = OrderStatus.PLACED;
    private Driver assignedDriver;
    private final List<OrderObserver> observers = new CopyOnWriteArrayList<>();
    private final ReentrantLock lock = new ReentrantLock();

    void updateStatus(OrderStatus next) {
        lock.lock();
        try {
            if (next.ordinal() != this.status.ordinal() + 1) {
                throw new IllegalStateException("Invalid transition from " + status + " to " + next);
            }
            this.status = next;
            observers.forEach(o -> o.onOrderStatusChanged(id, next));
        } finally {
            lock.unlock();
        }
    }
}


The concurrency question then follows naturally: two orders race for the same driver. The fix is **atomic acquisition** on the driver object. `candidate.acquire()` flips an `isAvailable` flag under a lock in one atomic step. If it succeeds, assign the driver and advance the order to `CONFIRMED`. If it fails, push the order into an assignment queue for retry. A full six-step flow, stated in this order, is exactly what the interviewer wants to hear:

1. `placeOrder(restaurantId, restaurantLocation)` instantiates an order in `PLACED` and attaches observers.
2. Invoke the matching strategy: `findDriver(order, activeDrivers)`.
3. The strategy picks the closest or highest-rated available driver.
4. Attempt `candidate.acquire()`.
5. On success, assign the driver and advance to `CONFIRMED`; on failure, queue for retry.
6. Kitchen prepares, driver advances `PREPARING` → `PICKED_UP` → `DELIVERED`.

Use `ConcurrentHashMap` for the orders map and `CopyOnWriteArrayList` for driver lists so iteration stays safe under concurrent writes.

For a fuller pricing-orchestration extension, the OrderManager can also validate inventory before computing cost, apply the coupon, generate a pricing breakdown (items cost, delivery fee, discount, total), then hand off to a payment gateway stub, cancelling and notifying the user on payment failure. Scheduling is another common variant: `ImmediateOrder` and `ScheduledOrder` extending a base `Order` class.

## Storage and API, in one paragraph

Even in an LLD round, one sentence on persistence signals seniority. Use a relational store (PostgreSQL or MySQL) for entities needing ACID guarantees (users, restaurants, orders, driver KYC data) and a document or cache layer (MongoDB or Redis) for activity logs, real-time order status, menu caching, and sessions, with a message queue decoupling order placement, driver assignment, and payment events. On the API side, expect to sketch endpoints like `POST /api/v1/orders`, `GET /api/v1/orders/{orderId}/status`, and `POST /api/v1/delivery/assign`, with order fields covering subtotal, delivery fee, tax, tip, addresses, and timestamps.

## Declare your boundaries before the interviewer asks

Three "draw the line" moments separate passing candidates from strong ones:

- **Out-of-scope declaration.** Say up front: no real SMS gateway integration (no Twilio or Sinch) and no real card-clearing payment gateway (no Stripe or bank settlement). Stubs only.
- **The add-on question.** Is an extra cheese or a Pepsi a dish add-on or a standalone product? If the cola can be ordered by itself, that changes your class model. Raising it unprompted reads as design maturity.
- **When your tables change.** If the interviewer says "restaurant rejects the order," know whether that's a new status, a cancellation path, or a reassignment loop.

## Turning this into a repeatable skill

One worked example doesn't survive a real interview; you need the patterns to fire without conscious effort. AlgoMonster structures prep exactly that way: a pattern-first curriculum with a flowchart that maps any problem to its template, ~48 reusable code templates, 300 curated problems, speedrun drills, and a dedicated **Low-Level Design course covering object-oriented and system design for non-algorithm rounds**, all bundled with the Pro plan alongside LLM fundamentals and AI interview practice. User sentiment from community threads is generally positive on the templates specifically, with several reviewers describing it as a textbook they pair with LeetCode practice rather than a replacement for it. If you prefer assembling prep yourself, a free path exists too (public LLD write-ups plus self-made templates), it just takes considerably longer.

The pricing math is simple: at $99/year, the $189 lifetime plan pays for itself if you keep it past two renewals. If your interview is within a few months, yearly is enough. 👉 [See the full Pro plan breakdown](https://algo.monster/subscribe?fpr=li69)

## Which choice fits which reader

- **Interview in the next two to three months, just need machine coding structure:** this article's framework plus the free AlgoMonster tier or free public write-ups may honestly be enough.
- **Want structured pattern drilling including LLD:** Pro Yearly at $99 covers it without overcommitting.
- **Prepping across multiple rounds or planning long-term use (LLD, LLM, agentic workflows):** Pro Lifetime at $189 avoids renewals entirely.

Before clicking buy, confirm two things on the checkout page: the live price (AlgoMonster's own pages have shown different figures at different times) and the refund terms, since no published refund policy was verifiable at the time of writing. 👉 [Open AlgoMonster's plans page](https://algo.monster?fpr=li69)
