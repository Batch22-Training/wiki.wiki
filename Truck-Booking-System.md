# Truck Booking System

## Table of Contents
1. [Requirements](#requirements)
2. [Modules](#modules)
3. [Architecture](#architecture)
4. [Database Diagram](#database-diagram)
5. [Layer Connections](#layer-connections)



## Requirements

### Overview
The Truck Booking System is designed to manage the scheduling and booking of trucks for various shipping needs. It aims to streamline the process for carriers, drivers, and shippers through a robust .NET application.

### Functional Requirements
1. **User Authentication and Authorization**
   - Users can register as carriers, drivers, or shippers.
   - Admin users can manage system settings and user roles.

2. **Booking Management**
   - Shippers can create and manage bookings.
   - Drivers can accept or reject bookings.
   - Carriers can manage their fleet and bookings.

3. **Fleet Management**
   - Carriers can add, update, or remove trucks from their fleet.
   - Track the status and capacity of trucks.

4. **Notification System**
   - Users receive notifications for booking updates, status changes, and other alerts.

5. **Review and Rating System**
   - Shippers can rate and review their booking experience.
   - Reviews are associated with specific bookings.

### Non-Functional Requirements
1. **Scalability**
   - The system should handle an increasing number of users and bookings without performance degradation.

2. **Security**
   - Ensure data protection through secure authentication, authorization, and data encryption.

3. **Usability**
   - Provide a user-friendly interface for web and mobile applications.

### User flow
![image](https://github.com/Batch22-Training/wiki/assets/43884208/abfc2f7a-e0d4-4133-be0c-05b5a1ebaf43)

## Modules

### Carrier Module
- Manage fleet information
- View and manage bookings

### Driver Module
- Accept or reject bookings
- Update booking status

### Shipper Module
- Create and manage bookings
- View booking history and status

### Admin Module
- Manage users and roles
- Oversee system settings

## Architecture

### Overview
The architecture of the Truck Booking System is designed using a layered approach, ensuring a clear separation of concerns and enhancing maintainability.

![image](https://github.com/Batch22-Training/wiki/assets/43884208/c151a875-9f11-4a09-908e-0db18a4888a8)


### Layers
1. **Presentation Layer**
   - **Web Application (UI/UX)**
   - **Mobile Application (UI/UX)**

2. **Business Logic Layer**
   - **Carrier Module**
   - **Driver Module**
   - **Admin Module**

3. **Data Access Layer**
   - **Entity Framework Core**
   - **Repository Pattern**

4. **Database**
   - **SQL Server**

### Data flow
![image](https://github.com/Batch22-Training/wiki/assets/43884208/029f798c-3bd4-469b-bb57-226ff12a8703)


## Database Diagram

### Overview
The database schema includes tables and relationships necessary to support the Truck Booking System's functionality.

![image](https://github.com/Batch22-Training/wiki/assets/43884208/20e07005-a3a1-42f8-ad39-486b2f203417)


### Tables
- **User**
- **Role**
- **Trucks**
- **Bookings**
- **Payment**
- **Passengers**
- **Reviews**
- **Notifications**
- **Supports**


## Layer Connections

### Overview
This diagram shows how different layers of the system interact with each other.

![Layer Connections Diagram](link-to-your-layer-connections-diagram.png)

### Connections
1. **Presentation Layer to Business Logic Layer**
   - User requests and UI interactions are sent from the Presentation Layer to the Business Logic Layer for processing.

2. **Business Logic Layer to Data Access Layer**
   - Business rules and logic processed in the Business Logic Layer interact with the Data Access Layer to perform data operations.

3. **Data Access Layer to Database**
   - The Data Access Layer directly interacts with the Database to perform CRUD operations.

---

Make sure to replace the placeholder text "link-to-your-architecture-diagram.png" and "link-to-your-database-diagram.png" with the actual URLs or paths to your images stored in the GitHub repository.
