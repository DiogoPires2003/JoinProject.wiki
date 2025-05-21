###Documentación de BetterHealthWeb
🧭 Descripción General
BetterHealthWeb es una plataforma web desarrollada para satisfacer las necesidades de una clínica, proporcionando funcionalidades como gestión de pacientes, reservas de citas y visualización de servicios médicos. La aplicación está construida con:

Backend: Django (Python)

Frontend: HTML, CSS y JavaScript

Contenedores: Docker y Docker Compose

Sitio en vivo: https://joinproject.onrender.com

Repositorio: https://github.com/DiogoPires2003/JoinProject

🚀 Comenzando
✅ Requisitos Previos
Python 3.x

Docker y Docker Compose

Git

🛠️ Instalación
Clona el repositorio:

bash
Copiar
Editar
git clone https://github.com/DiogoPires2003/JoinProject.git
cd JoinProject
Crea y activa un entorno virtual:

bash
Copiar
Editar
python -m venv venv
source venv/bin/activate  # En macOS/Linux
# venv\Scripts\activate    # En Windows
Instala las dependencias:

bash
Copiar
Editar
pip install -r requirements.txt
Configura las variables de entorno en un archivo .env.

🧪 Ejecutando el Servidor de Desarrollo
Puedes ejecutar la aplicación utilizando Docker:

bash
Copiar
Editar
docker-compose up --build
Accede a la aplicación en tu navegador en http://localhost:8000/.

🧩 Funcionalidades Principales
👥 Autenticación de Usuarios
Registro: Los pacientes pueden registrarse proporcionando información personal, ID, correo electrónico, teléfono, contraseña y datos del seguro médico.

Confirmación por Correo Electrónico: Se envía automáticamente un correo de confirmación al crear una cuenta.

Inicio/Cierre de Sesión: Acceso seguro con contraseñas cifradas y gestión de sesiones.

🏥 Gestión de Citas
Reserva de Citas: Los pacientes pueden reservar citas seleccionando fecha, hora y servicio.

Modificación y Cancelación: Posibilidad de modificar o cancelar citas existentes.

Visualización de Citas: Los pacientes pueden ver sus citas programadas.

📄 Páginas Estáticas
Nosotros: Información sobre la clínica.

Centros: Ubicaciones y detalles de los centros médicos.

Servicios de Salud: Descripción de los servicios ofrecidos.

Contacto: Formulario de contacto para consultas.

⚙️ Detalles Técnicos
🗃️ Modelos
Patient: Datos personales, información del seguro y contraseña cifrada; desencadena el envío de correo de confirmación.

Service: Catálogo de servicios (ID, nombre, descripción).

Appointment: Vinculado a Patient y Service; restricción única en (paciente, fecha, hora de inicio, hora de fin).

📝 Formularios
PatientForm: Validación de campos como ID, teléfono y contraseña.

AppointmentForm & ModifyAppointmentsForm: Lógica para reserva y modificación de citas con verificación de conflictos.

👁️ Vistas
Autenticación: login_view, register, patient_logout

Citas: appointment_list, my_appointments, modify_appointment, cancel_appointment

API Proxy: get_services, get_service_names

Contenido Estático: home, nosotros, centros, servicios_salud, contacto, pedir_cita, booking_success

🧭 URLs
/admin/ → Panel de administración

/login/ → Página de inicio de sesión

/register/ → Registro de pacientes

/logout/ → Cierre de sesión

/ → Página de inicio

/appointments/ → Reservar cita

/my-appointments/ → Mis citas

/citas/modificar/<id>/ → Modificar cita

/cancel_appointment/<id> → Cancelar cita (AJAX)

/api/servicios/ → Endpoints de servicios (JSON)

/nosotros/ → Página "Nosotros"

/centros/ → Página de centros

/servicios-salud/ → Página de servicios de salud

/contacto/ → Página de contacto

🗄️ Base de Datos y Migraciones
Desarrollo: SQLite por defecto

Producción: Se recomienda PostgreSQL

Usa python manage.py makemigrations y python manage.py migrate para gestionar migraciones.

📡 Documentación de la API
GET /api/servicios/: Obtiene el catálogo de servicios.

POST /token: Autenticación utilizando credenciales del archivo .env.

GET /servicios-clinica/: Requiere encabezado Authorization: Bearer <token>; devuelve un array JSON de objetos {id, nombre, descripcion}.

🚀 Despliegue
Configura las variables de entorno en el archivo .env.

Configura PostgreSQL y los archivos estáticos.

Ejecuta docker-compose up --build --scale web=3 o un comando equivalente para producción.

🤝 Contribuyendo
Fork y Rama: Crea ramas separadas por cada funcionalidad.

Estilo: Sigue las mejores prácticas de Django.

Pull Requests: Asegura la revisión por pares.

Issues: Reporta errores o sugerencias a través de GitHub.

📄 Licencia
Distribuido bajo la Licencia MIT. Consulta el archivo LICENSE en el repositorio para más información.

📬 Contacto
Para soporte o preguntas, abre un issue en GitHub.