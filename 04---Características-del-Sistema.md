# 4. Características del Sistema

## 4.1 Historias de Usuario

### 4.1.1 Creación y Gestión de Reservas

| Código | Título |
|--------|--------|
| [HU_001](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2neber18/issues/1) | Crear reserva de sala |
| [HU_002](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2neber18/issues/2) | Seleccionar fecha y hora de reserva |
| [HU_003](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2neber18/issues/3) | Cancelar reserva |
| [HU_004](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2neber18/issues/4) | Confirmar asistencia |
| [HU_005](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2neber18/issues/5) | Ver historial de reservas |

---

### 4.1.2 Notificaciones

| Código | Título |
|--------|--------|
| [HU_006](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2neber18/issues/6) | Notificación de reserva creada |
| [HU_007](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2neber18/issues/7) | Recordatorio antes del inicio |
| [HU_008](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2neber18/issues/8) | Notificación de cancelación |
| [HU_009](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2neber18/issues/9) | Registro automático de inasistencias |

---

### 4.1.3 Administración de Salas

| Código | Título |
|--------|--------|
| [HU_010](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2neber18/issues/10) | Registrar una sala nueva |
| [HU_011](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2neber18/issues/11) | Editar información de salas |
| [HU_012](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2neber18/issues/12) | Eliminar salas |
| [HU_013](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2neber18/issues/13) | Establecer horarios restringidos |

---

### 4.1.4 Reportes

| Código | Título |
|--------|--------|
| [HU_014](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2neber18/issues/14) | Generar reporte de ocupación |
| [HU_015](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2neber18/issues/15) | Reporte de cancelaciones e inasistencias |

---

## 4.2 Requisitos Funcionales

| Código | Descripción |
|--------|-------------|
| RF01 | El sistema debe permitir crear reservas seleccionando sala, fecha y hora. |
| RF02 | El usuario podrá visualizar disponibilidad de salas en tiempo real. |
| RF03 | El sistema permitirá cancelar reservas hasta 2 horas antes sin sanción. |
| RF04 | El usuario deberá confirmar asistencia desde la plataforma. |
| RF05 | El sistema registrará inasistencias automáticamente. |
| RF06 | El administrador podrá agregar, modificar o eliminar salas. |
| RF07 | El sistema permitirá establecer restricciones de horario/uso. |
| RF08 | El sistema generará reportes de ocupación e historial. |
| RF09 | El sistema limitará a cada usuario a máximo 3 reservas activas. |
| RF10 | El acceso será mediante autenticación con correo institucional. |
| RF11 | El sistema almacenará la información en base de datos SQL. |
| RF12 | El sistema debe registrar fecha, hora y usuario de cada reserva. |

---

#### Style Tile de la interfaz de usuario

- **Paleta de colores:**
  - Color primario: Azul #1E88E5 (encabezados, botones principales).
  - Color secundario: Naranja #FFB300 (mensajes destacados, estados).
  - Color neutro claro: #F5F5F5 (fondos de tarjetas).
  - Color neutro oscuro: #212121 (fondo general).

- **Tipografía:**
  - Títulos y encabezados: *Roboto Bold* o similar sans-serif.
  - Texto de contenido: *Roboto Regular* o similar sans-serif.

- **Botones:**
  - Botón primario: fondo azul, texto blanco, bordes redondeados.
  - Botón secundario: borde azul, texto azul, fondo blanco.
  - Efecto hover: ligera sombra y oscurecimiento del color.

- **Iconografía:**
  - Iconos simples lineales (estilo outline) para reservas, salas, usuarios y notificaciones.



