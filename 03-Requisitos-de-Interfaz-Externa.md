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

# 🎨 3.1.1 Style Tile (Estilo Visual)

Este Style Tile define la identidad visual del **Sistema de Reserva de Salas Académicas**, asegurando uniformidad y coherencia en todas sus páginas y componentes.

---

## 🎨 Paleta de Colores

| Rol | Color | Código |
|-----|--------|---------|
| **Primario – Azul institucional** | Navegación, botones principales | `#1E88E5` |
| **Secundario – Naranja de acento** | Botones de acción, alertas | `#FFB300` |
| **Gris claro** | Tarjetas, bordes y contenedores | `#F5F5F5` |
| **Gris oscuro (fondo)** | Fondos generales, modo oscuro | `#212121` |

---

## ✍️ Tipografía

| Uso | Fuente | Peso |
|------|--------|-------|
| **Títulos y encabezados** | Roboto | Bold |
| **Contenido general** | Roboto | Regular |

> *Las fuentes deben importarse desde Google Fonts o mediante CDN.*

---

## 🔘 Botones

### **Botón Primario**
- Fondo: Azul institucional (`#1E88E5`)
- Texto: Blanco
- Esquinas: Redondeadas
- Hover:
  - Sombra ligera
  - Tono azul más oscuro (`#1565C0`)

### **Botón Secundario**
- Fondo: Blanco
- Borde: 2px Azul (`#1E88E5`)
- Texto: Azul institucional
- Hover:
  - Fondo gris claro
  - Sombra suave

---

## 🧩 Iconografía

- Estilo: **Lineal (outline)**
- Color principal: Azul institucional (`#1E88E5`)
- Iconos recomendados:
  - Salas → edificio lineal  
  - Reservas → calendario  
  - Notificaciones → campana  
  - Usuarios → silueta  
  - Reportes → documento o gráfica lineal

> Se recomienda usar Material Icons, Feather Icons o Lucide Icons.

---

## 📐 Componentes y Estilo General

### **Tarjetas (Cards)**
- Fondo: `#F5F5F5`
- Bordes redondeados
- Sombra suave
- Padding: 16–24px

### **Navbar**
- Fondo azul institucional (`#1E88E5`)
- Texto blanco
- Hover: Azul oscuro + subrayado sutil

### **Campos de Formulario**
- Fondo gris claro suave
- Borde gris (`#BDBDBD`)
- Radio 6px
- En focus:
  - Borde azul
  - Sombra glow ligera

---

## 📑 Ejemplo de Estilo Aplicado (Descripción)

- La navegación usa fondo azul con texto blanco.
- Los botones principales destacan en azul con bordes redondeados.
- Las páginas usan fondo gris oscuro para un estilo moderno.
- Las tarjetas y formularios tienen un contraste suave con gris claro.
- La iconografía outline mantiene una estética limpia y profesional.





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

