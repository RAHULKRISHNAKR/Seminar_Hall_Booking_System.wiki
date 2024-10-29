# **Welcome to the Seminar_Hall_Booking_System wiki!**

### **Project Repository**
GitHub: [RAHULKRISHNAKR/Seminar_Hall_Booking_System](https://github.com/RAHULKRISHNAKR/Seminar_Hall_Booking_System)

---

## **Table of Contents**
1. [Project Overview](#project-overview)
2. [Features](#features)
3. [System Architecture](#system-architecture)
4. [Setup and Installation](#setup-and-installation)
5. [Database Design](#database-design)
6. [API Endpoints](#api-endpoints)
7. [Frontend Pages](#frontend-pages)
8. [Admin Dashboard](#admin-dashboard)
9. [Technologies Used](#technologies-used)
10. [Future Enhancements](#future-enhancements)

---

### **1. Project Overview**
The Seminar Hall Booking System is designed to streamline and automate the process of booking seminar halls for clubs, teachers, and administrators. It allows authorized users to log in, check the availability of seminar halls, make bookings, and view booking summaries. Administrators have additional controls, including the ability to approve or deny bookings.

---

### **2. Features**
- **User Authentication:** Club members and teachers can log in to book halls; admins have a separate login for approvals.
- **Booking Functionality:** Users can book seminar halls by selecting the desired date and time.
- **Approval System:** Admins review booking requests and can approve or deny them.
- **Automatic Approval:** Bookings are auto-approved if not reviewed within 24 hours.
- **Cancellation Feature:** Users can cancel their bookings.
- **Availability Overview:** Users can see hall availability before making bookings.

---

### **3. System Architecture**
The project uses a **three-layer architecture**:
- **Frontend:** HTML, CSS, JavaScript for the user interface.
- **Backend:** Node.js/Express handles the server-side logic and API routes.
- **Database:** MySQL stores booking, user, and availability data.

---

### **4. Setup and Installation**

#### **Prerequisites**
- Install [Node.js](https://nodejs.org/).
- Install [MySQL](https://dev.mysql.com/downloads/installer/).

#### **Database Configuration**
1. Create a MySQL database and import the necessary tables from the `database.sql` file.
2. Update your `db.js` file in the project to configure the MySQL connection:
   ```javascript
   const mysql = require('mysql');
   const db = mysql.createConnection({
       host: 'localhost',
       user: 'your_username',
       password: 'your_password',
       database: 'your_database_name'
   });
   ```

#### **Installation Steps**
1. Clone the repository:
   ```bash
   git clone https://github.com/RAHULKRISHNAKR/Seminar_Hall_Booking_System.git
   cd Seminar_Hall_Booking_System
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the server:
   ```bash
   node server.js
   ```
4. Access the system at `http://localhost:3000`.

---

### **5. Database Design**
#### **Tables**
- **Users:** Stores user information, such as role (club, teacher, or admin).
- **Bookings:** Manages booking records, including event details and booking statuses.
- **SeminarHalls:** Stores information about available seminar halls.
- **Availability:** Tracks available/unavailable slots for seminar halls.
- **Approvals:** Handles the admin approval/denial process for bookings.

---

### **6. API Endpoints**
The system uses RESTful endpoints for its functionalities.

| Method | Endpoint                      | Description                           |
|--------|--------------------------------|---------------------------------------|
| GET    | `/booked_halls`               | Fetches all booked seminar halls.     |
| POST   | `/login`                      | Logs in a user or admin.              |
| POST   | `/book`                       | Books a seminar hall.                 |
| POST   | `/admin/approve/:id`          | Approves a booking request.           |
| POST   | `/admin/deny/:id`             | Denies a booking request.             |
| DELETE | `/cancel/:bookingId`          | Cancels a booking.                    |

---

### **7. Frontend Pages**
#### **Login Page (index.html)**
- Users and admins log in.
- Users input club name (or teacher ID) and password.
- Admins access the admin panel through a separate login option.

#### **Booking Page (book_seminar_hall.html)**
- Allows users to select the seminar hall, date, and time for booking.
- Displays confirmation upon successful booking.

#### **Booked Halls Page (booked_halls.html)**
- Displays a list of all currently booked seminar halls.
- Users can review their bookings here.

#### **Booking Summary Page**
- After booking, users see a summary confirming booking details.

---

### **8. Admin Dashboard**
#### **Dashboard (admin_dashboard.html)**
- Displays a table with all pending booking requests.
- Admins can approve or deny requests, with changes reflected in real-time.
- The dashboard auto-refreshes bookings periodically for up-to-date information.

#### **Approve/Deny Functionality**
- Clicking **Approve** or **Deny** for each booking sends a request to the server to update booking status.

---

### **9. Technologies Used**
- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Node.js, Express
- **Database:** MySQL
- **Hosting (optional):** Heroku (or local server)

---

### **10. Future Enhancements**
Consider adding these features to extend functionality:
- **Email Notifications:** Notify users upon booking approval, denial, or auto-approval.
- **Mobile-Responsive Design:** Make the interface more accessible for mobile users.
- **Calendar View:** Provide a calendar view to check hall availability at a glance.
- **Multi-Hall Booking:** Allow users to book multiple halls for the same event.
- **Automated Testing:** Set up tests to verify booking and approval workflows.

---

### **Appendix: Code Samples**

#### **Database Connection (db.js)**
```javascript
const mysql = require('mysql');
const db = mysql.createConnection({
    host: 'localhost',
    user: 'your_username',
    password: 'your_password',
    database: 'seminar_booking'
});

db.connect(err => {
    if (err) throw err;
    console.log("MySQL Connected...");
});

module.exports = db;
```

#### **Booking API (server.js)**
```javascript
app.post('/book', (req, res) => {
    const { eventName, date, startTime, endTime, clubId } = req.body;
    const query = `INSERT INTO Bookings (event_name, date, start_time, end_time, club_id) VALUES (?, ?, ?, ?, ?)`;
    db.query(query, [eventName, date, startTime, endTime, clubId], (err, result) => {
        if (err) {
            console.error("Error creating booking:", err);
            res.status(500).json({ message: "Failed to book seminar hall." });
        } else {
            res.json({ message: "Booking created successfully!" });
        }
    });
});
```

---