# Documentation for BetterHealthWeb


## Overview

* This page has been created for the purpose of fulfilling the requirements of a clinic that contacted our development team. It is aimed at all stakeholders of that clinic.
* We have used Django for the backend and HTML, CSS and JavaScript, for the frontend.
* Link to the live website [TODO]
* Link to the repository: [https://github.com/DiogoPires2003/JoinProject/]

## Getting Started

### Prerequisites

* To run the repository localy yo have to install python 3 and Doceker-compose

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
