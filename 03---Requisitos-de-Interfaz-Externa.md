# 3. Requisitos de Interfaz Externa

## 3.1 Interfaces de usuario
El sistema contará con una interfaz web accesible desde cualquier navegador moderno.  
La pantalla principal mostrará las opciones según el tipo de usuario:

- Crear nueva reserva
- Ver reservas activas
- Confirmar asistencia
- Cancelar reservas
- Administración de salas (solo administradores)

La interfaz será responsiva, permitiendo su uso en computadoras, tabletas y dispositivos móviles.

### Wireframes de pantallas principales
- Pantalla de inicio
<img width="400px" height="400px" alt="image" src="https://github.com/user-attachments/assets/aa4dd277-222e-4925-a300-ef1b15ed87aa" />

- Crear nueva reserva
<img width="400px" height="400px" alt="image" src="https://github.com/user-attachments/assets/02d7b892-8078-41ba-b590-4dfd83cacb3f" />

- Ver reservas activas
<img width="400px" height="400px" alt="image" src="https://github.com/user-attachments/assets/06d7fb1a-8b8c-441b-9489-e1797a456bbf" />

- Administración de salas
<img width="400px" height="400px" alt="image" src="https://github.com/user-attachments/assets/2df46d0e-9f1f-431f-b013-d9bf877fda44" />


Los wireframes representan el diseño general de las pantallas e interacción del usuario con el sistema.

---

## 3.2 Interfaces de hardware
- No requiere hardware especializado.
- El sistema funcionará en:
  - Computadoras de escritorio
  - Portátiles
  - Teléfonos inteligentes
  - Tabletas
- Se requiere conexión a internet y un navegador web.

---

## 3.3 Interfaces de software
- Integración con:
  - Sistema de correo institucional
  - Sistema de autenticación institucional o SSO
  - Base de datos SQL para almacenar reservas, usuarios y salas
- Soporte para envío automático de correos y notificaciones internas.

---

## 3.4 Interfaces de comunicación
- Comunicación mediante protocolo **HTTPS**
- Envío de notificaciones vía:
  - Correo institucional
  - Mensajería interna del sistema
- Peticiones cliente-servidor mediante solicitudes HTTP/HTTPS
