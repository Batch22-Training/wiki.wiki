# Architecture

The architecture of the Truck Booking System will be based on a layered architecture using .NET. The primary layers include:

* Presentation Layer: Handles the user interface and user experience.

* Business Logic Layer: Manages business rules and logic.

* Data Access Layer: Interacts with the database for CRUD operations.

* Database: Stores all the data related to users, bookings, shipments, etc.

![image](https://github.com/Batch22-Training/wiki/assets/43884208/082b6a14-6410-4902-b094-10229f57a05b)

# Database diagram

 
![image](https://github.com/Batch22-Training/wiki/assets/43884208/9d8b013e-e8b1-44c8-aaa7-202f5c729cb7)

Certainly! Below is the structured content for a GitHub Wiki page, which includes the requirements and architecture of the Truck Booking System in .NET, divided into different modules, and also includes diagrams for the architecture and database.

---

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

![Architecture Diagram](link-to-your-architecture-diagram.png)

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

## Database Diagram

### Overview
The database schema includes tables and relationships necessary to support the Truck Booking System's functionality.

![Database Diagram](link-to-your-database-diagram.png)

### Tables
- **Carriers**
- **Drivers**
- **Shippers**
- **Trucks**
- **Bookings**
- **Reviews**
- **Admins**
- **Notifications**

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

You can copy and paste this markdown content into the GitHub Wiki page to set up the documentation.
