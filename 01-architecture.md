# Delivery Service Architecture 

## 1. Architectural Layers and Steps

Our system uses a layered architecture. Each layer has one job.

| Layer | Job | Technology |
|---|---|---|
| Presentation | What customers and riders see and use | Web or mobile app |
| Application (business logic) | Receives requests and applies the rules | Node.js with Express |
| Data | Stores and retrieves information | PostgreSQL |

**Steps when a customer places an order:**

1. The customer enters the pickup and delivery addresses in the app.
2. The app sends the request to the backend.
3. The backend checks that the customer is logged in and the details are valid.
4. The backend calculates the delivery price.
5. The order is saved in the database.
6. A rider is assigned to the order.
7. The backend sends a confirmation to the app.

## 2. Backend Components

| Component | Responsibility |
|---|---|
| Routes | Direct each request to the correct controller |
| Middleware | Checks login and validates input before processing |
| Controllers | Receive requests and send responses |
| User service | Manages customer and rider profiles |
| Order service | Creates and manages orders |
| Pricing service | Calculates delivery fees |
| Rider service | Assigns riders to orders |
| Tracking service | Updates delivery status |
| Payment service | Connects to Paystack and records payments |
| Notification service | Sends SMS messages and push notifications |
| Database access | Reads from and writes to PostgreSQL |

## 3. Why We Chose This Technology

**Backend: Node.js with Express**

- It uses JavaScript, so one language can serve both the app and the backend.
- Express is simple and suitable for beginners.
- Node.js handles many requests that wait on the database or other services, such as status updates.
- It has many ready-made packages and learning resources.

**Database: PostgreSQL**

- Users, orders, riders and payments are related, which suits a relational database.
- It helps keep order and payment records accurate.
- It is free and open source.
