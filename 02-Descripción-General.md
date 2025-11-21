<html>
<body>
<!--StartFragment--><h1 data-start="2805" data-end="2833"><strong data-start="2807" data-end="2833">2. Descripción General</strong></h1>
<h2 data-start="2835" data-end="2870"><strong data-start="2838" data-end="2870">2.1 Perspectiva del producto</strong></h2>
<p data-start="2871" data-end="3237">El Sistema de Reservas de Salas Académicas es una plataforma web diseñada para gestionar la asignación, disponibilidad y uso de salas dentro de la institución. El producto operará como un sistema independiente, pero se integrará con servicios institucionales como el correo institucional y, opcionalmente, con el SSO o API de usuarios para verificación de identidad.</p>
<p data-start="3239" data-end="3421">El sistema reemplaza procesos manuales de reserva y control de asistencia, ofreciendo automatización, trazabilidad y reportes. Además, interactúa con los siguientes actores externos:</p>
<ul data-start="3423" data-end="3677">
<li data-start="3423" data-end="3498">
<p data-start="3425" data-end="3498"><strong data-start="3425" data-end="3473">Usuarios académicos (estudiantes y docentes)</strong> que realizan reservas.</p>
</li>
<li data-start="3499" data-end="3592">
<p data-start="3501" data-end="3592"><strong data-start="3501" data-end="3536">Administradores institucionales</strong>, encargados de gestionar salas, reportes y sanciones.</p>
</li>
<li data-start="3593" data-end="3677">
<p data-start="3595" data-end="3677"><strong data-start="3595" data-end="3639">Servicios de autenticación institucional</strong>, utilizados para validar identidad.</p>
</li>
</ul>
<p data-start="3679" data-end="3741">El siguiente diagrama ilustra el contexto general del sistema:</p>
<p data-start="3743" data-end="3789"><em data-start="3743" data-end="3789"><img width="1002" height="658" alt="
<img width="6237" height="1709" alt="deepseek_mermaid_20251121_20ddc7" src="https://github.com/user-attachments/assets/2b16e6d9-55e9-488b-914e-e6377b3564e8" />
<img width="450" height="674" alt="image" src="https://github.com/user-attachments/assets/92a28e8f-f2f9-44bb-af8d-9528ae2e765c" />

" src="https://github.com/user-attachments/assets/a120c068-9507-488b-bd60-16c204460720" />

<hr data-start="3791" data-end="3794">
<h2 data-start="3796" data-end="3829"><strong data-start="3799" data-end="3829">2.2 Funciones del producto</strong></h2>
<p data-start="3830" data-end="3902">El sistema proporcionará las siguientes funciones agrupadas por módulos:</p>
<h3 data-start="3904" data-end="3937"><strong data-start="3908" data-end="3937">2.2.1 Gestión de usuarios</strong></h3>
<ul data-start="3938" data-end="4054">
<li data-start="3938" data-end="3997">
<p data-start="3940" data-end="3997">Registrar usuarios mediante correo institucional o SSO.</p>
</li>
<li data-start="3998" data-end="4054">
<p data-start="4000" data-end="4054">Permitir inicio de sesión y cierre de sesión seguro.</p>
</li>
</ul>
<h3 data-start="4056" data-end="4089"><strong data-start="4060" data-end="4089">2.2.2 Gestión de reservas</strong></h3>
<ul data-start="4090" data-end="4242">
<li data-start="4090" data-end="4131">
<p data-start="4092" data-end="4131">Crear, confirmar y cancelar reservas.</p>
</li>
<li data-start="4132" data-end="4168">
<p data-start="4134" data-end="4168">Validar disponibilidad de salas.</p>
</li>
<li data-start="4169" data-end="4200">
<p data-start="4171" data-end="4200">Permitir reservas grupales.</p>
</li>
<li data-start="4201" data-end="4242">
<p data-start="4203" data-end="4242">Registrar asistencia e inasistencias.</p>
</li>
</ul>
<h3 data-start="4244" data-end="4274"><strong data-start="4248" data-end="4274">2.2.3 Gestión de salas</strong></h3>
<ul data-start="4275" data-end="4431">
<li data-start="4275" data-end="4334">
<p data-start="4277" data-end="4334">Administrar información de salas, capacidad y recursos.</p>
</li>
<li data-start="4335" data-end="4371">
<p data-start="4337" data-end="4371">Configurar horarios disponibles.</p>
</li>
<li data-start="4372" data-end="4431">
<p data-start="4374" data-end="4431">Cambiar estado (disponible, en mantenimiento, ocupada).</p>
</li>
</ul>
<h3 data-start="4433" data-end="4461"><strong data-start="4437" data-end="4461">2.2.4 Notificaciones</strong></h3>
<ul data-start="4462" data-end="4586">
<li data-start="4462" data-end="4524">
<p data-start="4464" data-end="4524">Enviar recordatorios automáticos por correo institucional.</p>
</li>
<li data-start="4525" data-end="4586">
<p data-start="4527" data-end="4586">Enviar alertas por cancelaciones, aprobaciones o cambios.</p>
</li>
</ul> 

<h3 data-start="4588" data-end="4610"><strong data-start="4592" data-end="4610">2.2.5 Reportes</strong></h3>
<ul data-start="4611" data-end="4725">
<li data-start="4611" data-end="4645">
<p data-start="4613" data-end="4645">Generar reportes de ocupación.</p>
</li>
<li data-start="4646" data-end="4682">
<p data-start="4648" data-end="4682">Consultar historial de reservas.</p>
</li>
<li data-start="4683" data-end="4725">
<p data-start="4685" data-end="4725">Analizar indicadores de uso y sanciones.</p>
</li>
</ul>
<p data-start="4727" data-end="4783"><em data-start="4727" data-end="4783">()</em></p>
<hr data-start="4785" data-end="4788">
<h2 data-start="4790" data-end="4841"><strong data-start="4793" data-end="4841">2.3 Clases y características de los usuarios</strong></h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Tipo de usuario | Características / permisos
-- | --
Estudiante | Puede reservar salas, confirmar o cancelar, recibir notificaciones. Frecuencia de uso: media. Sin privilegios administrativos.
Docente | Puede reservar salas, supervisar grupos y validar asistencia. Frecuencia: media-alta. Requiere acceso a reportes parciales.
Administrador | Gestiona salas, reportes, sanciones y configuración del sistema. Frecuencia: alta. Requiere privilegios avanzados.

</div></div>
<hr data-start="5387" data-end="5390">
<h2 data-start="5392" data-end="5423"><strong data-start="5395" data-end="5423">2.4 Entorno de operación</strong></h2>
<p data-start="5424" data-end="5470">El sistema funcionará en el siguiente entorno:</p>
<ul data-start="5472" data-end="5812">
<li data-start="5472" data-end="5571">
<p data-start="5474" data-end="5571">Plataforma web accesible mediante navegador (Chrome 115+, Firefox 120+, Edge 110+, Safari 15+).</p>
</li>
<li data-start="5572" data-end="5657">
<p data-start="5574" data-end="5657">Compatible con equipos de escritorio, portátiles, tablets y dispositivos móviles.</p>
</li>
<li data-start="5658" data-end="5706">
<p data-start="5660" data-end="5706">Base de datos SQL (PostgreSQL 15 o similar).</p>
</li>
<li data-start="5707" data-end="5754">
<p data-start="5709" data-end="5754">Integración con SSO o correo institucional.</p>
</li>
<li data-start="5755" data-end="5812">
<p data-start="5757" data-end="5812">Requiere conexión mínima estable a internet (2 Mbps).</p>
</li>
</ul>
<hr data-start="5814" data-end="5817">
<h2 data-start="5819" data-end="5870"><strong data-start="5822" data-end="5870">2.5 Restricciones de diseño e implementación</strong></h2>
<h3 data-start="5872" data-end="5902"><strong data-start="5876" data-end="5902">Restricciones técnicas</strong></h3>
<ul data-start="5903" data-end="6063">
<li data-start="5903" data-end="5958">
<p data-start="5905" data-end="5958">El sistema debe implementarse en Python con Django.</p>
</li>
<li data-start="5959" data-end="5993">
<p data-start="5961" data-end="5993">Base de datos SQL obligatoria.</p>
</li>
<li data-start="5994" data-end="6063">
<p data-start="5996" data-end="6063">Autenticación exclusivamente mediante correo institucional o SSO.</p>
</li>
</ul>
<h3 data-start="6065" data-end="6103"><strong data-start="6069" data-end="6103">Restricciones organizacionales</strong></h3>
<ul data-start="6104" data-end="6174">
<li data-start="6104" data-end="6174">
<p data-start="6106" data-end="6174">El sistema debe cumplir políticas institucionales de uso de salas.</p>
</li>
</ul>
<h3 data-start="6176" data-end="6211"><strong data-start="6180" data-end="6211">Restricciones de privacidad</strong></h3>
<ul data-start="6212" data-end="6283">
<li data-start="6212" data-end="6283">
<p data-start="6214" data-end="6283">Debe cumplir la normativa de protección de datos de la institución.</p>
</li>
</ul>
<hr data-start="6285" data-end="6288">
<h2 data-start="6290" data-end="6326"><strong data-start="6293" data-end="6326">2.6 Documentación del usuario</strong></h2>
<p data-start="6327" data-end="6350">El sistema contará con:</p>
<ul data-start="6352" data-end="6498">
<li data-start="6352" data-end="6380">
<p data-start="6354" data-end="6380">Manual de usuario en PDF</p>
</li>
<li data-start="6381" data-end="6423">
<p data-start="6383" data-end="6423">Guía rápida integrada en la plataforma</p>
</li>
<li data-start="6424" data-end="6454">
<p data-start="6426" data-end="6454">Preguntas frecuentes (FAQ)</p>
</li>
<li data-start="6455" data-end="6498">
<p data-start="6457" data-end="6498">Tutoriales en video para el uso inicial</p>
</li>
</ul>
<hr data-start="6500" data-end="6503">
<h2 data-start="6505" data-end="6543"><strong data-start="6508" data-end="6543">2.7 Suposiciones y dependencias</strong></h2>
<ul data-start="6544" data-end="6787">
<li data-start="6544" data-end="6593">
<p data-start="6546" data-end="6593">Los usuarios disponen de conexión a internet.</p>
</li>
<li data-start="6594" data-end="6655">
<p data-start="6596" data-end="6655">El servicio de correo institucional o SSO está operativo.</p>
</li>
<li data-start="6656" data-end="6716">
<p data-start="6658" data-end="6716">La base de datos institucional funcionará correctamente.</p>
</li>
<li data-start="6717" data-end="6787">
<p data-start="6719" data-end="6787">Los administradores mantienen la información de salas actualizada.</p></li></ul><!--EndFragment-->
</body>
</html>

