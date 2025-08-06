# **Definición del producto**

## **Sección 1: Generalidades del Proyecto**
### **Descripción del problema y su solución software**

La empresa Training Corporation necesita modernizar la forma en que presenta sus servicios. Actualmente, este proceso no está integrado digitalmente, lo que limita la capacidad de la empresa para relacionarse con potenciales clientes.
Para solucionar esto, se propone el desarrollo de una aplicación web que se integra con el sitio web actual de la empresa, que permita a los clientes explorar de forma interactiva dicho portafolio de servicios, así cómo generar de manera inmediata cotizaciones. Esta solución permitirá a los clientes explorar de manera interactiva los servicios ofrecidos, facilitando una experiencia más dinámica y personalizada.

### **Personas y roles del proyecto**
<table>
 <tr>
<td>Diego Andrés Gonzalez Graciano</td>
<td>dagonzal11@eafit.edu.co</td>
<td>Tester</td>
</tr>
<tr>
<td>Juan Pablo De Jesús Avendaño</td>
<td>jpavendanb@eafit.edu.co</td>
<td>Backend</td>
</tr>
<tr>
<td>María Acevedo Suárez</td>
<td>macevedos2@eafit.edu.co</td>
<td>Frontend</td>
</tr>
</table>

### **Público objetivo y contexto**

El público objetivo de este proyecto se divide en dos grupos principales:

Por un lado, los **clientes potenciales**, como empresarios, emprendedores o usuarios interesados en los servicios de la empresa. Ellos exploran el portafolio, solicitan cotizaciones y se registran en el sistema.

Por otro, los **administradores y directivos**, encargados de la gestión interna. Estos exploran el portafolio, autorizan el acceso de nuevos clientes al módulo de cotizaciones y supervisan el buen funcionamiento del sistema.

#### Diagrama de contexto

Para ilustrar de una forma un poco más visual las interacciones del sistema presentamos un diagrama de contexto que evidencia de manera más clara todo el proceso

<hr>
<img src="https://github.com/user-attachments/assets/19ddcf15-4d0a-4b7a-9b8d-20c14c1d4919" style="margin: 50px;">
<hr>

### **Descripción del proceso de interacción**

#### 1. Clientes potenciales de la empresa Training Corporation
- **Descripción**: Personas interesadas en conocer y/o adquirir los servicios de la empresa. Pueden ser empresarios, emprendedores o simplemente usuarios que requieran el uso de los servicios ofrecidos por la empresa.
- **Interacciones**:
  - Exploran el portafolio de servicios.
  - Solicitan cotizaciones de un servicio directo a su correo.
  - Se registran en el sistema.

#### 2. Administradores y directivos de la empresa Training Corporation
- **Descripción**: Son aquellas personas que trabajan en la empresa y se encargan de toda la parte administrativa, ya sea contratando profesionales, consiguiendo clientes o simplemente gestionando que la empresa fluya correctamente.
- **Interacciones**:
  - Exploran el portafolio de servicios.
  - Autorizan nuevos clientes a acceder al módulo de cotizaciones.
  - Monitorean que el portafolio esté funcionando correctamente.

### **Glosario de términos**
Durante todo el documento usted encontrará las siguientes palabras y nos gustaría que entendiera las definiciones que engloban a cada una:
- **Training Corporation**: Es una empresa con mas de 20 años de experiencia brindando servicios de asesoría, consultoría, y formación en diferentes líneas de negocio, como lo son _Sistemas de Gestión de Calidad_, _Sistemas de Gestión de Seguridad y Salud en el Trabajo_, _Seguridad de la Información y Ciberseguridad_, entre otros.
- **Línea de negocio**: Las líneas de negocio son los diferentes sectores en los cuales la empresa puede prestar servicios (Consultoría, Auditoría, Formación).
- **Aplicación Web**: Entiendase una aplicación web como una aplicación que se accede mediante cualquier navegador y se diferencia de los sitios web por su componente dinámico. En este tipo de aplicaciones hay interactividad con el usuario.
- **Consultoría**: Cuando hablamos de consultoria nos referemos a los servicios donde el cliente recibe asesoría por parte de un profesional experimentado en una línea de negocio especifica.
- **Auditoria**: Una auditoría consiste en una revisión de los procedimientos de una empresa en una línea de negocio especifica, generalmente es solicitada cuando se busca revisar si se cumplen una serie de lineamientos que rigen el área de negocio.
- **Formación**: Como su nombre lo dice, los servicios de formación tienen como objetivo hacer que un profesional con experiencia comparta conocimiento con una o más personas acerca de lineas de negocio específicas.
- **Cotización**: Una cotización en nuestro contexto se refiere a un documento donde se detallan los valores que generan el o los servicios elegidos, exponiendo todo tipo de costos que el cliente debe conocer.
- **Profesional**: Se refiere a una persona especializada en un área del conocimiento que es capaz de prestar servicios para la empresa _Training Corporation_.

## **Sección 2: Determinación de necesidades**
### **Requisitos Funcionales**
La única técnica de elicitación utilizada para la extracción de requisitos del producto fue la entrevista. En la misma se discutieron aspectos esenciales del negocio y establecimos una posible solución al problema que se presentaba, los responsables del producto fueron anotando las funcionalidades que se requerian, como siguiente se adjuntan las evidencias de trabajo y entrevista con el acompañante de Training Corporation,

- [Primera interacción](https://trainingcorpltda.sharepoint.com/:v:/s/InnTraining2/EWVmk30BmRNFqWl9Y_nVNvYBVa7wgoGk84luOyBP8yHkUA?e=VqrqzO)
- [Segunda interacción](https://eafit-my.sharepoint.com/:v:/g/personal/jpavendanb_eafit_edu_co/EfuaMJd8iSpOv6e-pqOzogMBpshuNqbi5zIjocR5poMtYA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=Wjrfxy)

Con estas interacciones usted puede evidenciar que todos los miembros colaboraron en la elicitación de requisitos.

Los resultados frente a la información de las entrevistas se listan a continuación:

- **RF-01 Visualización de Portafolio**: El sistema debe permitir al cliente visualizar todos los servicios que ofrece Training Corporation.
- **RF-02 Validación de acceso a cotización**: El sistema debe permitir al cliente autorizado iniciar sesión.
- **RF-03 Establecer condiciones de cotización**: El sistema debe mostrar al cliente autorizado las condiciones necesarias para solicitar cotización (ej. horario, modalidad virtual/presencial).
- **RF-04 Mostrar profesionales**: El sistema debe mostrar el abstract de los profesionales disponibles para los servicios seleccionados.
- **RF-05 Búsqueda de profesionales**: El sistema debe permitir al cliente filtrar los profesionales segun diversos parametros (a definirsi lo ).
- **RF-06 Seleccionar profesional**: El sistema debe permitir al cliente seleccionar un profesional específico, si lo desea.
- **RF-07 Enviar solicitud de cotización**: El sistema debe permitir al usuario enviar una solicitud de cotización sobre el o los servicios seleccionados (bajo las condiciones seleccionadas).
- **RF-08 Visualizar cotizaciones**: El sistema debe permitir al administrador ver todas las solicitudes de cotización enviadas por los clientes.
- **RF-09 Visualización de solicitudes**: El sistema debe permitir al cliente ver sus solicitudes de cotización enviadas (con estado pendiente o generada).
- **RF-10 Solicitud de Registro de cliente**: El sistema debe permitir al cliente no autorizado registrar una cuenta en la aplicación (la cuenta queda pendiente a ser autorizada por un administrador).
- **RF-11 Búsqueda de transportes**: El sistema debe ser capaz de buscar viajes disponibles en entidades de transporte para los servicios presenciales que donde se requiera la presencia del profesional fuera de la ciudad.
- **RF-12 Autorización de Cliente**: El sistema debe permitir el administrador autorizar o rechazar la solicitud de registro de los nuevos clientes.
- **RF-13 Editar perfil**: El sistema debe permitir a los usuarios (clientes/administradores) editar aspectos básicos de su perfil (foto, contraseña, correo, etc).
- **RF-14 Notificacion es automaticas**: El sistema debe enviar notificaciones por medio de correo de acciones relevantes que haya hecho el cliente en la aplicación (solicitud de cotización, cambios relevantes de seguridad, generaciones de cotización).
- **RF-15 Generación de Cotización**: Según los servicios y condiciones seleccionadas, el sistema debe generar una cotización en formato PDF.

### **Exploración de antecedentes**
#### Clarity: https://clarity.fm/

- **Funcionalidad:** Consultoría sobre diversos temas
- **UX:** Moderna, usable e intuitiva
- **Modelo de negocio:** Servicio por unidad de tiempo
- **Tecnologías:** Ruby on rails, PostgreSQL
- **Seguridad:** Protección de datos bancarios manejada por terceros (Stripe), Oauth2 para login
- **Diferencial:** esta aplicación se centra en llamadas de consultoría únicamente, y el método de cobro es por duración de llamadas virtuales. No ofrece ningún otro tipo ni forma de servicio. Por el contrario, el producto a desarrollar ofrece más tipos de servicio y se cobra dependiendo del servicio y la forma de este. 

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/ae589950-e686-41fe-91b2-ac03c8f006b0" />
<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/4b9ade69-c7a6-40b8-acd3-d6dd71f7e94f" />
<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/f571ce09-8e34-4b6f-b6c1-2409bd152f3e" />

#### PWC: https://www.pwc.com/gx/en.html

- **Funcionalidad:** Consultoría, auditoría, impuestos y legal, Ciberseguridad... etc
- **UX:** Moderna, organizada e intuitiva
- **Modelo de negocio:** Servicio por unidad de tiempo
- **Tecnologías:** SQL, Python, R, PowerBI, Tableau
- **Seguridad:** uso de https, microsoft defender y NSIT
- **Diferencial:** Esta aplicación, cobra el servicio por unidad de tiempo y además tienen paquetes de servicio para soluciones repetibles o comunes, y tienen una variedad muy extensa de prestación de servicios. En cambio, el producto a desarrollar es más centralizado en la especialidad de la empresa. 

<img width="700" height="700" src="https://github.com/user-attachments/assets/5e2ca5b9-c291-4ee7-bdd2-dc39a5c43866" />
<img width="700" height="700"src="https://github.com/user-attachments/assets/98f6c0f4-ac85-4e1d-bf45-ebdfd529c41b" />
<img width="700" height="700"src="https://github.com/user-attachments/assets/b677c944-bacc-464c-ad42-b364f2aab9a8" />


#### PeoplePerHour: https://www.peopleperhour.com/

- **Funcionalidad:** Presta servicios de diferentes personas y distintos temas en especialmente en reino unido.
- **UX:** Moderna, organizada e intuitiva
- **Modelo de negocio:** Cotización dependiente del prestador de servicio
- **Tecnologías:** React, PHP, Laravel, Lumen, SASS
- **Seguridad:** Uso de https, AWS Certificate Manager, Firewalls, HSTS.
- **Diferencial:** Esta aplicación es bastante general en su prestación de servicios, abarca casi todos los temas, desde tecnología hasta fotografía. En cambio, el producto a desarrollar se centra en el trabajo de la empresa especificamente.

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/5b66db8a-d23c-4538-8aa9-9a63f0e859c2" />
<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/d3569063-2346-48fb-a89d-72b09aae2966" />
<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/11d275b5-2de8-450d-9669-3318cdc38f54" />

## **Sección 3: User Story Mapping y Backlog del producto**
### **Story Mapping**
Dada las dimensiones del documento se adjunta un archivo PDF para que lo visualice sin perder la calidad:
- [User Story Map  - Reto 2](https://github.com/user-attachments/files/21610811/User.Story.Map.-.Reto.2.pdf)

### **Backlog**

Usted encontrará el proyecto de GitHub que contiene el backlog en el siguiente [link](https://github.com/users/AmazingJuan/projects/10/views/5).
### **Sprint 1 Planning**

Dado la integración con GitHub Projects, usted puede encontrar la planeación de todos los Sprints en el link anterior, incluida la estimación y los responsables. Sin embargo vuelvemos a reiterar el [enlace de acceso](https://github.com/users/AmazingJuan/projects/10/views/5).

# **Diseño de la arquitectura**
## Alcance
Durante el semestre, el desarrollo del sistema se enfocará en implementar las funcionalidades esenciales que materialicen la transformación digital del portafolio de servicios de la empresa. Esta transformación tiene como propósito modernizar y automatizar los procesos de interacción inicial con los clientes, permitiéndoles explorar los servicios disponibles, registrarse fácilmente y solicitar cotizaciones de manera ágil.

Con este enfoque, se busca optimizar la atención a los clientes potenciales, reduciendo los tiempos de respuesta y mejorando la eficiencia operativa. Además, el sistema estará diseñado con una arquitectura que permita su crecimiento y evolución en el tiempo, sentando así las bases para un ecosistema digital sólido, escalable e integrado con el sitio web actual de la empresa.

## Dimensiones del sistema y requisitos No Funcionales
El sistema está diseñado para operar en escenario de un uso constante.

### Requisitos no funcionales del sistema

- **RNF-01 Tiempo de respuesta**: El sistema no debe superar los 2 segundos se carga en condiciones normales de conexión.
- **RNF-02 Generación de cotizaciones**: La generación automática de cotizaciones deberá generarse y enviarse al correo registrado por el usuario en menos de 10 sgundos, facilitando la visualización para el cliente
- **RNF-03 Disponibilidad**: El sistema debe estar disponible al menos el 99% del tiempo para todos los usuarios.
- **RNF-04 Compatibilidad**: El sistema debe ser accesible desde distintos sistemas operativos, al menos Windows, Linux y MacOS así como Android e IOs para móviles.
- **RNF-05 Seguridad**: Se deben garantizar la seguridad de los datos de los clientes registrados.
- **RNF-06 Privacidad**: Se debe garantizar que el acceso tanto a las cotizaciones como al portafolio de servicios en general no sea asequible para la competencia de Training corporation, solamente para aquel público objetivo.
- **RNF-07 Escalabilidad**: El sistema debe poder ser escalable para poder integrarse al ecosistema ya existente de la empresa.
- **RNF-08 Usabilidad**: Este será un aspecto clave, el sistema debe poseer una interfaz clara, intuitiva y adaptada a usuarios no técnicos, con diseño responsive para uso desde teléfonos y tabletas, y procesos guiados para cotización y seguimiento al usuario.
 
## Modelado de dominio
A partir del análisis de dominio realizado, se identifican a continuación las principales entidades que conforman el dominio del negocio asociado al producto.

- **Client**: Representa a un usuario registrado que puede solicitar cotizaciones de servicios.
- **Service**: Representa un servicio ofrecido por la empresa, como formación o asesoría, con ciertas condiciones.
- **Administrator**: Usuario del sistema con permisos para autorizar accesos y revisar cotizaciones.
- **Professional**: Persona calificada para prestar uno o varios servicios ofrecidos por la empresa.
- **Quotation**: Documento generado por el sistema que contiene los servicios seleccionados, sus condiciones y el valor total.
- **AccessAuthorization**: Representa el control de acceso de un cliente al sistema, determinado por la aprobación o rechazo de un administrador.
- **ServiceItem**: Representa un servicio específico solicitado dentro de una cotización, con condiciones particulares y un profesional asignado.
- **User**: Clase base que representa cualquier entidad autenticada en el sistema, como cliente, profesional o administrador.

He aquí el diagrama de clases que muestra las relaciones entre las entidades:

<p align="center">
  <img src="https://github.com/user-attachments/assets/1c50bf1a-ac0b-4a2e-9896-20341e1d588c" alt="Diagrama de Clases" width="700"/>
</p>

## Descripción de los componentes

El producto se construirá siguiendo una arquitectura MVC, teniendo esto en cuenta se proponen los siguientes componentes.


### Subsistema Web App
***

- **Frontend:** Este componente es el encargado de renderizar las vistas. Ayuda a gestionar la navegación y capturar interacciones con el usuario (botones, forms, etc). La tecnología con la cuál se implementará este componente es _**React**_.
- **Backend:** Este componente tiene la tarea de proveer los controladores necesarios para procesar la lógica de negocio, se comunica con el **Frontend** mediante el **Motor de Comunicación**. La tecnología usada para implementar este componente es __**Laravel**__.
- **Communication Engine:** La responsabilidad de este componente es la de comunicar el **Frontend** con el **Backend** para evitar usar APIs tradicionales. La tecnología escogida para representar este componente es __**Inertia.js**__.

### Subsistema Data Persistence

***
- **Database:** Este componente es el encargado de almacenar datos persistentes y garantizar integridad y rendimiento en las consultas. La tecnología a utilizar es __**MySQL**__.
- **Data Access Service:** Actuar como puente entre la lógica del _**Backend**_ y _**Database**_. Modela las entidades del dominio, gestiona las relaciones entre ellas y realiza consultas eficientes. Para llevar a cabo la tarea de este componente se utiliza __**Eloquent ORM**__, _**Query Builder**_, _**PDO**_.

## Diagrama de componentes del sistema

Se muestra el diagrama de componentes basado en lo dicho en la sección anterior.

<p align="center">
  <img src="https://github.com/user-attachments/assets/2bdb1f64-903f-42a4-b02a-e9cca8f0ceb2" alt="Diagrama de Componentes" width="700"/>
</p>

### Descripción de interfaces

Como usted puede ver en el diagrama se incluyen diversas interfaces que encontrara descritas en breve.

- **Page Request Interface:** Permite al **Frontend** solicitar páginas completas y enviar formularios sin recarga, a través de _**Inertia.js**_.
- **Page Resolution Interface:** Transfiere la solicitud del usuario al **Backend**, quien responde con el componente y datos necesarios para el **Frontend**.
- **Data Access Interface:** Facilita al **Backend** la consulta y manipulación de datos persistentes usando _**Eloquent**_, _**Query Builder**_ o _**PDO**_.

### Justificacion de la Arquitectura

Se ha optado por seguir la arquitectura clásica Modelo-Vista-Controlador (MVC) debido a sus múltiples ventajas: separación de responsabilidades, facilidad de prueba, y escalabilidad. Esta estructura permite distribuir de forma clara la lógica de negocio, la gestión de datos y la presentación, favoreciendo el mantenimiento y la evolución del sistema.

Además, la elección de las tecnologías que implementan esta arquitectura se alinea con los requisitos no funcionales del sistema:

- **Backend (Laravel):** Laravel incorpora herramientas que permiten mejorar el rendimiento, como el cacheo de vistas, rutas y respuestas; además del sistema de colas para ejecutar tareas pesadas de forma asincrónica (como generar PDFs o enviar correos).
- **Frontend (React):** Aunque Laravel incluye soporte para Server Side Rendering, cada interacción del usuario implicaría una recarga completa de página. Para evitar esto y mejorar la experiencia del usuario, se seleccionó React, que permite renderizado dinámico y navegación asincrónica, reduciendo significativamente la latencia perceptible y la carga por solicitud al servidor (cuánto contenido se le pide al servidor por solicitud).

En cuanto a la comunicación entre **Frontend** y **Backend**, se tomó una decisión clave: en lugar de usar _**APIs REST**_ o _**GraphQL**_, se adoptó _**Inertia.js**_. Esta tecnología permite conservar el control del routing en el Backend, lo cual favorece el correcto indexado por parte de los motores de búsqueda. Al tratarse de una aplicación con fines comerciales, esta elección favorece las estrategias de SEO, sin comprometer la experiencia de usuario ni introducir complejidad adicional.

# *Diseño de interfaces*
## **Prototipo**

Usted puede acceder al prototipo interactivo mediante el siguiente [link](https://www.figma.com/proto/cMOBpx0dI6sTIrKlO0jFEK/Training-Corporation-Prototipo?node-id=2-2&p=f&t=H4GtJ0TgjRXyjxv7-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=2%3A2).

## **Prueba de prototipo**

<table border="1" cellpadding="5" cellspacing="0">
  <thead>
    <tr>
      <th>ID de Caso</th>
      <th>Escenario</th>
      <th>Pasos de Prueba</th>
      <th>Resultado Esperado</th>
      <th>Resultado Obtenido ()</th>
      <th>Estatus</th>
      <th>Comentarios</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>HU-01-CP1</td>
      <td>El cliente visualiza todos los servicios que ofrecen las líneas de negocio.</td>
      <td>1. Ingresar a la aplicación.<br>2. Hacer clic en la línea de negocio querida.<br>3. Visualizar servicios.</td>
      <td>El sistema debe mostrar el portafolio de servicios que ofrece esa línea de negocio.</td>
      <td>…</td>
      <td>…</td>
      <td>Aún no se realiza la funcionalidad</td>
    </tr>
    <tr>
      <td>HU-02-CP1</td>
      <td>El cliente autorizado accede al sistema.</td>
      <td>1. Ingresar a la aplicación.<br>2. Hacer clic en ‘registrar’.<br>3. Llenar los datos pedidos.<br>4. Hacer clic en ‘registrar’.<br>5. Esperar autorización por parte del administrador.<br>6. Iniciar sesión.</td>
      <td>El sistema permite el acceso al sistema.</td>
      <td>…</td>
      <td>…</td>
      <td>Aún no se realiza la funcionalidad</td>
    </tr>
    <tr>
      <td>HU-03-CP1</td>
      <td>Cliente autorizado visualiza condiciones de cotización.</td>
      <td>1. Ingresar a la aplicación.<br>2. Hacer clic en el botón debajo de ‘Cotiza aquí’.<br>3. Seleccionar línea de negocio deseada.<br>4. Iniciar sesión si no se ha hecho.<br>5. Visualizar condiciones.</td>
      <td>El sistema muestra todas las condiciones propuestas de la línea de negocio seleccionada.</td>
      <td>…</td>
      <td>…</td>
      <td>Aún no se realiza la funcionalidad</td>
    </tr>
    <tr>
      <td>HU-04-CP1</td>
      <td>Se visualizan los profesionales adecuados y disponibles.</td>
      <td>1. Ingresar a la aplicación.<br>2. Hacer clic en el botón debajo de ‘Cotiza aquí’.<br>3. Seleccionar la línea de negocio deseada.<br>4. Iniciar sesión si no se ha hecho.<br>5. Llenar condiciones según lo querido.<br>5. Darle clic en ‘Siguiente’.<br>7. Darle clic en ‘Finalizar’.<br>8. Observar profesionales.</td>
      <td>El sistema muestra el Abstract de cada profesional adecuado.</td>
      <td>…</td>
      <td>…</td>
      <td>Aún no se realiza la funcionalidad</td>
    </tr>
    <tr>
      <td>HU-05-CP1</td>
      <td>El cliente filtra profesionales por distintos criterios.</td>
      <td>1. Ingresar a la aplicación.<br>2. Hacer clic en el botón debajo de ‘Cotiza aquí’.<br>3. Seleccionar la línea de negocio deseada.<br>4. Iniciar sesión si no se ha hecho.<br>5. Llenar condiciones según lo querido.<br>6. Darle clic en ‘Siguiente’.<br>7. Darle clic en ‘Finalizar’.<br>8. Seleccionar filtro deseado.</td>
      <td>El sistema muestra solo los profesionales que cumplen los criterios.</td>
      <td>…</td>
      <td>…</td>
      <td>Aún no se realiza la funcionalidad</td>
    </tr>
    <tr>
      <td>HU-06-CP1</td>
      <td>El cliente selecciona un profesional específico.</td>
      <td>1. Ingresar a la aplicación.<br>2. Hacer clic en el botón debajo de ‘Cotiza aquí’.<br>3. Seleccionar la línea de negocio deseada.<br>4. Iniciar sesión si no se ha hecho.<br>5. Llenar condiciones según lo querido.<br>6. Darle clic en ‘Siguiente’.<br>7. Darle clic en ‘Finalizar’.<br>8. Visualizar profesionales.<br>9. Darle clic en ‘Seleccionar’.</td>
      <td>El sistema marca al profesional como seleccionado para cotización.</td>
      <td>…</td>
      <td>…</td>
      <td>Aún no se realiza la funcionalidad</td>
    </tr>
    <tr>
      <td>HU-07-CP1</td>
      <td>Envío exitoso de solicitud de cotización.</td>
      <td>1. Ingresar a la aplicación.<br>2. Hacer clic en el botón debajo de ‘Cotiza aquí’.<br>3. Seleccionar la línea de negocio deseada.<br>4. Iniciar sesión si no se ha hecho.<br>5. Llenar condiciones según lo querido.<br>6. Darle clic en ‘Siguiente’.<br>7. Darle clic en ‘Finalizar’.<br>8. Visualizar profesionales.<br>9. Darle clic en ‘Seleccionar’.<br>10. Darle clic en ‘Si, finalizar’.<br>11. Ver pantalla de confirmación de solicitud.</td>
      <td>El sistema confirma el envío y guarda la solicitud.</td>
      <td>…</td>
      <td>…</td>
      <td>Aún no se realiza la funcionalidad</td>
    </tr>
    <tr>
      <td>HU-10-CP1</td>
      <td>Registro de nuevo cliente.</td>
      <td>1. Ingresar a la aplicación.<br>2. Darle clic en ‘Registrarse’.<br>3. Llenar los datos pedidos.<br>4. Darle clic en ‘Registrar’.<br>5. Estar a la espera de autorización por parte del administrador.</td>
      <td>El sistema crea una cuenta con estado "Pendiente de autorización".</td>
      <td>…</td>
      <td>…</td>
      <td>Aún no se realiza la funcionalidad</td>
    </tr>
    <tr>
      <td>HU-12-CP1</td>
      <td>El administrador autoriza a un nuevo cliente.</td>
      <td>1. El administrador inicia sesión.<br>2. Visualiza la cuenta en estado pendiente.<br>3. Autoriza cuenta.</td>
      <td>El cliente queda habilitado para iniciar sesión.</td>
      <td>…</td>
      <td>…</td>
      <td>Aún no se realiza la funcionalidad</td>
    </tr>
    <tr>
      <td>HU-12-CP2</td>
      <td>El administrador deniega a un nuevo cliente.</td>
      <td>1. El administrador inicia sesión.<br>2. Visualiza la cuenta en estado pendiente.<br>3. Deniega cuenta.</td>
      <td>El cliente queda inhabilitado para iniciar sesión.</td>
      <td>…</td>
      <td>…</td>
      <td>Aún no se realiza la funcionalidad</td>
    </tr>
    <tr>
      <td>HU-13-CP1</td>
      <td>El usuario edita su perfil.</td>
      <td>1. Ingresar a la aplicación.<br>2. Iniciar sesión.<br>3. Visualizar información de usuario arriba a la derecha.<br>4. Darle clic en su nombre.<br>5. Visualizar perfil.<br>6. Darle clic en ‘Editar perfil’.<br>7. Hacer cambios deseados.<br>8. Darle clic en ‘Guardar cambios’.</td>
      <td>El sistema guarda y refleja los nuevos datos del perfil.</td>
      <td>…</td>
      <td>…</td>
      <td>Aún no se realiza la funcionalidad</td>
    </tr>
    <tr>
      <td>HU-14-CP1</td>
      <td>Envío automático de notificación.</td>
      <td>1. Ingresar a la aplicación.<br>2. Hacer clic en el botón debajo de ‘Cotiza aquí’.<br>3. Seleccionar la línea de negocio deseada.<br>4. Iniciar sesión si no se ha hecho.<br>5. Llenar condiciones según lo querido.<br>6. Darle clic en ‘Siguiente’.<br>7. Darle clic en ‘Finalizar’.<br>8. Visualizar profesionales.<br>9. Darle clic en ‘Seleccionar’.<br>10. Darle clic en ‘Si, finalizar’.<br>11. Ver pantalla de confirmación de solicitud.<br>12. Ingresar a correo ingresado a la hora de iniciar sesión.<br>13. Visualizar notificación de envío de solicitud.</td>
      <td>El cliente recibe un correo notificando la acción.</td>
      <td>…</td>
      <td>…</td>
      <td>Aún no se realiza la notificación</td>
    </tr>
    <tr>
      <td>HU-15-CP1</td>
      <td>Generación de cotización en PDF.</td>
      <td>1. Ingresar a la aplicación.<br>2. Hacer clic en el botón debajo de ‘Cotiza aquí’.<br>3. Seleccionar la línea de negocio deseada.<br>4. Iniciar sesión si no se ha hecho.<br>5. Llenar condiciones según lo querido.<br>6. Darle clic en ‘Siguiente’.<br>7. Darle clic en ‘Finalizar’.<br>8. Visualizar profesionales.<br>9. Darle clic en ‘Seleccionar’.<br>10. Darle clic en ‘Si, finalizar’.<br>11. Ver pantalla de confirmación de solicitud.<br>12. Ingresar a correo ingresado a la hora de iniciar sesión.<br>13. Visualizar notificación de envío de solicitud.<br>14. Visualizar PDF de cotización generado y enviado.</td>
      <td>El sistema envía archivo PDF con la cotización en el correo seleccionado.</td>
      <td>…</td>
      <td>…</td>
      <td>Aún no se realiza la funcionalidad</td>
    </tr>
  </tbody>
</table>

# Ceremonias
Durante este Sprint se tuvieron diversos espacios donde pudimos reunirnos y charlar sobre el proyecto, dada la naturaleza introuctoria de este Sprint no se incluyeron Dialy Meetings, sino interacción por chat y entrevistas. Véase los siguientes recursos:

- [Primera interacción](https://trainingcorpltda.sharepoint.com/:v:/s/InnTraining2/EWVmk30BmRNFqWl9Y_nVNvYBVa7wgoGk84luOyBP8yHkUA?e=VqrqzO)
- [Segunda interacción](https://eafit-my.sharepoint.com/:v:/g/personal/jpavendanb_eafit_edu_co/EfuaMJd8iSpOv6e-pqOzogMBpshuNqbi5zIjocR5poMtYA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=Wjrfxy)

A continuación se muestra la interacción via WhatsApp con el cliente.

<p align="center">
  <img src="https://github.com/user-attachments/assets/3f2cf36f-2a93-4650-b8d3-a342a9a60c23" alt="Vista del Backlog" width="700" height="500"/>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/72883031-22a2-43c6-a228-01861df44cb5" alt="Vista del Board" width="700" height="500"/>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/c018beb7-1850-432e-8e33-e765dbd1d6d8" alt="Detalle de ítem del proyecto" width="400" height="300"/>
</p>

