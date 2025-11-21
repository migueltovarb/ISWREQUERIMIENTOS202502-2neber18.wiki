5. Requisitos No Funcionales

El sistema deberá cumplir con los siguientes requisitos no funcionales, organizados por categoría:

5.1 Rendimiento

El sistema debe permitir cargar la disponibilidad de salas en menos de 2 segundos.

Las acciones principales (crear reserva, cancelar, confirmar asistencia) deben ejecutarse en un máximo de 3 segundos.

El sistema debe soportar al menos 200 usuarios concurrentes sin pérdida de rendimiento.

5.2 Seguridad

Toda comunicación entre el cliente y el servidor debe realizarse a través de HTTPS.

La autenticación debe realizarse exclusivamente con correo institucional o SSO.

Los datos sensibles (credenciales, información del usuario, historial) deben permanecer cifrados según políticas institucionales.

El sistema debe cumplir las normas internas de seguridad de la información de la institución.

5.3 Usabilidad

La interfaz debe ser intuitiva, con navegación clara por rol (estudiante, docente, administrador).

El sistema debe ser accesible para cualquier usuario sin necesidad de manual avanzado.

Los textos deben ser legibles y consistentes, siguiendo el Style Tile definido (tipografía Roboto, colores institucionales).

Debe incluir mensajes claros de error, advertencia y confirmación.

5.4 Confiabilidad

El sistema debe garantizar un tiempo de disponibilidad mayor al 97%.

En caso de fallo, el sistema debe recuperar el estado de las reservas sin pérdida de información.

Debe evitar duplicidad de reservas mediante validaciones estrictas en BD.

5.5 Mantenibilidad

El código deberá estar estructurado siguiendo buenas prácticas de Django (MTV, modularidad, reutilización).

La documentación técnica debe estar disponible para futuros mantenimientos.

El sistema debe permitir agregar nuevas salas, módulos o reglas sin reescribir la estructura base.

5.6 Portabilidad

El sistema debe funcionar correctamente en navegadores modernos:

Chrome

Firefox

Edge

Safari

Debe adaptarse correctamente a computadores, tabletas y dispositivos móviles (diseño responsivo).

5.7 Base de Datos

(Este punto es muy importante porque tu profe te lo criticó en el punto 3 por ponerlo en la parte equivocada)

La base de datos será SQL obligatoria para todas las operaciones.

Toda la información se almacenará de forma consistente: usuarios, salas, reservas e inasistencias.

La base de datos debe estar normalizada y permitir integridad en las transacciones.

5.8 Dependencias Operativas

El sistema depende del funcionamiento del SSO o del correo institucional.

Se requiere que la red institucional permita acceso externo al servidor del sistema.

Los administradores deberán mantener actualizada la información de salas.