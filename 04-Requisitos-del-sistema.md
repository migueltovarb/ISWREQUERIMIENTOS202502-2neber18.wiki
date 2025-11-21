5. Requisitos No Funcionales

Los requisitos no funcionales describen las propiedades de calidad, restricciones y criterios que debe cumplir el sistema para garantizar un funcionamiento adecuado, seguro y estable.

5.1 Rendimiento

Tiempo de respuesta:

El sistema debe responder a cualquier interacción del usuario en un tiempo máximo de 2 segundos bajo condiciones normales de carga.

La carga de la vista de calendario y disponibilidad no debe superar los 3 segundos, incluso con múltiples salas registradas.

Capacidad del sistema:

El sistema debe soportar al menos 200 usuarios concurrentes sin degradación significativa del rendimiento.

Las consultas de disponibilidad deben manejar solicitudes simultáneas de estudiantes y docentes.

Eficiencia del servidor:

Las operaciones de creación, cancelación y confirmación de reservas deben ejecutarse en menos de 1 segundo.

5.2 Confiabilidad

Disponibilidad:

El sistema debe estar disponible el 99% del tiempo, excluyendo periodos programados de mantenimiento.

Tolerancia a fallos:

El sistema debe recuperar automáticamente sesiones activas en caso de fallos temporales de red.

Los datos críticos (reservas, usuarios, asistencias) deben conservarse incluso si ocurre un apagón o interrupción.

Integridad de datos:

Las reservas creadas o canceladas deben reflejarse inmediatamente en la base de datos para evitar duplicidad o inconsistencias.

5.3 Seguridad

Autenticación:

El ingreso al sistema debe realizarse únicamente mediante correo institucional o SSO institucional.

Cifrado:

Toda comunicación debe realizarse mediante HTTPS.

Las contraseñas no deben almacenarse en texto plano.

Control de acceso:

El sistema debe diferenciar permisos entre estudiantes, docentes y administradores.

Los módulos de administración (salas, reportes, sanciones) deben estar restringidos únicamente a administradores.

Auditoría:

El sistema debe registrar automáticamente:

creación de reservas

cancelaciones

inasistencias

cambios realizados por administradores

5.4 Mantenibilidad

Documentación:

El sistema debe incluir documentación técnica, manual de usuario y guía rápida accesibles desde la plataforma.

Modularidad:

El código debe estar organizado en módulos independientes (reservas, usuarios, notificaciones, administración).

Facilidad de actualización:

Las actualizaciones del sistema no deben requerir la eliminación de datos existentes.

Deben poder añadirse nuevas salas o reglas sin modificar todo el sistema.

5.5 Portabilidad

Compatibilidad con navegadores:

El sistema debe funcionar en las versiones recientes de:

Google Chrome

Mozilla Firefox

Microsoft Edge

Safari

Adaptabilidad:

El sistema debe ser completamente responsivo y visualmente funcional en:

computadoras

tablets

teléfonos móviles

Implementación en distintos entornos:

El backend debe poder funcionar tanto en servidores Linux como Windows.

5.6 Usabilidad

Curva de aprendizaje:

El usuario promedio debe poder aprender a usar el sistema en menos de 10 minutos.

Accesibilidad:

Debe haber contraste adecuado entre texto y fondo.

Tamaño mínimo de fuente: 14px.

Botones grandes y legibles.

Interacción:

Los mensajes de error, advertencia y confirmación deben ser visibles y claros.

Cualquier error debe mostrar una instrucción para resolverlo.

5.7 Restricciones de Diseño

Lenguaje y Framework:

El sistema debe implementarse utilizando Python con Django para el backend.

Base de datos:

Debe utilizarse una base de datos SQL (PostgreSQL recomendado).

Navegador obligatorio:

Requiere conexión a internet y navegador actualizado.

Integración institucional:

El sistema debe respetar políticas de protección de datos y seguridad de la institución.