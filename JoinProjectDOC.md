# Documentation for BetterHealthWeb


## Overview

* This page has been created for the purpose of fulfilling the requirements of a clinic that contacted our development team. It is aimed at all stakeholders of that clinic.
* We have used Django for the backend and HTML, CSS and JavaScript, for the frontend.
* Link to the live website [TODO]
* Link to the repository: [https://github.com/DiogoPires2003/JoinProject/]

## Getting Started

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

    ### Appointment Management

    * Book Appointment: Select service, date, and time; overlapping is prevented.
    * Steps on how to use it.


## Technical Details (Optional but Recommended)

* This section can go into more detail about the underlying architecture and technologies.

    ### Models

    * Briefly describe the main Django models and their purpose.
    * You don't need to list every field, but highlight the key ones.

    ### Views

    * Explain the main Django views and what they handle.

    ### Templates

    * Describe the template structure and any important template tags or filters used.

    ### URLs

    * Overview of the main URL patterns.

    ### Database

    * Mention the database used (e.g., PostgreSQL, SQLite).
    * Explain any important database migrations.

## API Documentation (If Applicable)

* If your website has an API, document its endpoints, methods, parameters, and responses.
* You can use tools like Swagger/OpenAPI for more comprehensive API documentation, but a basic overview here can be helpful.

    ### Example API Endpoint: `/api/users/`

    * **Method:** `GET`
    * **Description:** Retrieves a list of all users.
    * **Response:**
        ```json
        [
            {"id": 1, "username": "john_doe"},
            {"id": 2, "username": "jane_doe"}
        ]
        ```

## Deployment (Optional)

* If you have specific deployment instructions, include them here.
* Mention the hosting platform (e.g., Heroku, AWS, DigitalOcean).
* Outline the steps involved in deploying the website.

## Contributing (If it's an open source project)

* Guidelines for developers who want to contribute to the project.
* Mention how to submit bug reports, feature requests, and pull requests.
* Code style guidelines.

## License

* Specify the license under which the project is distributed (e.g., MIT, Apache 2.0).

## Contact

* How users can reach out for support or questions (e.g., email address, issue tracker).
* A brief introduction to your website and its purpose. What does it do? Who is it for?
* Mention the technology used (Django, Python, etc.).
* Link to the live website (if available): [Enlace a tu página web]
* Link to the repository (if it's open source): [Enlace al repositorio]

## Getting Started

### Prerequisites

* List any software or tools that need to be installed before running the website locally (e.g., Python, pip, Git).
* Specify the required versions if necessary (e.g., Python 3.8+).

### Installation

* Step-by-step instructions on how to set up the project on a local machine.
* Example:
    ```bash
    git clone [https://github.com/cran/DELTD](https://github.com/cran/DELTD)
    cd [nombre del directorio del proyecto]
    python -m venv venv
    source venv/bin/activate  # On macOS/Linux
    # venv\Scripts\activate  # On Windows
    pip install -r requirements.txt
    ```
* Mention any specific environment variables that need to be set up (e.g., database credentials, API keys).

### Running the Development Server

* Instructions on how to start the Django development server.
* Example:
    ```bash
    python manage.py migrate
    python manage.py runserver
    ```
* Explain where to access the website in a browser (usually `http://127.0.0.1:8000/`).

## Core Features

* Describe the main functionalities of your website. Break it down into logical sections.
* For each feature:
    * Provide a clear name or title.
    * Explain what the feature does and how users can interact with it.
    * Include screenshots or code examples if they help illustrate the functionality.

    ### Example Feature 1: User Authentication

    * Explanation of how users can register, log in, and log out.
    * Mention any specific roles or permissions if applicable.
    * (Optional) Screenshots of the login/registration pages.

    ### Example Feature 2: [Nombre de otra funcionalidad]

    * Description of this feature and its purpose.
    * Steps on how to use it.

## Technical Details (Optional but Recommended)

* This section can go into more detail about the underlying architecture and technologies.

    ### Models

    * Briefly describe the main Django models and their purpose.
    * You don't need to list every field, but highlight the key ones.

    ### Views

    * Views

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

    * **Authentication flow:

POST to /token using credentials from .env

Retrieve access_token

GET /servicios-clinica/ with Authorization: Bearer <token> header


    * **Response: JSON array of {id, nombre, descripcion} objects.**
        
## Deployment 

*Set environment variables in .env
* Set up PostgreSQL and static files
* Run docker-compose up --build --scale web=3 or equivalent for production

## Contributing 
* Fork & Branch: Create separate branches per feature
* Style: Follow Django best practices
* Pull Requests: Ensure peer review
* Issues: Report bugs or suggestions via GitHub

## License

* Distributed under the MIT License. See LICENSE in the repository.

## Contact

* For support or questions, open an issue on GitHub or email