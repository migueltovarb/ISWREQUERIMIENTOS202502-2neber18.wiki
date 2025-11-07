# 1. Introducción

## 1.1 Propósito
El propósito de este documento es describir los requerimientos del Sistema de Reservas de Salas Académicas. Este sistema permitirá gestionar la asignación y uso de salas dentro de la institución, facilitando la creación de reservas, confirmaciones, cancelaciones y administración de espacios.

Este documento servirá como referencia para desarrolladores, administradores, docentes, revisores y cualquier persona involucrada en el diseño, implementación, pruebas y mantenimiento del sistema.

## 1.2 Alcance
El Sistema de Reservas de Salas Académicas permitirá:

- Crear reservas dentro del horario permitido (7:00 a.m. – 9:00 p.m.)
- Confirmar o cancelar reservas
- Registrar inasistencias y aplicar sanciones
- Realizar reservas grupales
- Gestionar salas, disponibilidad y reportes
- Enviar notificaciones y recordatorios a usuarios
- Integrarse con el sistema institucional mediante correo o SSO

El sistema será accesible desde navegador web en computadoras y dispositivos móviles.

## 1.3 Definiciones, acrónimos y abreviaturas
| Término | Definición |
|---------|-----------|
| **Reserva** | Acción de apartar una sala en fecha y hora determinada para uso académico |
| **SSO** | Inicio de sesión único para autenticación institucional |
| **Administrador** | Usuario con permisos de gestión de salas, reportes y sanciones |
| **Inasistencia** | Cuando un usuario no confirma ni asiste a su reserva programada |
| **Correo institucional** | Cuenta oficial asignada por la institución a cada usuario |

## 1.4 Referencias
- Políticas internas de uso de salas académicas  
- Normativas institucionales de privacidad y protección de datos  
- Documentación técnica del SSO o API institucional

## 1.5 Visión general del documento
Este documento se organiza de la siguiente forma:

- **Sección 1:** Introducción y descripción general del propósito del sistema
- **Sección 2:** Descripción general del sistema, usuarios, ambiente y restricciones
- **Sección 3:** Requisitos de interfaz externa (usuario, hardware y software)
- **Sección 4:** Características y funcionalidades del sistema
