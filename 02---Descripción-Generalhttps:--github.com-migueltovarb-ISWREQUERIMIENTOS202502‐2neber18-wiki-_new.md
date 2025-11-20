2. Descripción General
2.1 Perspectiva del producto

El Sistema de Reservas de Salas Académicas es una plataforma web que facilita la asignación y uso de salas dentro de la institución. El sistema se integra con el correo institucional y, de manera opcional, con el SSO o API institucional para validar la identidad de los usuarios.

El producto servirá como apoyo a la gestión académica institucional, reemplazando procesos manuales y permitiendo automatizar la consulta de disponibilidad, la creación de reservas, el envío de notificaciones y la administración de espacios y reportes.
<img width="500px" height="500px" alt="image" src="https://github.com/user-attachments/assets/9e5167ae-c796-4614-bcc7-d2af87b01d0d" />

<html>
<body>
<!--StartFragment--><h2 data-start="937" data-end="970"><strong data-start="940" data-end="970">2.2 Funciones del producto</strong></h2>
<p data-start="971" data-end="992">El sistema permitirá:</p>
<ul data-start="994" data-end="1314">
<li data-start="994" data-end="1047">
<p data-start="996" data-end="1047">Registrar usuarios mediante correo institucional.</p>
</li>
<li data-start="1048" data-end="1089">
<p data-start="1050" data-end="1089">Crear, confirmar y cancelar reservas.</p>
</li>
<li data-start="1090" data-end="1144">
<p data-start="1092" data-end="1144">Enviar notificaciones y recordatorios automáticos.</p>
</li>
<li data-start="1145" data-end="1193">
<p data-start="1147" data-end="1193">Registrar inasistencias y aplicar sanciones.</p>
</li>
<li data-start="1194" data-end="1241">
<p data-start="1196" data-end="1241">Gestionar salas, horarios y disponibilidad.</p>
</li>
<li data-start="1242" data-end="1284">
<p data-start="1244" data-end="1284">Generar reportes e indicadores de uso.</p>
</li>
<li data-start="1285" data-end="1314">
<p data-start="1287" data-end="1314">Permitir reservas grupales.</p>
</li>
</ul>
<p data-start="1316" data-end="1364"><em data-start="1316" data-end="1364">(Tu diagrama de flujo va luego en el Anexo B.)</em></p>
<hr data-start="1366" data-end="1369">
<h2 data-start="1371" data-end="1422"><strong data-start="1374" data-end="1422">2.3 Clases y características de los usuarios</strong></h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Tipo de usuario | Características y permisos
-- | --
Estudiante | Puede reservar salas, confirmar o cancelar, recibir notificaciones.
Docente | Puede reservar, supervisar grupos y validar asistencia.
Administrador | Gestiona salas, reportes, sanciones y configuración del sistema.

</div></div>
<hr data-start="1774" data-end="1777">
<h2 data-start="1779" data-end="1810"><strong data-start="1782" data-end="1810">2.4 Entorno de operación</strong></h2>
<p data-start="1811" data-end="1860">El sistema funcionará en los siguientes entornos:</p>
<ul data-start="1862" data-end="2111">
<li data-start="1862" data-end="1942">
<p data-start="1864" data-end="1942">Plataforma web accesible mediante navegador (Chrome, Firefox, Edge, Safari).</p>
</li>
<li data-start="1943" data-end="2009">
<p data-start="1945" data-end="2009">Compatible con computadoras, portátiles, celulares y tabletas.</p>
</li>
<li data-start="2010" data-end="2032">
<p data-start="2012" data-end="2032">Base de datos SQL.</p>
</li>
<li data-start="2033" data-end="2080">
<p data-start="2035" data-end="2080">Integración con SSO o correo institucional.</p>
</li>
<li data-start="2081" data-end="2111">
<p data-start="2083" data-end="2111">Conexión estable a internet.</p>
</li>
</ul>
<hr data-start="2113" data-end="2116">
<h2 data-start="2118" data-end="2169"><strong data-start="2121" data-end="2169">2.5 Restricciones de diseño e implementación</strong></h2>
<ul data-start="2170" data-end="2394">
<li data-start="2170" data-end="2213">
<p data-start="2172" data-end="2213">El sistema utilizará Python con Django.</p>
</li>
<li data-start="2214" data-end="2248">
<p data-start="2216" data-end="2248">Base de datos SQL obligatoria.</p>
</li>
<li data-start="2249" data-end="2303">
<p data-start="2251" data-end="2303">Autenticación mediante correo institucional o SSO.</p>
</li>
<li data-start="2304" data-end="2394">
<p data-start="2306" data-end="2394">El sistema debe cumplir políticas de privacidad y protección de datos de la institución.</p>
</li>
</ul>
<hr data-start="2396" data-end="2399">
<h2 data-start="2401" data-end="2437"><strong data-start="2404" data-end="2437">2.6 Documentación del usuario</strong></h2>
<p data-start="2438" data-end="2461">El sistema contará con:</p>
<ul data-start="2463" data-end="2606">
<li data-start="2463" data-end="2492">
<p data-start="2465" data-end="2492">Manual de usuario en PDF.</p>
</li>
<li data-start="2493" data-end="2536">
<p data-start="2495" data-end="2536">Guía rápida integrada en la plataforma.</p>
</li>
<li data-start="2537" data-end="2568">
<p data-start="2539" data-end="2568">Preguntas frecuentes (FAQ).</p>
</li>
<li data-start="2569" data-end="2606">
<p data-start="2571" data-end="2606">Tutoriales de uso inicial en video.</p>
</li>
</ul>
<hr data-start="2608" data-end="2611">
<h2 data-start="2613" data-end="2651"><strong data-start="2616" data-end="2651">2.7 Suposiciones y dependencias</strong></h2>
<ul data-start="2652" data-end="2905">
<li data-start="2652" data-end="2701">
<p data-start="2654" data-end="2701">Los usuarios disponen de conexión a internet.</p>
</li>
<li data-start="2702" data-end="2763">
<p data-start="2704" data-end="2763">El servicio de correo institucional o SSO está operativo.</p>
</li>
<li data-start="2764" data-end="2824">
<p data-start="2766" data-end="2824">La base de datos institucional funcionará correctamente.</p>
</li>
<li data-start="2825" data-end="2905">
<p data-start="2827" data-end="2905">Los administradores mantendrán actualizada la información de salas y horarios.</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>