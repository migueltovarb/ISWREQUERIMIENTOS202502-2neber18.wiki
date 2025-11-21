# 1. Introducción

## 1.1 Propósito
El propósito de este documento es especificar de manera clara y estructurada los requerimientos del **Sistema de Reservas de Salas Académicas**.  
Este SRS servirá como referencia para desarrolladores, analistas, docentes, administradores, testers y demás interesados en el diseño, implementación y validación del sistema.

## 1.2 Alcance
El Sistema de Reservas de Salas Académicas permitirá gestionar la disponibilidad y el uso de salas dentro de la institución.  
Entre sus funciones principales se encuentran:

- Consultar la disponibilidad de salas por fecha y horario.  
- Crear, confirmar y cancelar reservas.  
- Registrar inasistencias y aplicar sanciones.  
- Administrar información de salas, horarios y capacidad.  
- Generar reportes de ocupación e historial de uso.  
- Enviar notificaciones y recordatorios a los usuarios.  

El sistema será accesible desde navegadores web en equipos de escritorio, portátiles y dispositivos móviles.

## 1.3 Definiciones, acrónimos y abreviaturas
- **Reserva:** acción de apartar una sala en una fecha y horario determinados para uso académico.  
- **SSO:** mecanismo de inicio de sesión único utilizado por la institución.  
- **Administrador:** usuario con permisos para gestionar salas, reportes, sanciones y parámetros del sistema.  
- **Inasistencia:** cuando un usuario no confirma ni asiste a una reserva programada.  
- **Correo institucional:** cuenta de correo oficial asignada por la institución a estudiantes y docentes.

## 1.4 Referencias
- Políticas institucionales de uso de salas académicas.  
- Normativas de privacidad y protección de datos de la institución.  
- Documentación técnica del sistema de autenticación institucional (SSO).  
- Plantilla de Especificación de Requerimientos de Software (SRS) de Karl E. Wiegers.

## 1.5 Visión general del documento
El documento se organiza en las siguientes secciones:

- **Sección 1:** Introducción y contexto general del sistema.  
- **Sección 2:** Descripción general del producto, usuarios, entorno y restricciones.  
- **Sección 3:** Requisitos de interfaz externa (usuario, hardware, software y comunicaciones).  
- **Sección 4:** Características del sistema, historias de usuario y requisitos funcionales.  
- **Sección 5:** Requisitos no funcionales y atributos de calidad del sistema.  
- **Anexos:** diagramas de contexto, diagramas de clases y otros modelos de apoyo.
