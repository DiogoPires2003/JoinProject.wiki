# Documentation for BetterHealthWeb


### Overview

* This page has been created for the purpose of fulfilling the requirements of a clinic that contacted our development team. It is aimed at all stakeholders of that clinic.
* We have used Django for the backend and HTML, CSS and JavaScript, for the frontend.
* Link to the live website [TODO]
* Link to the repository: [https://github.com/DiogoPires2003/JoinProject/]

### Getting Started

### Prerequisites

* To run the repository localy yo have to install python 3 and Docker

### Installation

    ```bash
    git clone https://github.com/DiogoPires2003/JoinProject/
    cd JoinProject
    python -m venv venv
    source venv/bin/activate  # On macOS/Linux
    # venv\Scripts\activate  # On Windows
    ```
* You have to add the enviroment variables, to the .env file

### Running the Development Server


    ```bash
    docker-compose up --build
    ```
* To access to the webiste yo have to enter to your favourtie navegator and go to http://localhost:8000

## Core Features

    ### User Authentication

    * Registration: Patients fill in personal information, ID, email, phone, password, and insurance info.
    * Email Confirmation: Automatically sent upon account creation.
    * Login/Logout: Secure access with hashed passwords and session management.

    ### Services Integration

    * External API: Fetch service catalog using token authentication.
    * Local Storage: Automatically saves new services using Service.objects.get_or_create.

    ### Static Pages
    * Includes: About Us, Centers, Health Services, Contact — all with informational content and contact forms.
   
## Technical Details 

    ### Models

    * Patient: Personal data, insurance, and hashed password; triggers confirmation email.
    * Service: Services catalog (id, name, description).
    *Appointment: Linked to Patient and optional Service; unique constraint (patient, date, start_hour, end_hour).

    ### Forms

    * PatientForm: Field validation for ID, phone, and password.
    * AppointmentForm & ModifyAppointmentsForm: Booking/modification logic with conflict checking.

    ### Views

    * Auth: login_view, register, patient_logout
    * Appointments: appointment_list, my_appointments, modify_appointment, cancel_appointment
    * API Proxy: get_services, get_service_names
    * Static Content: home, nosotros, centros, servicios_salud, contacto, pedir_cita, booking_success
    ### Templates

    * Describe the template structure and any important template tags or filters used.

    ### URLs

    * Overview of the main URL patterns.


    ### Views

    *Auth: login_view, register, patient_logout

    *Appointments: appointment_list, my_appointments, modify_appointment, cancel_appointment

    *API Proxy: get_services, get_service_names

    *Static Content: home, nosotros, centros, servicios_salud, contacto, pedir_cita, booking_success

    ### Templates

    * Describe the template structure and any important template tags or filters used.

    ### URLs

    */admin/                  → Admin panel
    */login/                  → Login page
    */register/               → Patient registration
    */logout/                 → Logout
    */                        → Homepage
    */appointments/           → Book appointment
    */my-appointments/        → My appointments
    */citas/modificar/<id>/   → Modify appointment
    */cancel_appointment/<id> → Cancel appointment (AJAX)
    */api/servicios/          → Services endpoints (JSON)
    */nosotros/               → About Us page
    */centros/                → Centers page
    */servicios-salud/        → Health Services page
    */contacto/               → Contact page

    ### Database & Migrations

    * Development: SQLite by default
    * Production: PostgreSQL recommended
    * Use python manage.py makemigrations && python manage.py migrate to manage migrations.

    ### API Documentation 

    * GET /api/servicios/
    * You can use tools like Swagger/OpenAPI for more comprehensive API documentation, but a basic overview here can be helpful.

    ### Example API Endpoint: `/api/users/`

    *** Authentication flow:
 
    * POST to /token using credentials from .env

    * Retrieve access_token

GET /servicios-clinica/ with Authorization: Bearer <token> header


    ***Response: JSON array of {id, nombre, descripcion} objects.**
        
    ### Deployment 

    *Set environment variables in .env
    * Set up PostgreSQL and static files
    * Run docker-compose up --build --scale web=3 or equivalent for production

    ### Contributing 
    * Fork & Branch: Create separate branches per feature
    * Style: Follow Django best practices
    * Pull Requests: Ensure peer review
    * Issues: Report bugs or suggestions via GitHub

    ### License

    * Distributed under the MIT License. See LICENSE in the repository.

    ### Contact

    * For support or questions, open an issue on GitHub