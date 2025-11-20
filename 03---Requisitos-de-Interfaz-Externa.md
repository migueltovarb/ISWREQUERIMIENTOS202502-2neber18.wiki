3. Requisitos de Interfaz Externa
3.1 Interfaz de usuario

El sistema contará con una interfaz web accesible desde navegadores modernos.
Las características principales de la interfaz serán:

Diseño responsivo adaptable a computadoras, tabletas y dispositivos móviles.

Formularios claros para creación, confirmación y cancelación de reservas.

Pantalla de inicio de sesión mediante correo institucional o SSO.

Calendario visual para consultar disponibilidad de salas.

Panel de administración para gestionar salas, horarios, reportes e inasistencias.

Mensajes de error y confirmación claros, consistentes y contextualizados.

Menú de navegación visible y accesible para cada tipo de usuario.

Todos los componentes seguirán los lineamientos de usabilidad establecidos por la institución.

3.2 Interfaz de hardware

El sistema no requiere hardware especializado. Solo necesita:

Dispositivos con capacidad de ejecutar un navegador (computadoras, portátiles, tabletas, celulares).

Acceso a red para enviar y recibir información del servidor.

No se utilizarán periféricos adicionales.

3.3 Interfaz de software

El sistema interactuará con los siguientes componentes externos:

Servicio de correo institucional: para envío de notificaciones automáticas.

Sistema SSO institucional (si aplica): autenticación centralizada de usuarios.

Base de datos SQL: almacenamiento de reservas, usuarios, salas, reportes e historial.

Servicios internos de la institución (opcional): APIs de horarios, autenticación o gestión académica.

Los datos intercambiados incluirán:

Información de usuarios (correo institucional, nombre, rol).

Datos de reserva (sala, fecha, horario, estado).

Información de notificaciones enviadas y recibidas.

Registros de asistencia e historial de uso.

3.4 Interfaz de comunicaciones

El sistema utilizará protocolos estándar para la transmisión de datos:

HTTP/HTTPS para comunicación segura entre cliente y servidor.

SMTP para el envío de correos institucionales automatizados.

JSON como formato principal para intercambio de datos entre frontend y backend.

Además:

Toda la información sensible se transmitirá mediante canales cifrados (HTTPS).

El sistema deberá cumplir políticas institucionales de seguridad en red.

Se garantizará la sincronización consistente de datos entre cliente y servidor.
