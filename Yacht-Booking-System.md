# Yacht Booking System

## Table of Contents
1. [Requirements](#requirements)
2. [Modules](#modules)
3. [Architecture](#architecture)
4. [Database Design](#database-design)
5. [Layer Connections](#layer-connections)

## Requirements

### Overview
The Yacht Booking System enables users to search, compare, and book yachts for various purposes such as sailing, fishing, and water sports. The system includes user registration, yacht selection, booking management, and payment integration.

### Functional Requirements
1. **User Authentication and Authorization**
   - Users can sign in using email or social networking credentials.
   - Boat owners can log in via OTP verification sent to their mobile or email.

2. **Yacht Booking Process**
   - **Multiple Boat Types**: Users can select different types of yachts based on their needs.
   - **Schedule Booking**: Users can schedule their bookings and view basic yacht information.
   - **Instant Booking**: Users can book yachts instantly for urgent requirements.
   - **Manage Bookings**: Users can manage and track their bookings.
   - **Fare Calculator**: Users can calculate fare charges based on the distance.
   - **Payments and Receipts**: Integrated digital payment systems for secure transactions.
   - **Notifications and Alerts**: Users receive notifications for booking confirmations, app updates, and payment transfers.
   - **Tracking and Security**: Real-time location tracking and sharing for enhanced security.
   - **Passenger Management**: Users can specify the number of passengers and select appropriate yachts.
   - **Booking Cancellation**: Users can cancel bookings as needed.
   - **Ratings and Reviews**: Users can rate and review their experiences.

### Non-Functional Requirements
1. **Reliability**
   - High reliability with redundancy and failover mechanisms to minimize downtime and data loss.

2. **Scalability**
   - Cloud-based infrastructure supporting horizontal and vertical scaling.

3. **Security**
   - Robust security measures including encryption, access controls, and regular security audits.

4. **Usability**
   - User-friendly interface for web and mobile applications.

## Modules

### User Panel
- **Simple Login**: Users can sign in using email or social networking credentials.
- **Multiple Boat Types**: Select boats for different purposes such as water sports, sailing, fishing.
- **Schedule Booking**: View yacht information and schedule bookings.
- **Book Now**: Instant booking for urgent needs.
- **Manage Bookings**: Track and manage all confirmed bookings.
- **Fare Calculator**: Calculate fare charges based on distance.
- **Payments and Receipts**: Secure payment integration with receipts.
- **Notifications and Alerts**: Receive booking confirmations, updates, and alerts.
- **Tracking and Security**: Real-time location tracking and sharing.
- **Select Number of Passengers**: Specify the number of passengers and select appropriate yachts.
- **Cancel a Booking**: Cancel upcoming bookings if needed.
- **Ratings and Reviews**: Provide feedback on services.
- **Select Coastal Location**: Specify coastal locations for yacht rentals.

### Boat Owner Panel
- **Login**: Sign in with OTP verification.
- **Accept/Reject User Requests**: Manage booking requests.
- **Manage Captain Details**: Manage captains' profiles and experience.
- **Manage Boat Types**: Manage various types of boats for different purposes.
- **Set Hourly Rates**: Specify boat rental rates and fare charges.
- **Manage Earnings**: Track earnings on a weekly or monthly basis.

### Admin Panel
- **Dashboard**: Manage users and boat owners.
- **Boat Management**: Monitor and assign boats.
- **Customer Management**: Monitor user activity and manage profiles.
- **Payment Manager**: Manage payment gateways, details, and commissions.
- **Reporting and Analytics**: Generate reports for business insights.
- **Manage Availability**: Update boat availability based on bookings.
- **Manage Fares/Location-Based Charges**: Set fare structures and location-based charges.

### Advanced Features
- **Assign Captains**: Users can book captains along with yachts.
- **In-App Communication**: Voice/video call communication with captains.
- **Weather Check**: Real-time weather updates for safe sailing.
- **Interactive Statistics**: Real-time reports for managing business processes.
- **Operational Zone Setup**: Customize services for specific areas with high booking rates.
- **Payment Gateway**: Multiple payment options including net banking, eWallet, credit/debit cards.
- **Geolocation Integration**: Real-time GPS navigation and optimized routes.
- **Cloud-Based**: Secure data storage and management on cloud servers.
- **Promo Codes and Offers**: Regular promotions to engage users.
- **Rental Cost Calculator**: Calculate rental costs based on location, time, and date.

## Architecture

### Overview
The architecture of the Yacht Booking System ensures high reliability, scalability, and security.

![image](https://github.com/Batch22-Training/wiki/assets/43884208/ba4cd62d-c206-45b1-9f7a-59fd6ad72f68)

### Layers
1. **Presentation Layer**
   - **Web Application (UI/UX)**
   - **Mobile Application (UI/UX)**

2. **Business Logic Layer**
   - **User Panel**
   - **Boat Owner Panel**
   - **Admin Panel**

3. **Data Access Layer**
   - **Entity Framework Core**
   - **Repository Pattern**

4. **Database**
   - **SQL Server**
### Data flow
![image](https://github.com/Batch22-Training/wiki/assets/43884208/8ec2522d-899a-4082-9eb5-2896dcdf14a3)


## Database Design

### Overview
The database schema includes tables and relationships necessary to support the Yacht Booking System's functionality.

![Database Diagram](link-to-your-database-diagram.png)

### Tables
- **Users**
- **Roles**
- **Boats**
- **Bookings**
- **Passengers**
- **Payments**
- **Reviews**
- **Notifications**
- **SupportRequests**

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

You can copy and paste this markdown content into your GitHub Pages to set up the documentation.