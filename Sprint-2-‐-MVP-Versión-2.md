# 🧭 Sprint 2

## 🔀 Actualización Estrategia de Git y Flujo de Trabajo

**🎯 Objetivo:** Mantener un control claro del ciclo de vida del software y asegurar integraciones estables.

* **Modelo seguido:** **Git Flow simplificado (tres ramas)**

* **Ramas principales:**

  * `main`: Contiene el código en producción (siempre estable).
  * `development`: Rama base donde se integran cambios y nuevas funcionalidades.
  * `test`: Rama destinada específicamente al desarrollo y ejecución de **todo tipo de pruebas** del proyecto.

* **Flujo de trabajo:**

  1. Todo desarrollo se realiza en `development`.
  2. Una vez validado el desarrollo, se integra en **`test`** para ejecutar las pruebas correspondientes.
  3. Con pruebas aprobadas, se hace **merge a `main`**.
  4. `main` representa siempre la versión lista para despliegue.

* **Justificación:**

  * La rama `test` permite realizar y centralizar pruebas sin afectar `development` ni `main`.

---

## 📈 Segunda versión del Plan de Negocios

Este documento presenta nuestra segunda versión del Plan de negocios orientado a la **transformación digital de los servicios empresariales**, con el objetivo de complementar el enfoque inicial con aspectos estratégicos, financieros y técnicos que fortalecen la propuesta general del proyecto. Manteniendo nuestra primera versión como marco referencial.

---


### 6️⃣ Estrategia de Marketing y Ventas

---

### 7️⃣ Finanzas

#### 🧾 Presupuesto pre-operación
#### 🧮 Presupuesto de la operación
#### 📅 Primer año de operación
##### 📦 Tipo de producto o servicio a ofrecer y valor de venta por unidad o cliente:
##### 📈 Proyección en el primer año de operación:
#### ⚖️ Balance y punto de equilibrio

---

### 🧪 Protocolo Pruebas de Usabilidad

---

### 🧩 Pruebas Automáticas de Software

---

### 🤖 DESARROLLO DE CÓDIGO

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <thead>
    <tr style="background-color: #f2f2f2; text-align: center;">
      <th colspan="2"><strong>Desarrollo Sprint1</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="width: 25%;"><strong>Cumplimiento funcional</strong></td>
      <td>
        <ul>
          <li>¿Las historias de usuario planeadas para el Sprint 2 fueron implementadas correctamente en el MVP2?</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><strong>Gestión técnica del desarrollo</strong></td>
      <td>
        <ul>
          <li>¿Se usaron adecuadamente las herramientas de desarrollo como git?</li>
          <p><strong>Respuesta:</strong> Sí. Se evidenció un uso correcto de Git para control de versiones, manejo de ramas, commits y desarrollo.</p>
          <li>¿El repositorio contiene todo el código correspondiente al MVP 1?</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

---
