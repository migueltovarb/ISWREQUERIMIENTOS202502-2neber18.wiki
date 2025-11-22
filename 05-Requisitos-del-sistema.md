# **05 — Requisitos No Funcionales**

Los requisitos no funcionales definen los atributos de calidad, restricciones técnicas y consideraciones de operación que debe cumplir el Sistema de Reservas de Salas Académicas.

---

## **5.1 Rendimiento**

RNF-01: El sistema debe cargar la disponibilidad de salas en un tiempo máximo de **2 segundos**.  
RNF-02: Las operaciones principales (crear, cancelar, confirmar reservas) deben ejecutarse en **menos de 3 segundos**.  
RNF-03: El sistema debe soportar al menos **200 usuarios concurrentes**.

### **Escenario de Calidad – Latencia**
| ID | EC-RN01 |
|----|---------|
| **Fuente** | Usuario académico |
| **Estímulo** | Solicita visualizar disponibilidad de salas |
| **Artefacto** | Sistema |
| **Ambiente** | Operación normal |
| **Respuesta** | Se muestra la disponibilidad consultada |
| **Medida** | Tiempo de respuesta menor a **2 segundos** |

---

### **Escenario de Calidad – Escalabilidad**
| ID | EC-RN02 |
|----|---------|
| **Fuente** | Administrador institucional |
| **Estímulo** | Aumento de usuarios simultáneos realizando reservas |
| **Artefacto** | Sistema |
| **Ambiente** | Operación normal |
| **Respuesta** | El sistema sigue procesando solicitudes sin fallos |
| **Medida** | Soportar incremento de 50 → 200 usuarios concurrentes |

---

## **5.2 Seguridad**

RNF-04: Toda comunicación entre cliente y servidor debe realizarse mediante **HTTPS**.  
RNF-05: El acceso debe realizarse exclusivamente mediante **correo institucional o SSO**.  
RNF-06: Los datos sensibles deben almacenar y enviarse con **cifrado institucional**.  
RNF-07: El sistema debe cumplir con las políticas internas de **seguridad y privacidad**.  
RNF-08: Los intentos de acceso no autorizado deben registrarse para auditoría.

### **Escenario de Calidad – Seguridad**
| ID | EC-RN03 |
|----|---------|
| **Fuente** | Usuario no autorizado |
| **Estímulo** | Intenta acceder al sistema sin credenciales válidas |
| **Artefacto** | Sistema |
| **Ambiente** | Operación normal |
| **Respuesta** | Acceso bloqueado y registro de intento fallido |
| **Medida** | 100% de intentos no autorizados deben registrarse |

---

## **5.3 Usabilidad**

RNF-09: La interfaz debe ser intuitiva y diferenciada por rol.  
RNF-10: El sistema debe ser totalmente **responsivo**.  
RNF-11: La interfaz debe seguir el **Style Tile** oficial.  
RNF-12: Los mensajes deben ser claros y consistentes.  
RNF-13: Debe garantizarse contraste adecuado para legibilidad.

### **Escenario de Calidad – Usabilidad**
| ID | EC-RN04 |
|----|---------|
| **Fuente** | Nuevo usuario |
| **Estímulo** | Ingresa y busca crear una reserva |
| **Artefacto** | Interfaz gráfica |
| **Ambiente** | Operación normal |
| **Respuesta** | Encuentra y ejecuta la acción sin asistencia |
| **Medida** | Debe completar la tarea en menos de **1 minuto** |

---

## **5.4 Confiabilidad**

RNF-14: Disponibilidad mínima del **97% anual**.  
RNF-15: Recuperación del estado de reservas ante fallos.  
RNF-16: Validaciones para evitar duplicidad de reservas.  
RNF-17: Registro de errores técnicos disponible solo para administradores.

### **Escenario de Calidad – Recuperación**
| ID | EC-RN05 |
|----|---------|
| **Fuente** | Fallo inesperado del sistema |
| **Estímulo** | Corte de energía / caída de servidor |
| **Artefacto** | Sistema |
| **Ambiente** | Producción |
| **Respuesta** | El sistema restaura el estado de las reservas sin pérdida |
| **Medida** | Recuperación completa en menos de **60 segundos** |

---

## **5.5 Mantenibilidad**

RNF-18: Desarrollo modular.  
RNF-19: Código documentado siguiendo buenas prácticas.  
RNF-20: El diseño debe permitir agregar funcionalidades sin romper la arquitectura.

### **Escenario de Calidad – Facilidad de Modificación**
| ID | EC-RN06 |
|----|---------|
| **Fuente** | Equipo de desarrollo |
| **Estímulo** | Solicitud de agregar un nuevo tipo de sala |
| **Artefacto** | Sistema |
| **Ambiente** | Desarrollo / Producción |
| **Respuesta** | El sistema se modifica, prueba y despliega sin afectar otras funciones |
| **Medida** | El cambio debe implementarse en **menos de 40 horas/hombre** |

---

## **5.6 Portabilidad**

RNF-21: Compatible con Chrome, Firefox, Edge y Safari.  
RNF-22: Debe operar correctamente en Windows, Linux, macOS, Android y iOS.

---

## **5.7 Base de Datos**

RNF-23: Debe utilizar base de datos SQL.  
RNF-24: Debe garantizar integridad referencial y transaccional.  
RNF-25: Los datos deben almacenarse normalizados.

---

## **5.8 Dependencias Operativas**

RNF-26: Dependencia del servicio SSO o correo institucional.  
RNF-27: Requiere conexión estable a internet.  
RNF-28: Los administradores deben mantener actualizadas salas y horarios.
