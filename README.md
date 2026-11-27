# Smart Hospital Appointment Management System

## Project Overview

The **Smart Hospital Appointment Management System** is a web-based application designed to simplify and digitize the hospital appointment management process.

The system provides a centralized platform where patients can search for doctors, check their availability, book appointments, and manage their appointment history. Doctors can manage their schedules, view upcoming appointments, and access relevant patient information. Administrators can manage doctors, patients, departments, and appointments through an administrative dashboard.

The application aims to reduce manual paperwork, minimize patient waiting times, prevent appointment scheduling conflicts, and improve the overall efficiency of hospital operations.

---

## Objectives

- Provide an easy-to-use online hospital appointment booking platform.
- Reduce patient waiting time and administrative workload.
- Improve doctor schedule and availability management.
- Maintain secure patient and appointment records.
- Prevent duplicate appointment bookings.
- Provide centralized management for hospital administrators.
- Improve communication between patients and healthcare providers.

---

## Features

### 1. Patient Module

- Patient Registration and Login.
- Secure User Authentication.
- View Available Doctors.
- Search Doctors by Name and Specialty.
- View Doctor Profiles and Consultation Details.
- Check Available Appointment Slots.
- Book Hospital Appointments.
- Cancel Appointments.
- View Upcoming and Previous Appointments.
- Manage Personal Profile Information.

### 2. Doctor Module

- Secure Doctor Login.
- View Personal Dashboard.
- View Scheduled Appointments.
- Manage Daily Availability.
- Accept or Reject Appointment Requests.
- Update Appointment Status.
- View Relevant Patient Information.
- Maintain Appointment History.

### 3. Admin Module

- Admin Authentication.
- Manage Doctor Accounts.
- Manage Patient Accounts.
- Add and Manage Hospital Departments.
- Manage Appointments.
- Monitor Overall Appointment Activities.
- View System Statistics.
- Generate Appointment Reports.

---

## System Architecture

The application follows a three-tier architecture consisting of the presentation layer, application layer, and database layer.

```text
+--------------------------------+
|          USER LAYER            |
|                                |
|   Patient | Doctor | Admin     |
+--------------------------------+
                |
                v
+--------------------------------+
|       PRESENTATION LAYER       |
|                                |
|       React.js Frontend        |
|                                |
|       HTML5 | CSS3             |
|       JavaScript | Bootstrap   |
+--------------------------------+
                |
                v
+--------------------------------+
|        APPLICATION LAYER       |
|                                |
|       Python Django            |
|                                |
|       Django REST Framework     |
|                                |
|       Authentication           |
|       Appointment Management   |
|       Doctor Management        |
|       Patient Management       |
+--------------------------------+
                |
                v
+--------------------------------+
|         DATABASE LAYER         |
|                                |
|          PostgreSQL            |
|                                |
|       Django ORM                |
+--------------------------------+
```

### Architecture Components

- **Presentation Layer:** Provides an interactive user interface using React.js.
- **Application Layer:** Handles business logic, authentication, appointment scheduling, and API requests using Django.
- **Database Layer:** Stores and manages application data using PostgreSQL.

---

## Technologies Used

### Frontend

| Technology | Purpose |
|---|---|
| React.js | Building interactive user interfaces |
| HTML5 | Webpage structure |
| CSS3 | Styling and layouts |
| JavaScript | Frontend functionality |
| Bootstrap / Tailwind CSS | Responsive UI components |

### Backend

| Technology | Purpose |
|---|---|
| Python | Backend programming language |
| Django | Backend web framework |
| Django REST Framework | Developing REST APIs |
| Django ORM | Database operations |
| JWT Authentication | Secure API authentication |

### Database

| Technology | Purpose |
|---|---|
| PostgreSQL | Relational database management |
| SQL | Database queries and operations |

### Development Tools

- Visual Studio Code / PyCharm
- PostgreSQL
- pgAdmin
- Postman
- Git & GitHub
- Python Virtual Environment

---

## Database Design

The application uses PostgreSQL to maintain structured and relational data.

### Main Database Tables

| Table | Description |
|---|---|
| Users | Stores login credentials and user roles |
| Patients | Stores patient personal information |
| Doctors | Stores doctor profiles and professional details |
| Departments | Stores hospital department information |
| Doctor_Availability | Maintains doctor availability and time slots |
| Appointments | Stores patient appointment details |
| Prescriptions | Stores prescriptions associated with appointments |

### Database Relationships

- A patient can book multiple appointments.
- A doctor can have multiple appointments.
- A department can have multiple doctors.
- Each appointment belongs to one patient and one doctor.
- An appointment can have an associated prescription.
- A doctor can have multiple availability slots.

---

## Installation and Setup

### Prerequisites

Install the following software before running the application:

- Python 3.11 or later.
- Node.js and npm.
- PostgreSQL.
- Visual Studio Code or PyCharm.
- Git.

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/smart-hospital-appointment-management-system.git

cd smart-hospital-appointment-management-system
```

### Step 2: Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment.

Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install django djangorestframework psycopg2-binary djangorestframework-simplejwt django-cors-headers
```

Run database migrations:

```bash
python manage.py makemigrations
python manage.py migrate
```

Start the Django development server:

```bash
python manage.py runserver
```

Backend server:

```text
http://127.0.0.1:8000/
```

### Step 3: Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the React development server:

```bash
npm run dev
```

### Step 4: Database Configuration

1. Install and start PostgreSQL.
2. Create a database named `hospital_appointment`.
3. Configure the database credentials in Django's `settings.py` or environment variables.
4. Run Django migrations to create the required database tables.

### Step 5: Run the Application

Once both servers are running, open the frontend application in your browser.

The frontend and backend communicate through REST APIs.

---

## Project Modules

| Module | Description |
|---|---|
| Patient | Registration, doctor search, appointment booking, cancellation, and appointment history |
| Doctor | Appointment scheduling, availability management, and patient information |
| Admin | Doctor, patient, department, and appointment management |
| Authentication | Secure login, registration, and role-based access control |
| Database | Stores and manages patient, doctor, department, and appointment records |

---

## Future Enhancements

- Email notifications for appointment confirmation.
- Automatic appointment reminders.
- Online consultation fee payments.
- Doctor rating and review system.
- Online prescription management.
- PDF appointment reports.
- Real-time appointment status updates.
- Analytics dashboard for hospital administrators.

---

## Security Considerations

- Passwords are stored using secure password hashing.
- Role-based access control restricts access to authorized users.
- JWT authentication protects API endpoints.
- Input validation helps prevent invalid data submissions.
- Database constraints help maintain data consistency.
- Patient information is accessible only to authorized users.

---

## Conclusion

The Smart Hospital Appointment Management System provides a digital solution for managing hospital appointments efficiently. By integrating React.js, Python Django, Django REST Framework, and PostgreSQL, the application aims to provide a secure, scalable, and user-friendly platform for patients, doctors, and hospital administrators.

The system reduces manual appointment management, improves scheduling efficiency, and supports better coordination between patients and healthcare providers.

## Advantages

- Easy appointment scheduling
- Reduced paperwork
- Improved hospital efficiency
- Better patient experience
- Secure record management
- Real-time appointment tracking

---

## Future Enhancements

- Online Payment Integration
- SMS and Email Notifications
- Video Consultation Support
- Electronic Health Records (EHR)
- Mobile Application Support
- AI-based Doctor Recommendation

---

## Project Outcome

The Smart Hospital Appointment Management System provides a reliable and efficient solution for managing healthcare appointments digitally. It improves hospital workflow, enhances patient satisfaction, and demonstrates the practical implementation of web technologies in healthcare management.

---

---

## License

This project is developed for educational and academic purposes.
Users of the System
1. Patient
Register and log in
Search for doctors
View doctor availability
Book appointments
Cancel appointments
View appointment history
Manage profile
2. Doctor
Log in to the system
View scheduled appointments
Manage availability
Update appointment status
View patient details
3. Administrator (Admin)
Manage patients
Manage doctors
Manage appointments
Manage departments
Generate reports
Monitor system activities
Modules of the System
1. Authentication Module
User Registration
User Login
Password Management
Role-Based Access Control
2. Patient Management Module
Patient Profile Management
Patient Records
Appointment History
3. Doctor Management Module
Add/Edit/Delete Doctor Details
Manage Specializations
Doctor Availability Management
4. Appointment Management Module
Appointment Booking
Appointment Cancellation
Appointment Rescheduling
Appointment Status Tracking
5. Department Management Module
Add Departments
Manage Specializations
Assign Doctors to Departments
6. Admin Dashboard Module
User Management
Doctor Management
Appointment Monitoring
System Reports
7. Notification Module (Optional)
Appointment Confirmation
Appointment Reminder
Cancellation Notifications
8. Report Generation Module
Daily Appointments Report
Doctor-wise Report
Patient-wise Report
Hospital Statistics
Module Hierarchy
Plain text
Hospital Appointment Management System
│
├── Authentication Module
├── Patient Management Module
├── Doctor Management Module
├── Appointment Management Module
├── Department Management Module
├── Admin Dashboard Module
├── Notification Module
└── Report Generation Module
