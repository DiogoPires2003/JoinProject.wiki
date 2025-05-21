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
   
### Technical Details 

    ### Models
    * Billing : State of the bill, date of emission,amount,% of taxes .....
    * Patient: Personal data, insurance, and hashed password; triggers confirmation email.
    * Service: Services catalog (id, name, description).
    *Appointment: Linked to Patient and optional Service; unique constraint (patient, date, start_hour, end_hour).

    ### Forms
    * ServiceForm: Fields:'name', 'description', 'service_type', 'price', 'covered_by_insurance', 'duration', 'available'
    * PatientForm: Field validation for ID, phone, and password.
    * AppointmentForm & ModifyAppointmentsForm: Booking/modification logic with conflict checking.

    ### Views

    * Auth: login_view, register, patient_logout
    * Appointments: appointment_list, my_appointments, modify_appointment, cancel_appointment
    * API Proxy: get_services, get_service_names
    * Static Content: home, nosotros, centros, servicios_salud, contacto, pedir_cita, booking_success,profile
    
    ### Templates

    * login_view: Renders the login page for user authentication (login.html)

* register: Displays the patient registration form (register.html)

* patient_logout / logout_view: Redirects to login or home upon session termination (no specific template)

* home: Renders the homepage with general site introduction (home.html)

* appointment_list: Lists available appointment slots for booking (appointments/appointment_list.html)

* my_appointments: Shows logged-in patient's current and past appointments (appointments/my_appointments.html)

* modify_appointment: Form to reschedule an existing appointment (appointments/modify_appointment.html)

* appointment_history: Displays appointment history for the patient (appointments/appointment_history.html)

* admin_area: Administrator dashboard with shortcuts to management tools (admin/administrator_area.html)

* manage_appointments_view: Admin panel to view/manage all appointments (admin/manage_appointments.html)

* create_appointment_admin_view: Admin form to create new appointments (admin/create_appointment.html)

* edit_appointment_admin_view: Admin form to edit existing appointments (admin/edit_appointment.html)

* cancel_appointment_admin_view: Action to cancel appointments (no template, AJAX or redirect)

* manage_patients_view: Admin panel for viewing all patients (admin/manage_patients.html)

* edit_patient_view: Admin form to edit patient details (admin/edit_patient.html)

* patient_appointment_history_view: Admin view of a patient’s appointment history (appointments/appointment_history.html)

* manage_services_view: Admin interface for managing medical services (admin/manage_services.html)

* add_service_view: Admin form for adding a new service (admin/add_service.html)

* edit_service_view: Admin form for editing an existing service (admin/edit_service.html)

* financer_area: Finance dashboard for managing billing (finance/financier_area.html)

* crear_factura_individual_view: Form to create individual invoices (finance/individual_bill.html)

* historial_facturas_view: Displays list of issued invoices (finance/historial_facturas.html)

* descargar_factura_pdf_view: Generates/downloads PDF invoice (template used internally: finance/descargar_factura.html)

* nosotros: Renders the "About Us" page (static_pages/nosotros.html)

* centros: Lists information about clinic centers (static_pages/centros.html)

 * servicios_salud: Lists and describes health services offered (static_pages/servicios_salud.html)

    ### URLs

    */manage-services/                     → Manage medical services
*/admin/services/edit/<id>/            → Edit service
*/services/download-csv/               → Download services as CSV
*/admin/                               → Admin panel
*/login/                               → Login page
*/register/                            → Patient registration
*/logout/                              → Patient logout
*/logout2/                             → Admin/Finance logout
*/area-privada/                        → Private area (login)
*/                                     → Homepage
*/appointments/                        → Book appointment
*/my-appointments/                     → My appointments
*/appointment-history/                 → Appointment history
*/citas/modificar/<id>/                → Modify appointment
*/cancel_appointment/<id>/             → Cancel appointment (AJAX)
*/get-available-hours/                 → Get available time slots
*/manage-appointments/                 → Manage appointments (admin)
*/manage-appointments/create/          → Create appointment (admin)
*/manage-appointments/edit/<id>/       → Edit appointment (admin)
*/manage-appointments/cancel/<id>/     → Cancel appointment (admin)
*/manage-patients/                     → Manage patients
*/patients/edit/<id>/                  → Edit patient
*/patients/history/<id>/               → View patient’s appointment history
*/nosotros/                            → About Us page
*/centros/                             → Centers page
*/servicios-salud/                     → Health Services page
*/informacion-util/                    → Useful Information page
*/contacto/                            → Contact page
*/administrator-area/                  → Internal admin area
*/financier_area/                      → Finance area
*/individual_bill/                     → Create individual bill
*/historial-facturas/                  → Invoice history
*/descargar/<invoice_number>/          → Download invoice as PDF
*/check-attendance/                    → Check appointment attendance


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

    *GET /servicios-clinica/ with Authorization: Bearer <token> header


    ***Response: JSON array of {id, nombre, descripcion} objects.**
        
    ### Deployment 

    * Set environment variables in .env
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