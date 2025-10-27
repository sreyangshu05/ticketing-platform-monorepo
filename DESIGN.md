# DESIGN.md

## Pricing Algorithm Implementation and Design Choices

The pricing engine is designed to ensure ticket prices reflect real-time market signals, driving optimal revenue and fair availability. The algorithm calculates ticket prices dynamically based on three weighted signals: proximity to the event date (time-based), recent booking velocity (demand-based), and remaining inventory (inventory-based). Each rule’s adjustment is tunable through environment variables, enabling flexible business policies without code modifications.

- **Time-Based Adjustment:** Prices increase as the event draws nearer, with significant jumps within the last 7 days and especially in the final 24 hours. This motivates early purchases while capitalizing on last-minute urgency.
- **Demand-Based Adjustment:** If more than 10 bookings occur in the past hour, price rises 15%. This allows the platform to capitalize on surging demand, helping prevent rapid sellouts and ensuring momentum reflects in pricing.
- **Inventory-Based Adjustment:** If fewer than 20% of tickets remain, pricing increases by 25%. This leverages scarcity, encouraging purchases as availability dwindles.
- **Combinatorial Weights:** Each adjustment is multiplied by its configurable weight, then summed and applied to the base price. The system always enforces a user-defined price floor and ceiling to prevent extreme volatility.

The design focused on testability and determinism: given the same context, the output is always identical. Price logic lives in a dedicated `pricingEngine.ts` for independent unit testing and prospective improvements.

## Solving the Concurrency Problem

A core challenge was preventing overselling under heavy concurrent bookings. This is solved by using **database transactions with row-level locking** in the booking API route. When a booking request begins, the relevant event row is fetched with a `FOR UPDATE` clause, ensuring that only one booking flow can decrement ticket inventory for that event at a time. While inside the transaction, available tickets are checked explicitly. Only if sufficient tickets remain is the booking inserted and the inventory decremented—all as one atomic operation. Competing requests must wait or fail, guaranteeing no overselling. If two users attempt to book the last remaining ticket simultaneously, only one will succeed; the other receives a clear error response. This solution is robust and database-agnostic, requiring no distributed cache or queue.

## Monorepo Architecture Decisions

The project is structured as a **turborepo monorepo**, organizing code into logical workspaces:
- `apps/api`: The backend API, built with Express and TypeScript.
- `apps/web`: The Next.js 15 frontend app using App Router.
- `packages/database`: Drizzle ORM schema and db logic, shared by API and tools.
- `packages/ui`, `eslint-config`, and `typescript-config`: Shared UI primitives, lint, and tsconfig definitions.

This structure promotes maximal code sharing, standardized practices, and rapid iteration. Using workspace protocols for local packages allows instant updates across apps and packages.

## Trade-offs Made

- **Chose Express over NestJS** for backend simplicity and speed, accepting fewer builtin features (e.g., DI, guards) for lower friction and lighter dependencies.
- **Database Logic** is tightly coupled to PostgreSQL/Drizzle for row-level locks; switching providers would require adjusting the concurrency code.
- **No Redis caching** or async queuing: all pricing and bookings are real-time. This keeps the implementation simple but could limit scalability under extreme load.
- **No payment integration** keeps flows minimal but is not production-ready for real transactions.

## Improvements with More Time

- **Implement Redis/Memcached caching** for pricing and availability to reduce database hits under heavy traffic.
- **Build a more formal pricing rules engine,** supporting rich JSON-based configurations for business teams.
- **Add observability/metrics** (e.g., price change events, failed bookings reasons).
- **Internationalization and accessibility testing** on the frontend.
- **More advanced anti-scalping/abuse controls** such as rate limiting, IP bans, or transaction monitoring.

The current design is robust for assignment purposes and provides a strong foundation for future scaling and feature expansion.
