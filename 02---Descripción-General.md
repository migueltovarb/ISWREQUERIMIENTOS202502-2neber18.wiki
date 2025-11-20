2. Descripción General
2.1 Perspectiva del producto

El Sistema de Reservas de Salas Académicas es una plataforma web diseñada para gestionar la asignación, disponibilidad y uso de salas dentro de la institución. El producto operará como un sistema independiente, pero se integrará con servicios institucionales como el correo institucional y, opcionalmente, con el SSO o API de usuarios para verificación de identidad.

El sistema reemplaza procesos manuales de reserva y control de asistencia, ofreciendo automatización, trazabilidad y reportes. Además, interactúa con los siguientes actores externos:

Usuarios académicos (estudiantes y docentes) que realizan reservas.

Administradores institucionales, encargados de gestionar salas, reportes y sanciones.

Servicios de autenticación institucional, utilizados para validar identidad.

El siguiente diagrama ilustra el contexto general del sistema:
<img width="500px" height="500px" alt="image" src="https://github.com/user-attachments/assets/9e5167ae-c796-4614-bcc7-d2af87b01d0d" />

## 2.2 Funciones del producto
El sistema permitirá:

- Registrar usuarios mediante correo institucional
- Crear, confirmar y cancelar reservas
- Enviar notificaciones y recordatorios automáticos
- Registrar inasistencias y aplicar sanciones
- Gestionar salas, horarios y disponibilidad
- Generar reportes e indicadores de uso
- Permitir reservas grupales
<img width="500px" height="500px" alt="image" src="https://github.com/user-attachments/assets/5510f5c0-869b-46fb-b948-8962b44a89d3" />


## 2.3 Clases y características de los usuarios
| Tipo de usuario | Características y permisos |
|-----------------|---------------------------|
| **Estudiante** | Puede reservar salas, confirmar o cancelar, recibir notificaciones |
| **Docente** | Puede reservar, supervisar grupos y validar asistencia |
| **Administrador** | Gestiona salas, reportes, sanciones y configuración del sistema |

## 2.4 Entorno de operación
- Plataforma web accesible mediante navegador (Chrome, Firefox, Edge, Safari)
- Compatible con equipos de escritorio, portátiles, celulares y tabletas
- Base de datos SQL
- Integración con SSO o correo institucional
- Requiere conexión a internet

## 2.5 Restricciones de diseño e implementación
- El sistema utilizará Python con Django
- Base de datos SQL obligatoria
- Uso exclusivo de correo institucional para autenticación
- El sistema debe respetar políticas de privacidad y protección de datos

## 2.6 Documentación del usuario
El sistema contará con:

- Manual de usuario en PDF
- Guía rápida dentro de la plataforma
- Preguntas frecuentes (FAQ)
- Tutoriales de uso inicial en video

## 2.7 Suposiciones y dependencias
- Los usuarios tienen conexión a internet
- El servicio de correo institucional o SSO está disponible
- La base de datos operará correctamente
- Los administradores mantendrán información actualizada de salas y horarios
