# **03 — Requisitos de Interfaz Externa**

Los requisitos de interfaz externa describen cómo el sistema interactúa con los usuarios, el hardware, otros sistemas de software y los canales de comunicación institucional.

---

## **3.1 Interfaz de Usuario**

El sistema contará con una interfaz web accesible desde navegadores modernos. Sus características principales son:

### **Características generales de la interfaz**
- Diseño responsivo adaptable a computadoras, tabletas y dispositivos móviles.
- Formularios claros para crear, confirmar y cancelar reservas.
- Pantalla de inicio de sesión mediante correo institucional o SSO.
- Calendario visual para consultar disponibilidad de salas.
- Panel exclusivo para administradores con opciones de gestión de salas, horarios, reportes e inasistencias.
- Navegación diferenciada según rol (estudiante, docente, administrador).
- Mensajes de confirmación, error y advertencia consistentes y visibles.

---

## **3.1.1 Style Tile (Estilo Visual)**  
Este Style Tile define la identidad visual del Sistema, asegurando uniformidad y coherencia en todas las páginas.

### **Paleta de Colores**

| Rol | Uso | Código |
|-----|------|---------|
| **Primario – Azul institucional** | Navegación, botones principales | `#1E88E5` |
| **Secundario – Naranja de acento** | Botones de acción, alertas | `#FFB300` |
| **Gris claro** | Tarjetas, bordes, contenedores | `#F5F5F5` |
| **Gris oscuro (fondo)** | Fondos generales, modo oscuro | `#212121` |

---

### ** Tipografía**

| Uso | Fuente | Peso |
|------|---------|--------|
| Títulos y encabezados | Roboto | Bold |
| Contenido general | Roboto | Regular |

---

### ** Botones**

#### **Botón Primario**
- Fondo: Azul institucional (`#1E88E5`)
- Texto: Blanco
- Esquinas: Redondeadas
- **Hover:**  
  - Sombra ligera  
  - Azul más oscuro (`#1565C0`)

#### **Botón Secundario**
- Fondo: Blanco
- Borde: 2px Azul (`#1E88E5`)
- Texto: Azul institucional
- **Hover:**  
  - Fondo gris claro  
  - Sombra suave  

---

### ** Iconografía**
- Estilo: Lineal (outline)
- Color principal: Azul institucional (`#1E88E5`)
- Iconos recomendados:
  - Salas → edificio lineal
  - Reservas → calendario
  - Notificaciones → campana
  - Usuarios → silueta
  - Reportes → documento o gráfica lineal

---

### **📐 Componentes y Estilo General**

#### **Tarjetas (Cards)**
- Fondo: `#F5F5F5`
- Bordes redondeados
- Sombra suave
- Padding: 16–24px

#### **Navbar**
- Fondo azul institucional (`#1E88E5`)
- Texto blanco
- Hover: Azul oscuro + subrayado sutil

#### **Campos de Formulario**
- Fondo gris claro suave
- Borde gris (`#BDBDBD`)
- Radio: 6px
- **En focus:**  
  - Borde azul  
  - Sombra glow ligera  

---

### **📑 Ejemplo de Estilo Aplicado**
- La navegación usa fondo azul y texto blanco.
- Los botones principales destacan en azul con bordes redondeados.
- Las páginas usan fondo gris oscuro para un estilo moderno.
- Las tarjetas y formularios contrastan con gris claro.
- La iconografía outline mantiene una estética limpia y profesional.

---

## **3.2 Interfaz de Hardware**

El sistema no requiere hardware especializado. Requisitos mínimos:

- Dispositivo con navegador web funcional (PC, portátil, tablet o smartphone).
- Conexión estable a internet.
- No se requieren escáneres, sensores ni periféricos adicionales.

---

## **3.3 Interfaz de Software**

El sistema interactúa con los siguientes servicios externos:

### **Servicios Integrados**
- **Servicio de Autenticación Institucional (SSO):** valida identidad de estudiantes, docentes y administradores.
- **Correo Institucional:** envío de notificaciones, recordatorios y alertas.
- **APIs Institucionales (si existen):** sincronización de usuarios, horarios u otros datos académicos.

### **Datos intercambiados**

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
- Confirmaciones y recordatorios  
- Notificaciones de inasistencias  

---

## **3.4 Interfaz de Comunicaciones**

### **Protocolos y formatos**
- **HTTPS:** comunicación segura entre cliente y servidor.
- **SMTP:** envío de correos institucionales.
- **JSON:** formato principal de intercambio de datos.

### **Requisitos del canal de comunicación**
- Toda información sensible debe transmitirse cifrada.
- El sistema debe cumplir las políticas institucionales de seguridad.
- Debe garantizarse sincronización precisa entre módulos internos.

