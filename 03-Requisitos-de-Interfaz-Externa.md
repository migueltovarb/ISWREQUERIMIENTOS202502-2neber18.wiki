# 3. Requisitos de Interfaz Externa

Los requisitos de interfaz externa describen cómo el sistema interactúa con el usuario, el hardware, otros sistemas de software y los canales de comunicación institucional.

---

## 3.1 Interfaz de Usuario

El sistema contará con una interfaz web accesible desde navegadores modernos. Sus características principales incluyen:

### ● Características generales de la interfaz

- Diseño responsivo adaptable a computadoras, tabletas y dispositivos móviles.
- Formularios claros para crear, confirmar y cancelar reservas.
- Pantalla de inicio de sesión mediante correo institucional o SSO.
- Calendario visual para consultar disponibilidad de salas.
- Panel exclusivo para administradores con opciones de gestión de salas, horarios, reportes e inasistencias.
- Navegación organizada por rol: **estudiante**, **docente** y **administrador**.
- Mensajes de confirmación, error y advertencia consistentes y fácilmente visibles.

---

### ● Style Tile (Estilo visual)

#### Paleta de colores
- **Azul institucional (primario):** `#1E88E5`
- **Naranja de acento (secundario):** `#FFB300`
- **Gris claro (tarjetas):** `#F5F5F5`
- **Gris oscuro (fondos):** `#212121`

#### Tipografía
- **Títulos:** Roboto Bold  
- **Contenido:** Roboto Regular

#### Botones
- **Primario:** fondo azul, texto blanco, borde redondeado.  
- **Secundario:** borde azul, fondo blanco, texto azul.  
- **Hover:** sombra ligera + tono más oscuro del color primario.

#### Iconografía
- Estilo lineal (outline).
- Usados para: reservas, notificaciones, salas, usuarios y reportes.

---

## 3.2 Interfaz de Hardware

El sistema no requiere hardware especializado. Los requisitos mínimos son:

- Dispositivo con navegador web funcional (PC, portátil, tablet o smartphone).
- Conexión estable a internet para recibir y enviar datos.
- No se requieren escáneres, sensores ni periféricos especializados.

---

## 3.3 Interfaz de Software

El sistema interactuará con los siguientes servicios externos:

- **Servicio de Autenticación Institucional (SSO):** valida identidad de estudiantes, docentes y administradores.
- **Servicio de Correo Institucional:** envío de notificaciones de creación, cancelación, recordatorios e inasistencias.
- **APIs Institucionales** (si están disponibles): sincronización de usuarios, horarios u otra información académica.

### ● Datos intercambiados

**Datos de usuario:**
- Correo institucional  
- Nombre  
- Rol  

**Datos de reserva:**
- Sala  
- Fecha  
- Hora  
- Estado  

**Mensajes enviados:**
- Alertas al correo institucional  
- Confirmación de reservas  
- Recordatorios  
- Notificaciones de inasistencias

---

## 3.4 Interfaz de Comunicaciones

El sistema utilizará los siguientes protocolos y formatos:

- **HTTPS:** comunicación segura entre cliente y servidor.
- **SMTP:** envío de correos institucionales.
- **JSON:** formato principal para intercambio de datos entre frontend y backend.

### ● Requisitos del canal de comunicación
- Toda información sensible debe transmitirse cifrada.
- El sistema debe cumplir las políticas internas de seguridad en red.
- Se debe garantizar sincronización precisa entre los módulos del sistema.

