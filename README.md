# ecom-payment-be

Payment service for the ecom platform. It is a **simulated payment gateway** that works like Stripe or
Razorpay, so the full checkout flow works locally without a real provider or real card data.

- Spring Boot 3.4, Java 21, PostgreSQL (`ecom_payment` database)
- Port **8083**
- Publishes `payment.processed` to Kafka (event classes come from [`ecom-events`](../ecom-events))

## Payment flow

```
1. order-be      ──POST /api/payments/intents──►  payment-be    creates an intent and returns clientSecret
2. frontend      embeds GET /api/payments/intents/{id}/widget in an iframe (the card form)
3. widget page   ──POST /api/payments/intents/{id}/confirm──►  payment-be
4. payment-be    ──PUT /api/orders/{id}/pay──►  order-be        marks the order paid
                 ──Kafka payment.processed──►  notification-be
5. widget page   tells the parent page the result via postMessage
```

The payment service serves the card form itself, so the frontend never builds or touches the card
fields. That keeps the frontend out of card-data handling, the same way a real gateway's hosted fields do.

## API

| Method | Path | Called by | Purpose |
|---|---|---|---|
| POST | `/api/payments/intents` | order-be | Create a payment intent for an order (amount, currency `INR`) |
| GET | `/api/payments/intents/{id}/widget` | browser (iframe) | Card-entry page for that intent |
| POST | `/api/payments/intents/{id}/confirm` | the widget page | Confirm the payment |

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `SPRING_DATASOURCE_URL` / `_USERNAME` / `_PASSWORD` | none | Postgres connection |
| `ORDER_SERVICE_URL` | `http://localhost:8082` | order-be. In Docker, set it to `http://ecom-order-be:8082`, or the service will call itself. |
| `KAFKA_BOOTSTRAP_SERVERS` | `localhost:9092` | Kafka |
| `CORS_ALLOWED_ORIGIN` | `http://localhost:3000` | Frontend origin |
| `SPRING_JPA_HIBERNATE_DDL_AUTO` | `update` | Hibernate creates or updates tables on startup |

## Running it

```bash
docker compose up -d --build ecom-payment-be   # from the local stack folder
docker compose logs -f ecom-payment-be
```

The Docker build copies `ecom-events` from the parent folder, so build from the stack root (compose does
this). From an IDE, install `ecom-events` into your local Maven repository first.

## Before using a real provider

- Use only the provider's **sandbox/test** keys locally, and keep them in environment files, never in the repo.
- Its call to `PUT /api/orders/{id}/pay` sends no credential, and order-be accepts it without one.
  Add service-to-service authentication, or verify the provider's signed webhooks, before going live.
- Never log or store card numbers. With a real provider, card data should only ever reach the
  provider's hosted fields.
