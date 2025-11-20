3. Requisitos de Interfaz Externa
3.1 Interfaz de usuario

El sistema contará con una interfaz web accesible desde navegadores modernos.
Principales características:

Diseño responsivo adaptable a computadoras, tabletas y dispositivos móviles.

Formulario para creación, confirmación y cancelación de reservas.

Inicio de sesión mediante correo institucional o SSO.

Calendario visual para consultar la disponibilidad de salas.

Panel para que administradores gestionen salas, horarios, reportes e inasistencias.

Notificaciones y mensajes de error claros y consistentes.

Menú de navegación visible y organizado según el rol del usuario.

3.2 Interfaz de hardware

El sistema no requiere hardware especializado.
Los requisitos mínimos son:

Dispositivo con capacidad para ejecutar un navegador web.

Acceso a internet para enviar y recibir datos.

No se utilizarán periféricos adicionales ni hardware exclusivo.

3.3 Interfaz de software

El sistema interactuará con:

Correo institucional: envío de mensajes y recordatorios automáticos.

SSO institucional (si aplica): autenticación centralizada de usuarios.

Base de datos SQL: almacenamiento de reservas, salas, usuarios y reportes.

APIs institucionales (opcional): validación de identidad o sincronización de horarios.

Datos intercambiados:

Credenciales de usuario (correo institucional).

Datos de reserva (sala, fecha, hora, estado).

Información de notificaciones enviadas.

Historial de uso y asistencia.

3.4 Interfaz de comunicaciones

El sistema utilizará protocolos estándar:

HTTPS: comunicación segura entre cliente y servidor.

SMTP: envío de correos institucionales automáticos.

JSON: formato principal para intercambio de datos.

Además:

Toda la información sensible se transmitirá cifrada.

El sistema cumplirá las políticas institucionales de seguridad en red.

Se garantizará coherencia entre frontend y backend mediante sincronización adecuada.