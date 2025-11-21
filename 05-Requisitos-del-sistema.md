5. Requisitos No Funcionales

Los requisitos no funcionales definen los atributos de calidad y restricciones técnicas que debe cumplir el Sistema de Reservas de Salas Académicas.

5.1 Rendimiento

RNF-01: El sistema debe cargar la disponibilidad de salas en un tiempo máximo de 2 segundos.

RNF-02: Las operaciones principales (crear, cancelar y confirmar reservas) deben ejecutarse en un máximo de 3 segundos.

RNF-03: El sistema debe soportar al menos 200 usuarios concurrentes sin afectar su rendimiento.

5.2 Seguridad

RNF-04: Toda comunicación entre cliente y servidor debe realizarse mediante el protocolo HTTPS.

RNF-05: El acceso al sistema debe realizarse exclusivamente mediante correo institucional o SSO.

RNF-06: Los datos sensibles deben ser almacenados y transmitidos utilizando cifrado aprobado por la institución.

RNF-07: El sistema debe cumplir las políticas institucionales de seguridad y protección de datos.

RNF-08: Los intentos de acceso no autorizado deben ser registrados para auditoría.

5.3 Usabilidad

RNF-09: La interfaz debe ser intuitiva y organizada por roles (estudiante, docente, administrador).

RNF-10: El sistema debe ser completamente responsivo y adaptarse a computadoras, tabletas y dispositivos móviles.

RNF-11: La tipografía, colores y elementos visuales deben seguir el Style Tile definido para el sistema.

RNF-12: Los mensajes de error, confirmación y advertencia deben ser claros y consistentes.

RNF-13: La interfaz debe garantizar contraste adecuado para asegurar legibilidad.

5.4 Confiabilidad

RNF-14: El sistema debe mantener una disponibilidad mínima anual del 97%.

RNF-15: El sistema debe recuperar el estado de las reservas en caso de fallos sin pérdida de información.

RNF-16: El sistema debe evitar la duplicidad de reservas mediante validaciones en tiempo real.

RNF-17: Los errores técnicos deben registrarse en archivos de log accesibles solo para administradores autorizados.

5.5 Mantenibilidad

RNF-18: El sistema debe desarrollarse de forma modular para facilitar la actualización y mantenimiento.

RNF-19: El código fuente debe estar documentado siguiendo buenas prácticas de desarrollo.

RNF-20: El diseño del sistema debe permitir agregar nuevas funcionalidades sin modificar la estructura principal.

5.6 Portabilidad

RNF-21: El sistema debe ser compatible con los navegadores modernos: Chrome, Firefox, Edge y Safari.

RNF-22: El sistema debe operar correctamente en Windows, Linux, macOS, Android y iOS.

5.7 Base de Datos

RNF-23: El sistema debe utilizar una base de datos SQL para almacenar toda la información.

RNF-24: La base de datos debe asegurar integridad referencial y consistencia transaccional.

RNF-25: Los datos deben almacenarse normalizados para evitar redundancias innecesarias.

5.8 Dependencias Operativas

RNF-26: El sistema depende del servicio de autenticación institucional (SSO) o correo institucional.

RNF-27: Requiere conexión estable a internet para su funcionamiento.

RNF-28: Los administradores deben mantener actualizada la información relacionada con salas y horarios.