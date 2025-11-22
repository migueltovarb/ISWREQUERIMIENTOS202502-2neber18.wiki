# 03 — Requisitos de Interfaz Externa

Los requisitos de interfaz externa describen cómo el sistema interactúa con los usuarios, el hardware, otros sistemas de software y los canales de comunicación institucional.

---

## 3.1 Interfaz de Usuario

El sistema cuenta con una interfaz web accesible desde navegadores modernos.  
A continuación se presentan las principales pantallas que componen el sistema.

---

### 3.1.1 Página de Inicio (Home)

Muestra el acceso principal al sistema, permitiendo iniciar sesión o registrarse.

![Imagen de WhatsApp 2025-11-22 a las 15 00 17_f1eea1b2](https://github.com/user-attachments/assets/2773480c-e21e-4d06-907f-fd6f78a20121)

---

### 3.1.2 Pantalla de Inicio de Sesión (Login)

Formulario donde el usuario ingresa sus credenciales.

![Imagen de WhatsApp 2025-11-22 a las 15 01 20_c67e054b](https://github.com/user-attachments/assets/417d5de3-f9ec-4d12-8d13-60fea437bab9)

---

### 3.1.3 Pantalla de Registro

Formulario utilizado para crear nuevas cuentas.

![Imagen de WhatsApp 2025-11-22 a las 15 13 31_04795886](https://github.com/user-attachments/assets/d6f02425-f00d-4508-9e44-25384edcb8ac)

---

### 3.1.4 Dashboard (Panel Principal)

Vista principal del usuario autenticado, con acceso a módulos del sistema.

![Imagen de WhatsApp 2025-11-22 a las 15 04 16_12a974ba](https://github.com/user-attachments/assets/d6a2e03e-ad1f-44b8-82c2-d74e41344c39)
---

### 3.1.5 Listado de Salas

Pantalla que muestra todas las salas registradas.

![Imagen de WhatsApp 2025-11-22 a las 15 04 39_db4463d7](https://github.com/user-attachments/assets/c368f7cf-259a-4e91-a5bb-366227dcb79d)

---

### 3.1.6 Crear Sala

Formulario para añadir una nueva sala académica.

![Imagen de WhatsApp 2025-11-22 a las 15 05 06_325c9441](https://github.com/user-attachments/assets/973e5b49-0f14-48b4-95b2-dd60dcc898cc)

---

### 3.1.7 Editar Sala

Formulario para modificar los datos de una sala existente.

![Imagen de WhatsApp 2025-11-22 a las 15 05 28_b44f47cf](https://github.com/user-attachments/assets/3325a80d-4557-4f7f-875a-78f38174824a)

---

### 3.1.8 Style Tile (Identidad Visual)

Define los colores, tipografías y estilo visual general de la plataforma.
<img width="1919" height="957" alt="image" src="https://github.com/user-attachments/assets/fa925a57-428e-4d48-9931-9cd67b046852" />
---

## 3.1.9 Características generales de la interfaz

- Diseño responsivo adaptable a computadores, tabletas y móviles.  
- Formularios claros para crear, editar y eliminar salas.  
- Pantalla de autenticación por correo institucional o SSO.  
- Menú y navegación basada en roles.  
- Mensajes de alerta consistentes.  
- Botones y colores definidos en el Style Tile.

---

## 3.2 Interfaz de Hardware

Requisitos mínimos:

- Dispositivo con navegador web (PC, portátil, tablet, smartphone).  
- Conexión estable a internet.  
- No requiere hardware adicional.

---

## 3.3 Interfaz de Software

### Servicios integrados:

- **SSO Institucional:** Validación de identidad.
- **Correo institucional:** Envío de alertas y recordatorios.
- **APIs académicas (si están disponibles).**

### Datos intercambiados:

**Usuario:** correo, nombre, rol.  
**Reserva:** sala, fecha, hora, estado.  
**Mensajes:** confirmaciones, recordatorios, alertas de inasistencia.

---

## 3.4 Interfaz de Comunicaciones

Protocolos y estándares utilizados:

- **HTTPS:** comunicación segura.
- **SMTP:** envío de correos.
- **JSON:** formato de intercambio de datos.

Requisitos adicionales:

- Toda información sensible debe transmitirse cifrada.
- Cumplimiento de políticas institucionales de seguridad.
- Sincronización interna consistente.

---
