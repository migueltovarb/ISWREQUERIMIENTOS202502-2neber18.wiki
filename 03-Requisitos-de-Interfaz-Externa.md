3. Requisitos de Interfaz Externa
3.1 Interfaz de usuario

El sistema contará con una interfaz web accesible desde navegadores modernos.
Las características principales son:

Diseño responsivo adaptable a computadoras, tabletas y dispositivos móviles.

Formularios claros para crear, confirmar y cancelar reservas.

Pantalla de inicio de sesión mediante correo institucional o SSO.

Calendario visual para consultar disponibilidad de salas.

Panel exclusivo para administradores con opciones de gestión de salas, horarios, reportes e inasistencias.

Navegación organizada por rol (estudiante, docente, administrador).

Mensajes de confirmación, error y advertencia consistentes y visibles.

Style Tile (estilo visual)

Para garantizar coherencia visual en la plataforma, se establece el siguiente estilo:

● Paleta de colores

Azul institucional (primario): #1E88E5

Naranja de acento (secundario): #FFB300

Gris claro para tarjetas: #F5F5F5

Gris oscuro para fondos: #212121

● Tipografía

Títulos: Roboto Bold

Contenido: Roboto Regular

● Botones

Primario: fondo azul, texto blanco, borde redondeado.

Secundario: borde azul, fondo blanco, texto azul.

Hover: sombra ligera + tono más oscuro del primario.

● Iconografía

Estilo lineal (outline).

Usados para: reservas, notificaciones, salas, usuarios y reportes.

3.2 Interfaz de hardware

El sistema no requiere hardware especializado.
Los requisitos mínimos son:

Dispositivo con navegador web funcional (PC, portátil, tablet o smartphone).

Conexión estable a internet para recibir y enviar datos.

No se utilizan escáneres, sensores ni periféricos especializados.

3.3 Interfaz de software

El sistema interactuará con los siguientes servicios externos:

Servicio de autenticación institucional (SSO):
Para validar la identidad de estudiantes, docentes y administradores.

Servicio de correo institucional:
Para enviar notificaciones de creación, cancelación, recordatorios e inasistencias.

APIs institucionales (si están disponibles):
Para sincronizar datos de usuarios, horarios o información académica.

Datos intercambiados

Datos de usuario: correo institucional, nombre, rol.

Datos de reserva: sala, fecha, hora, estado.

Mensajes y alertas enviados al correo institucional.

Confirmaciones de asistencia.

(Nota: la Base de Datos SQL se moverá correctamente a la Sección 5 como requisito no funcional.)

3.4 Interfaz de comunicaciones

El sistema requiere los siguientes protocolos:

HTTPS:
Utilizado para comunicación segura entre cliente y servidor.

SMTP:
Utilizado para el envío de correos institucionales.

JSON:
Formato principal para intercambio de datos entre frontend y backend.

Requisitos del canal de comunicación

Toda información sensible debe transmitirse cifrada.

El sistema debe cumplir las políticas internas de seguridad en red.

Se debe garantizar sincronización precisa entre los módulos del sistema.