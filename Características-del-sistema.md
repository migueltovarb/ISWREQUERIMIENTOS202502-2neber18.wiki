# 4. Características del Sistema

## 4.1 Historias de Usuario

### 4.1.1 Creación y Gestión de Reservas
| Código | Título |
|--------|--------|
| HU_001 | Crear reserva de sala |
| HU_002 | Seleccionar fecha y hora de reserva |
| HU_003 | Cancelar reserva |
| HU_004 | Confirmar asistencia |
| HU_005 | Ver historial de reservas |

### 4.1.2 Notificaciones
| Código | Título |
|--------|--------|
| HU_006 | Notificación de reserva creada |
| HU_007 | Recordatorio antes del inicio |
| HU_008 | Notificación de cancelación |
| HU_009 | Notificación de inasistencia |

### 4.1.3 Administración de Salas
| Código | Título |
|--------|--------|
| HU_010 | Registrar una sala nueva |
| HU_011 | Editar información de salas |
| HU_012 | Eliminar salas |
| HU_013 | Establecer horarios restringidos |

### 4.1.4 Reportes
| Código | Título |
|--------|--------|
| HU_014 | Generar reporte de ocupación |
| HU_015 | Consultar historial de reservas |
| HU_016 | Generar reporte de inasistencias |
| HU_017 | Reporte por facultad / tipo de usuario |


## 4.2 Requisitos Funcionales
| Código | Descripción |
|--------|-------------|
| RF01 | El sistema debe permitir crear reservas seleccionando sala, fecha y hora. |
| RF02 | El usuario podrá visualizar disponibilidad de salas en tiempo real. |
| RF03 | El sistema permitirá cancelar reservas antes del tiempo límite. |
| RF04 | El sistema enviará notificaciones y recordatorios por correo institucional. |
| RF05 | El usuario deberá confirmar asistencia desde la plataforma. |
| RF06 | El sistema registrará inasistencias automáticamente si no se confirma asistencia. |
| RF07 | El administrador podrá agregar, modificar o eliminar salas. |
| RF08 | El sistema permitirá establecer restricciones de horario según el tipo de sala. |
| RF09 | El sistema generará reportes de ocupación, historial y sanciones. |
| RF10 | El sistema limitará a cada usuario a máximo 3 reservas activas. |
| RF11 | Los docentes podrán validar reservas de sus grupos de clase. |
| RF12 | El acceso será mediante correo institucional autenticado. |
| RF13 | El sistema almacenará toda la información en base de datos SQL. |
| RF14 | El sistema deberá registrar fecha, hora, usuario y duración de cada reserva. |
| RF15 | El sistema enviará aviso de cancelación automática si excede tiempo de espera. |


## 4.3 Requisitos No Funcionales
| Código | Descripción |
|--------|-------------|
| RNF01 | El sistema deberá soportar mínimo 200 usuarios concurrentes. |
| RNF02 | El tiempo de respuesta no debe superar 3 segundos por consulta. |
| RNF03 | El sistema debe funcionar 24/7 con disponibilidad del 99%. |
| RNF04 | La interfaz debe ser accesible desde móvil y escritorio. |
| RNF05 | La experiencia de usuario será intuitiva y fácil de usar. |
| RNF06 | La comunicación debe ser segura mediante protocolo HTTPS. |
| RNF07 | El sistema debe cumplir normativas de protección de datos personales. |
| RNF08 | La base de datos deberá realizar copias de seguridad diarias. |
| RNF09 | En caso de caída, el sistema debe recuperarse automáticamente sin pérdida de datos. |
| RNF10 | El sistema debe permitir integración con servicios institucionales vía API o SSO. |
