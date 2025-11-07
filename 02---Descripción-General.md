# 2. Descripción del sistema

## 2.1 Perspectiva del producto
El sistema permitirá seleccionar una sala, elegir fecha y hora, confirmar asistencia, cancelar reservas y generar reportes de uso. El objetivo es organizar el acceso a los espacios y evitar conflictos de horario.

### Diagrama de contexto
<img width="921" height="614" alt="image" src="https://github.com/user-attachments/assets/9e5167ae-c796-4614-bcc7-d2af87b01d0d" />


---

## 2.2 Funciones del producto
- Registro de reservas
- Cancelación de reservas
- Confirmación de asistencia
- Notificaciones por correo y web
- Reportes de ocupación
- Gestión de salas (administración)
<img width="658" height="653" alt="image" src="https://github.com/user-attachments/assets/5510f5c0-869b-46fb-b948-8962b44a89d3" />




---

## 2.3 Clases de usuarios
| Usuario | Acciones |
|---------|----------|
| Estudiantes | Reservar, cancelar, confirmar asistencia |
| Docentes | Reservar y validar reservas de grupos |
| Administradores | Gestionar salas, reportes, sanciones |

---

## 2.4 Entorno Operativo
- Navegadores web modernos (Chrome, Edge, Firefox, Safari)
- Windows / Mac / Linux
- Android / iOS

## 2.5 Restricciones de diseño

Utilizar Python

Utilizar Django

Utilizar SQL como base de datos

## 2.6 Documentación para el Usuario

Manual de usuario básico.

Guía rápida de referencia.

Tutoriales de uso inicial en video.

## 2.7 Supuestos y dependencias

Se supone que los usuarios tienen acceso a dispositivos compatibles con la página.

Se supone que las actualizaciones seguirán siendo compatibles con navegador y sistema operativo.

Se supone que el sistema de inicio de sesión institucional podrá integrarse correctamente.

Se supone que los usuarios tienen conexión a una red de internet.