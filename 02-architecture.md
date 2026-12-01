# BU-COS 209 – Second Assignment
## System Architecture (Member Two)

### 1. Shape-of-System Decision and Rationale

The delivery service will use a **Monolithic Architecture**.

This means that all the major parts of the system will be developed and managed as one application. These include customer registration, placing orders, assigning delivery riders, tracking deliveries and managing payments.

We chose this architecture because it is simple to develop, easy to manage and suitable for a small project. It will also make it easier for our team to test and maintain the system.

### 2. Database Decision and Hosting Plan

The system will use **MySQL** as its database.

MySQL is a popular relational database used to store and organise information. It is suitable for our delivery service because the system needs to store related information such as:

- Customer details.
- Delivery addresses.
- Order information.
- Delivery riders' details.
- Payment records.
- Delivery status.

The database will be hosted on a cloud-based hosting platform. This will allow the application to access stored information online without depending on one computer.

### 3. Buy vs. Build Strategy

The delivery service will use a combination of features developed by our team and existing third-party services.

**Features to Build:**

1. Customer registration and login.
2. Placing and managing delivery orders.
3. Assigning orders to delivery riders.
4. Tracking delivery status.
5. Managing customer information.

**Services to Buy or Integrate:**

1. **Google Maps API:** To help display locations and provide delivery directions.
2. **Payment Gateway:** To process online payments securely.
3. **Email/SMS Service:** To send customers order confirmations and delivery updates.

We chose this approach because developing every feature from scratch would take more time and resources. Using existing services will make development easier while allowing our team to focus on the main delivery operations.

### Conclusion

The delivery service will use Monolithic Architecture, MySQL as its database and a combination of internally developed features and third-party services. These decisions will make the system easier to develop, manage and maintain.