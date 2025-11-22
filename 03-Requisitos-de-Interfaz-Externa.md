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

![Imagen de WhatsApp 2025-11-22 a las 15 04 16_7c93b86b](https://github.com/user-attachments/assets/d61a2169-43aa-47f4-bdb5-7ff9e8d69b70)

---

### 3.1.4 Dashboard (Panel Principal)

Vista principal del usuario autenticado, con acceso a módulos del sistema.

![Imagen de WhatsApp 2025-11-22 a las 15 04 39_62f8d40d](https://github.com/user-attachments/assets/8b61198c-15a4-4570-97a8-41a1f17b5794)
---

### 3.1.5 Listado de Salas

Pantalla que muestra todas las salas registradas.

📸 **Captura de pantalla:**

![ListadoSalas](PEGA_AQUI_URL_IMAGEN_LISTADO_SALAS)

---

### 3.1.6 Crear Sala

Formulario para añadir una nueva sala académica.

📸 **Captura de pantalla:**

![CrearSala](PEGA_AQUI_URL_IMAGEN_CREAR_SALA)

---

### 3.1.7 Editar Sala

Formulario para modificar los datos de una sala existente.

📸 **Captura de pantalla:**

![EditarSala](PEGA_AQUI_URL_IMAGEN_EDITAR_SALA)

---

### 3.1.8 Style Tile (Identidad Visual)

Define los colores, tipografías y estilo visual general de la plataforma.

📸 **Captura del Style Tile:**

![StyleTile](PEGA_AQUI_URL_IMAGEN_STYLE_TILE)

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
