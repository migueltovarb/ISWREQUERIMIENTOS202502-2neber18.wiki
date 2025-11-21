# **02 — Descripción General**

## **2.1 Perspectiva del producto**

El **Sistema de Reservas de Salas Académicas** es una plataforma web encargada de gestionar la asignación, disponibilidad y uso de salas dentro de la institución.

El sistema funciona como un componente independiente, pero se integra con:

- **Correo institucional**, utilizado para notificaciones y recordatorios.
- **Servicio de Autenticación Institucional (SSO o API de usuarios)** para validar la identidad de los usuarios.

El sistema reemplaza los procesos manuales existentes, proporcionando:

- Automatización  
- Trazabilidad  
- Historial de uso  
- Reportes administrativos  

### **Actores externos**

- **Usuarios académicos (estudiantes y docentes):** realizan reservas y consultas.
- **Administradores institucionales:** gestionan salas, reportes e inasistencias.
- **Servicios de autenticación institucional:** validan credenciales e identidad.

### **Diagrama de contexto**
<img width="2800px" height="900px" alt="image" src="https://github.com/user-attachments/assets/1e05cdf9-dfa6-44e1-97d1-5fdfbf989003" />


---

## **2.2 Funciones del producto**

El sistema ofrece las siguientes funcionalidades organizadas por módulos:

### **2.2.1 Gestión de usuarios**
- Registrar usuarios mediante correo institucional o SSO.
- Permitir inicio y cierre de sesión seguro.

### **2.2.2 Gestión de reservas**
- Crear nuevas reservas.
- Confirmar o cancelar reservas.
- Validar disponibilidad por fecha, sala y horario.
- Registrar asistencia e inasistencias.
- Permitir reservas grupales.

### **2.2.3 Gestión de salas**
- Administrar información de salas, recursos y capacidad.
- Configurar horarios disponibles.
- Actualizar estado de sala (disponible, ocupada, mantenimiento).

### **2.2.4 Notificaciones**
- Enviar recordatorios automáticos por correo institucional.
- Enviar alertas por cancelaciones o cambios en reservas.

### **2.2.5 Reportes**
- Generar reportes de ocupación.
- Consultar historial de reservas.
- Analizar indicadores de uso y sanciones.
<img width="1280px" height="600px" alt="image" src="https://github.com/user-attachments/assets/b9f3cbd3-5dd3-4d1f-b62d-d7d750bc7010" />

---

## **2.3 Clases y características de los usuarios**

| **Tipo de usuario** | **Características / Permisos** |
|---------------------|--------------------------------|
| **Estudiante** | Puede reservar, confirmar o cancelar salas; recibir notificaciones. Frecuencia: media. Sin permisos administrativos. |
| **Docente** | Puede reservar salas, supervisar grupos y validar asistencia. Frecuencia: media-alta. Acceso a reportes parciales. |
| **Administrador** | Gestiona salas, reportes, usuarios, asistencia y sanciones. Frecuencia: alta. Privilegios avanzados. |

### **Diagrama de clases**
*(Insertar aquí la imagen del diagrama de clases de tu wiki)*


---

## **2.4 Entorno de operación**

El sistema funcionará en:

- Plataforma web accesible mediante navegador:  
  Chrome 115+, Firefox 120+, Edge 110+, Safari 15+.
- Dispositivos: PC, portátiles, tablets y smartphones.
- Base de datos SQL (PostgreSQL 15 recomendado).
- Integración con SSO o correo institucional.
- Requiere conexión mínima a internet de **2 Mbps**.


---

## **2.5 Restricciones de diseño e implementación**

### **Restricciones técnicas**
- Implementación obligatoria en **Python con Django**.
- Uso de base de datos SQL.
- Autenticación mediante correo institucional o SSO.

### **Restricciones organizacionales**
- Debe cumplir las políticas institucionales de uso de salas.

### **Restricciones de privacidad**
- Cumplir normativa institucional de protección de datos.


---

## **2.6 Documentación del usuario**

El sistema incluirá:

- **Manual de usuario en PDF**
- **Guía rápida integrada**
- **Preguntas frecuentes (FAQ)**
- **Tutoriales en video para nuevos usuarios**


---

## **2.7 Suposiciones y dependencias**

- Los usuarios cuentan con acceso a internet.
- El servicio de correo institucional o SSO está operativo.
- La base de datos institucional funciona correctamente.
- Los administradores mantienen actualizados los datos de salas.
