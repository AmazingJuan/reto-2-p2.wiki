# 🏁 Entrega Final

## 🧱 Pruebas Funcionales Manuales

Actualmente, se habían ejecutado pruebas manuales para las funcionalidades hechas durante **el sprint 1,** las cuales se pueden encontrar en el siguiente enlace del repositorio: [Diseño de casos de Prueba Funcionales - Sprint 1](https://github.com/AmazingJuan/reto-2-p2/wiki/Sprint-1-%E2%80%90-MVP-Versi%C3%B3n-1#dise%C3%B1o-de-casos-de-pruebas-funcionales)

Ahora, para estos **Sprints 2 y 3,** se diseñaron y planearon nuevas pruebas orientadas a validar las funcionalidades complementarias del sistema.
Estas pruebas se resumen en la siguiente tabla:

### 🧩 Diseño de casos de pruebas funcionales finales

<table border="1" cellpadding="5" cellspacing="0" style="width:100%; border-collapse:collapse;">
  <thead>
    <tr>
      <th>ID de Caso</th>
      <th>Escenario</th>
      <th>Pasos de Prueba</th>
      <th>Resultado Esperado</th>
      <th>Resultado Obtenido</th>
      <th>Estatus</th>
      <th>Comentarios</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>HU-07-CP1</td>
      <td>Enviar solicitud de cotización con lista válida</td>
      <td>El usuario pone la información de su organización, agrega uno o más servicios y selecciona la opción Cotizar ahora.</td>
      <td>La solicitud se registra con el estado Enviada o Pendiente y se muestra un mensaje de confirmación.</td>
      <td>El registro y la confirmación son visibles, y el estado en la base de datos es correcto.</td>
      <td>✅ Aprobado</td>
      <td>El flujo es estable y los tiempos de respuesta son adecuados.</td>
    </tr>
    <tr>
      <td>HU-08-CP1</td>
      <td>Aceptar y almacenar cotización vía API</td>
      <td>Se envía un payload completo con los datos del cliente, servicios, cantidades, precios y fecha.</td>
      <td>La API responde con éxito y se almacena la cotización con un ID único y sellos de fecha y hora.</td>
      <td>Se genera un ID único y el registro queda persistente y consultable.</td>
      <td>✅ Aprobado</td>
      <td>La integración es consistente y segura.</td>
    </tr>
    <tr>
      <td>HU-09-CP1</td>
      <td>Notificación automática con link a archivo de cotización</td>
      <td>Se genera una cotización y se verifica que el correo sea recibido.</td>
      <td>El solicitante recibe un correo automático con un link donde puede descargar el archivo adjunto y un resumen.</td>
      <td>El correo llega correctamente con el link válido y el resumen.</td>
      <td>✅ Aprobado</td>
      <td>La entrega es confiable y el formato legible.</td>
    </tr>
    <tr>
      <td>HU-09-CP2</td>
      <td>Descarga desde el link del archivo</td>
      <td>Se abre el correo, se oprime el botón con el link del archivo, se descarga el archivo adjunto y se verifica su contenido.</td>
      <td>El archivo se abre sin errores y los datos coinciden con la cotización.</td>
      <td>El archivo es íntegro y su contenido es consistente.</td>
      <td>✅ Aprobado</td>
      <td>Se confirma compatibilidad con visores PDF o Excel.</td>
    </tr>
    <tr>
      <td>HU-12-CP1</td>
      <td>Visualizar mis cotizaciones</td>
      <td>El usuario accede a la sección lista de cotizaciones.</td>
      <td>Se muestra un listado con las cotizaciones del cliente, ordenandolas según Auditoría, Formación o Consultoría</td>
      <td>Se visualizan únicamente las cotizaciones propias y el orden es correcto.</td>
      <td>✅ Aprobado</td>
      <td>La interfaz es clara.</td>
    </tr>
    <tr>
      <td>HU-12-CP2</td>
      <td>Acceso a detalle</td>
      <td>El usuario selecciona una cotizacion del listado para ver más información.</td>
      <td>Se muestran todos los datos completos de la cotización seleccionada.</td>
      <td>El detalle se muestra completo y coherente.</td>
      <td>✅ Aprobado</td>
      <td>La navegación es fluida y no se pierde el contexto.</td>
    </tr>
    <tr>
      <td>HU-14-CP1</td>
      <td>Vista admin con todas las cotizaciones</td>
      <td>El administrador inicia sesión y entra en la sección Cotizaciones (admin).</td>
      <td>Se muestra un listado con todas las cotizaciones y su respectivo estado.</td>
      <td>Se visualiza el conjunto completo de cotizaciones con carga estable.</td>
      <td>✅ Aprobado</td>
      <td>El rendimiento es adecuado.</td>
    </tr>
    <tr>
      <td>HU-20-CP1</td>
      <td>Crear nuevo servicio o línea de gestión</td>
      <td>El administrador accede al dashboard, selecciona Agregar servicio, completa la información y guarda.</td>
      <td>El registro se valida y se guarda correctamente, apareciendo de inmediato en el portafolio.</td>
      <td>El guardado es correcto y el servicio se muestra al instante.</td>
      <td>✅ Aprobado</td>
      <td>La experiencia de administración es simple y el portafolio se actualiza coherentemente</td>
    </tr>
    <tr>
      <td>HU-17-CP1</td>
      <td>Restablecer contraseña con link válido</td>
      <td>El usuario admin solicita el restablecimiento de su contraseña, abre el enlace vigente y define una nueva contraseña.</td>
      <td>El enlace se valida correctamente y la contraseña se actualiza de forma segura.</td>
      <td>La actualización es exitosa y se respeta el cierre de sesión previo.</td>
      <td>✅ Aprobado</td>
      <td>Se cumple la política de seguridad.</td>
    </tr>
    <tr>
      <td>HU-19-CP1</td>
      <td>Envío masivo de invitaciones (autorizados)</td>
      <td>El administrador accede a la sección de Autorizaciones, agrega los correos necesarios y envía las invitaciones.</td>
      <td>Cada invitado recibe un correo con un enlace al nuevo portafolio de servicios.</td>
      <td>Los correos se entregan correctamente.</td>
      <td>✅ Aprobado</td>
      <td>El proceso es ágil y los mensajes son claros para los usuarios.</td>
    </tr>
    <tr>
      <td>HU-11-CP1</td>
      <td>Actualizar contraseña de administrador</td>
      <td>El administrador autenticado accede a Configuración y cambia la contraseña cumpliendo la política establecida.</td>
      <td>La contraseña se actualiza y se confirma el cambio. El siguiente inicio de sesión es exitoso con la nueva clave.</td>
      <td>La actualización se realiza correctamente y la nueva clave funciona.</td>
      <td>✅ Aprobado</td>
      <td>Las validaciones de longitud y política son correctas.</td>
    </tr>
    <tr>
      <td>HU-13-CP1</td>
      <td>Descargar cotización (admin)</td>
      <td>El administrador accede a Cotizaciones, selecciona una cotización previamente generada y descarga el archivo mediante el link al archivo.</td>
      <td>La descarga se completa correctamente con un nombre de archivo informativo.</td>
      <td>El archivo se descarga sin errores.</td>
      <td>✅ Aprobado</td>
      <td>Funciona correctamente.</td>
    </tr>
  </tbody>
</table>

### 💬 Opinión frente a la experiencia

Durante esta fase, las pruebas permitieron verificar la estabilidad del flujo completo de nuestro producto.

**Fue una experiencia muy positiva,** ya que nos permitió como equipo comprender de manera práctica cómo cada componente del sistema interactúa con los demás y cómo las pruebas funcionales contribuyen directamente a la mejora del producto.
Además, estas pruebas no ayudaron a consolidar la comunicación entre los roles técnicos y de pruebas, facilitando la identificación y resolución temprana de errores. En conjunto, este proceso fortaleció la confianza del equipo en la versión final del software y garantizó una entrega más estable y alineada con los requerimientos del cliente.

---

## 🤖 Pruebas Automáticas de Software

---

## 🧠 Pruebas de Usabilidad

---

## 💻 Producto Software