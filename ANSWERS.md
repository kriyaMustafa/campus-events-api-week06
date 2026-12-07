# Week 6 answers

## 1. DELETE idempotence

Yes, DELETE is still idempotent because repeating the same request leaves the resource absent, which is the same final state as after the first request. The second request returning 404 reports that the resource was already gone; idempotence does not require every response to be identical.

## 2. CORS and curl

The browser blocks the Vue app from reading the response because the API on port 3000 is a different origin from the Vue app on port 5173, and the API has not allowed that origin through CORS headers. `curl` can read it because it is not a browser and does not enforce the browser same-origin policy.

## 3. Dependency injection

Nest creates `EventsService` while it builds the module dependency graph, then injects that instance into `EventsController` and `BookingsService`. Because `EventsModule` exports the provider and is imported by `BookingsModule`, one shared `EventsService` instance is used by both consumers in the application.

## 4. Server-owned fields

`ValidationPipe` with `forbidNonWhitelisted: true` rejects the request because `booked` is not a property in `CreateEventDto` (and `id` is not either). Without that option, `whitelist: true` would silently remove `booked`, so the client could not set it but would not receive an error for sending it.

## 5. Booking seat rule

The not-enough-seats check belongs in `BookingsService` because it is a business rule that must run for every client, regardless of whether the request comes from Vue, curl, or another program. Keeping the check in the service also lets the seat update and booking creation happen together, preventing clients from bypassing the rule or leaving the data partially updated.
