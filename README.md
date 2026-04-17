# 🚚 QuickLoad: A Real-Time Smart Booking Platform

Welcome to the official repository for **QuickLoad**, an integrated web-based logistics management system designed to streamline transportation services by connecting customers, drivers, and administrators on a single, seamless digital platform. 

> **Tagline:** Logistics Reimagined. Mobility Simplified. The digital bridge for India's transportation network.

---

## 📑 Table of Contents
1. [Project Overview](#-project-overview)
2. [Team Details](#-team-details)
3. [Key Features](#-key-features)
4. [System Architecture](#-system-architecture)
5. [Technology Stack](#-technology-stack)
6. [Database Schema](#-database-schema)
7. [Installation & Setup](#-installation--setup)
8. [Testing & Security](#-testing--security)
9. [Future Scope](#-future-scope)
10. [Academic Details](#-academic-details)

---

## 📖 Project Overview

The rapid growth of urbanization and e-commerce has significantly increased the demand for efficient and reliable logistics and transportation services. Traditional systems rely on manual coordination, phone-based bookings, and fragmented communication, leading to delays and lack of transparency. 

**QuickLoad** addresses these challenges by offering a unified platform where:
* **Customers** can book vehicles, select pickup/drop locations, calculate accurate fares, and track shipments in real-time.
* **Driver Partners** can register, verify their documents securely, manage their trips, and track their daily earnings.
* **Administrators** have complete oversight through a centralized dashboard to monitor bookings, verify driver applications, and analyze revenue trends.

---

## 👥 Team Details

We are a team of Bachelor of Technology students specializing in Computer Science and Engineering from the **Kalasalingam Academy of Research and Education**.

### 🎓 Developers
| Name | Register Number | Role / Contribution |
| :--- | :--- | :--- |
| **Boppana Rohith** | 99220041454 | Team Lead & Implementation |
| **Bachula Yaswanth Babu** | 99220041445 | Backend Logic & Integration |
| **Anisetty Sai Prajwin** | 99220041438 | Database Design & Management |
| **Yerla Vinayasree** | 99220041423 | Frontend Development & UI/UX |

### 👨‍🏫 Project Supervisor
* **Project Supervisor:** Mr. N. R. Sathis Kumar (Assistant Professor, Dept. of CSE).
* **Project Coordinators:** Dr. T. Manikumar & Mr. N.R. Sathiskumar.
* **Head of Department:** Dr. R. Raja Subramanian.

---

## 🚀 Key Features

### 1. Customer Service Module
* **Secure Authentication:** User registration with OTP-based email verification.
* **Smart Vehicle Selection:** Choose vehicles based on load weight capacity and service category.
* **Dynamic Fare Estimation:** Automatic calculation based on distance and vehicle type.
* **Live Tracking:** Real-time shipment/trip tracking with dynamic status updates.

### 2. Driver Partner Module
* **Multi-Step Onboarding:** Structured registration capturing personal info, vehicle details, and bank account setup.
* **Document Verification:** Secure upload of Driving License, Aadhaar Card, PAN Card, and Vehicle RC in PDF format.
* **Trip Management:** Interface to accept or decline live trip requests.
* **Earnings Dashboard:** Real-time summary of daily and lifetime earnings, completed trips, and active status.

### 3. Admin Dashboard
* **Application Review:** Verify and approve/reject pending driver applications and documents.
* **Live Monitoring:** Track active trips, monitor customers, and manage assigned vehicles.
* **Revenue Analytics:** Graphical insights into booking trends, total revenue, and platform usage.

---

## 🏗 System Architecture

QuickLoad follows a highly scalable **Three-Layer Architecture**:

1. **Presentation Layer (UI):** Built with HTML5, CSS3, and JS. Handles responsive user interactions across Customer, Driver, and Admin portals.
2. **Application / Business Layer:** Powered by Python (Flask). Manages routing, booking validation, fare calculation logic, driver assignment, and real-time status updates.
3. **Data Management Layer:** Handled by MySQL. Ensures structured and relational storage of all platform data with strict normalization.

---

## 🛠 Technology Stack

### Frontend
* **HTML5 & CSS3:** Page structuring and responsive design.
* **JavaScript:** Dynamic DOM manipulation and client-side validation.

### Backend
* **Python:** Core programming language.
* **Flask Framework:** Lightweight web framework for RESTful API development and routing.

### Database
* **MySQL:** Relational database for robust, ACID-compliant data storage.
* **MySQL Connector:** For seamless Python-Database communication.

### APIs & Integrations
* **Google Maps API / OpenStreetMap:** For reverse geocoding, distance calculation, and route visualization.
* **Email Services:** For OTP generation and automated user notifications.

### Security
* **Bcrypt:** For secure, one-way password hashing.
* **Flask Sessions:** For role-based access control and session management.

---

## 🗄 Database Schema

The system utilizes a highly relational database model to maintain data integrity.

| Table Name | Primary Key | Foreign Keys | Key Attributes |
| :--- | :--- | :--- | :--- |
| **CUSTOMER** | `Customer_ID` | None | Name, Email, Phone, Address, Password |
| **DRIVER** | `Driver_ID` | None | Name, Contact, License_No, Bank_Details, Status |
| **VEHICLE** | `Vehicle_ID` | `Driver_ID` | Vehicle_Type, Registration_No, Capacity |
| **BOOKING** | `Booking_ID` | `Customer_ID`, `Driver_ID` | Pickup, Drop, Goods_Type, Distance, Fare, Status |
| **PAYMENT** | `Payment_ID` | `Booking_ID` | Payment_Method, Status, Amount, Transaction_Date |
| **ADMIN** | `Admin_ID` | None | Username, Password, Role |


## 🚀 Project Screenshots

---

### 🏠 Customer Home Page
<img width="948" height="517" alt="image" src="https://github.com/user-attachments/assets/b64707bc-deb3-49b6-8490-60e089f008b2" />


**Description:**  
This screen represents the main dashboard displayed after successful user login. It confirms proper session handling and provides quick access to booking, profile, and trip features.

---

### 📦 Vehicle Booking Form
<img width="949" height="535" alt="image" src="https://github.com/user-attachments/assets/1fb694f9-9897-4823-bc1c-559f51163c63" />


**Description:**  
Users can enter pickup and drop locations, specify load details, and select vehicle types. The system dynamically calculates fare using distance and load parameters.

---

### 🗺️ Vehicle Selection with Route Map
<img width="949" height="515" alt="image" src="https://github.com/user-attachments/assets/e3d68104-1ee8-4417-83da-17a40b8ad298" />


**Description:**  
Displays interactive map visualization using Leaflet with pickup and drop markers. It validates route rendering and distance-based logistics functionality.

---

### 👤 Customer Profile
<img width="947" height="510" alt="image" src="https://github.com/user-attachments/assets/51301b00-e45f-42cf-bee7-80cbf5ea1b80" />


**Description:**  
Shows user details such as name, email, and contact information retrieved securely from the database.

---

### 📑 Customer Bookings
<img width="948" height="508" alt="image" src="https://github.com/user-attachments/assets/445fd585-6add-453b-9502-b0273810b4da" />


**Description:**  
Displays all bookings made by the user along with their statuses like pending, ongoing, or completed.

---

### 🧾 Tax Invoice
<img width="578" height="501" alt="image" src="https://github.com/user-attachments/assets/fdcce0da-7022-4732-a53a-78492c47213d" />


**Description:**  
Generates invoice details after trip completion, ensuring transparency in pricing and billing.

---

### 🚚 Driver Registration Page
<img width="948" height="519" alt="image" src="https://github.com/user-attachments/assets/30a14db2-6e53-449e-a0b4-390bc1e01c46" />


**Description:**  
Allows drivers to register by submitting personal details, vehicle information, and documents for verification.

---

### 🔐 Driver Login Interface
<img width="848" height="500" alt="image" src="https://github.com/user-attachments/assets/b2c2bc1f-a141-4c50-b7f9-022968a6c479" />


**Description:**  
Secure login page for drivers with authentication and role-based access control.

---

### 📊 Driver Dashboard
<img width="947" height="513" alt="image" src="https://github.com/user-attachments/assets/fbab4535-361a-4a29-ac94-975dc9eaf527" />


**Description:**  
Provides drivers with trip requests, status updates, and navigation options.

---

### 📥 Driver Trip Requests
<img width="949" height="509" alt="image" src="https://github.com/user-attachments/assets/69ec373d-585f-4c3b-8764-63af546b736d" />


**Description:**  
Shows available trip requests for drivers, validating real-time booking allocation.

---

### 📍 Driver Trips Page
<img width="949" height="517" alt="image" src="https://github.com/user-attachments/assets/adb9769b-37b9-471e-82ff-e7a4bf98917f" />


**Description:**  
Displays trips categorized into accepted, ongoing, and completed stages.

---

### 🚛 Manage Vehicles
<img width="948" height="516" alt="image" src="https://github.com/user-attachments/assets/5570bc90-f431-45c6-ad45-44370167b2d7" />


**Description:**  
Drivers can manage vehicle details including type, capacity, and approval status.

---

### 💰 Driver Earnings
<img width="949" height="517" alt="image" src="https://github.com/user-attachments/assets/5a340e46-ef89-4955-9d1a-798b9cc47140" />


**Description:**  
Shows earnings summary based on completed trips and fare calculations.

---

### 👨‍✈️ Driver Profile
<img width="948" height="511" alt="image" src="https://github.com/user-attachments/assets/ffe074c0-ce13-4de3-8d9b-0f9fbb9c6d1b" />


**Description:**  
Displays driver information including verification status and account details.

---

### 🔑 Admin Login Interface
<img width="841" height="504" alt="image" src="https://github.com/user-attachments/assets/e4b492d8-67e7-4c6b-9739-e5112c993125" />


**Description:**  
Secure login page for administrators to access system controls.

---

### 📊 Admin Dashboard
<img width="949" height="520" alt="image" src="https://github.com/user-attachments/assets/26590cc8-cdde-47c8-b62b-8d24bb1d9f10" />


**Description:**  
Central control panel for monitoring users, drivers, trips, and overall system activity.

---

### 📋 Driver Applications (Admin)
<img width="949" height="512" alt="image" src="https://github.com/user-attachments/assets/5f78cb83-6d2e-4b89-9782-2cfc41278397" />


**Description:**  
Admins can review, approve, or reject driver applications with document verification.

---

### ⚙️ Manage Drivers & Vehicles
<img width="949" height="511" alt="image" src="https://github.com/user-attachments/assets/36488894-b703-4cea-9d03-a6873be9d307" />


**Description:**  
Allows admins to manage registered drivers and vehicles efficiently.

---

### 👥 Manage Customers
<img width="948" height="515" alt="image" src="https://github.com/user-attachments/assets/a42e60cb-2c2f-4193-81f9-08f71b9247df" />


**Description:**  
Displays customer records and enables administrative control over user accounts.

---

### 📦 Manage Trips
<img width="947" height="512" alt="image" src="https://github.com/user-attachments/assets/0aecd89f-f245-445b-8df3-eb6ecf1ff0e2" />


**Description:**  
Admin panel to monitor all trips, bookings, and their statuses.

---

### 👨‍💻 Manage Developers
<img width="939" height="548" alt="image" src="https://github.com/user-attachments/assets/8ae2207a-a251-401b-99cb-c1c5c4849777" />


**Description:**  
Displays project team or developer information within the system interface.

---
