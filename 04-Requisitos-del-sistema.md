5. Requisitos No Funcionales

Los requisitos no funcionales establecen las propiedades de calidad y restricciones que debe cumplir el sistema para asegurar un funcionamiento estable, seguro y eficiente.

5.1 Rendimiento
Tiempo de respuesta

El sistema debe responder a cualquier acción del usuario en menos de 2 segundos.

La carga del calendario y disponibilidad no debe superar los 3 segundos.

Capacidad

Debe soportar al menos 200 usuarios concurrentes sin degradación perceptible.

Las consultas de disponibilidad deben ejecutarse incluso bajo alta demanda.

Eficiencia

Crear, cancelar o confirmar reservas debe tomar menos de 1 segundo en el servidor.

5.2 Confiabilidad
Disponibilidad

El sistema deberá estar operativo el 99% del tiempo, excluyendo mantenimientos programados.

Tolerancia a fallos

Debe recuperar sesiones activas ante fallos temporales de red.

Las reservas, asistencias y usuarios no deben perderse ante reinicios o fallos eléctricos.

Integridad

Los cambios en una reserva deben reflejarse inmediatamente para evitar duplicados o inconsistencias.

5.3 Seguridad
Autenticación

El acceso debe realizarse únicamente mediante correo institucional o SSO institucional.

Cifrado

Toda comunicación deberá realizarse bajo HTTPS.

Las credenciales nunca deben almacenarse en texto plano.

Control de acceso

Los permisos deben diferenciar entre estudiantes, docentes y administradores.

Los módulos de gestión (salas, reportes, horarios) deben estar restringidos al administrador.

Auditoría

El sistema debe registrar automáticamente:

creación y cancelación de reservas

confirmaciones e inasistencias

acciones administrativas

5.4 Mantenibilidad
Documentación

Debe incluir documentación técnica, guía rápida y manual de usuario.

Modularidad

La arquitectura debe organizarse en módulos (reservas, usuarios, notificaciones, administración).

Actualizaciones

Las actualizaciones no deben requerir eliminar datos existentes.

Debe permitir agregar nuevas salas o reglas sin reescribir todo el sistema.

5.5 Portabilidad
Compatibilidad

Compatible con las versiones recientes de:

Chrome

Firefox

Edge

Safari

Adaptabilidad

Totalmente responsivo en:

PC

Laptop

Tablet

Smartphones

Multiplataforma

El backend debe poder ejecutarse tanto en Linux como Windows.

5.6 Usabilidad
Accesibilidad

Tamaño mínimo de letra: 14px.

Contrastes adecuados según estándares WCAG.

Facilidad de uso

El usuario debe aprender a usar el sistema en menos de 10 minutos.

Interacción

Mensajes de error, advertencia y confirmación deben ser visibles y fáciles de entender.

5.7 Restricciones de Diseño
Tecnologías

Backend desarrollado en Python con Django.

Base de datos

Uso obligatorio de una base de datos SQL (PostgreSQL recomendado).

Red

Requiere conexión a internet y navegador actualizado.

Normativas institucionales

Debe respetar las políticas de seguridad, privacidad y protección de datos de la institución.