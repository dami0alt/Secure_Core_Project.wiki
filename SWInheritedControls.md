<hr />
<h1>SWTextbox</h1>
<p><code>versión 1.0</code></p>
<p>Control personalizado heredado de <code>TextBox</code> que encapsula validación de entrada, comportamiento visual y metadatos para integración con formularios de mantenimiento de datos. Pertenece al namespace <code>SecureCoreInheritedControl</code>.</p>
<hr />
<h2>Propiedades</h2>
<p><strong>'*'</strong> = obligatorio<br />
<strong>(P)</strong> = propiedad pública<br />
<strong>(R)</strong> = solo lectura desde fuera</p>
<ul>
<li>*<strong>(P) AllowedData</strong>: Tipo de dato permitido en el campo. Puede ser <code>Number</code>, <code>Text</code> o <code>Code</code>.</li>
<li>*<strong>(P) DatabaseName</strong>: Nombre del campo en la base de datos asociado al control.</li>
<li>*<strong>(P) NullSpace</strong>: Indica si se permite que el campo esté vacío (<code>true</code> por defecto).</li>
<li>*<strong>(R) IsValid</strong>: Estado de validación del contenido actual. Se actualiza automáticamente en el evento <code>Validating</code>.</li>
<li>*<strong>(P) IsForeignKey</strong>: Indica si el campo representa una clave foránea.</li>
</ul>
<blockquote>
<p>Nota: Estas propiedades permiten que el control se integre fácilmente en formularios de mantenimiento genéricos, facilitando el binding y la validación automática.</p>
</blockquote>
<hr />
<h2>Eventos y Comportamiento</h2>
<ul>
<li><strong>Enter</strong>: Si el contenido es válido, el fondo del control cambia a <code>LightYellow</code>.</li>
<li><strong>Leave</strong>: Restaura el color original del fondo.</li>
<li><strong>Validating</strong>: Ejecuta la validación según el tipo de dato configurado (<code>AllowedData</code>). Si la validación falla, se cancela el evento y se marca el control como inválido.</li>
</ul>
<hr />
<h2>Validación</h2>
<p>La validación se realiza automáticamente al salir del control (<code>Validating</code>). Se aplican las siguientes reglas:</p>

Tipo de dato (AllowedData) | Regla de validación | Expresión regular
-- | -- | --
Number | Solo dígitos | ^\d+$
Text | Letras y espacios | ^[a-zA-ZáéíóúÁÉÍÓÚñÑ ]+$
Code | Formato especial | ^[AEIOU][A-Z]{3}-\d{2}[13579]$


<blockquote>
<p>Si <code>NullSpace</code> es <code>false</code>, el campo no puede estar vacío.</p>
</blockquote>
<hr />
<h2>Uso recomendado</h2>
<p>Este control está diseñado para ser utilizado en formularios heredados que implementan mantenimiento de tablas simples. Su integración permite:</p>
<ul>
<li>Validación automática sin necesidad de código adicional.</li>
<li>Identificación del campo en la base de datos mediante <code>DatabaseName</code>.</li>
<li>Comportamiento visual coherente para mejorar la experiencia del usuario.</li>
</ul>
<hr />
<h2>Ejemplo de uso</h2>
<pre><code class="language-csharp">SWTextbox txtNombre = new SWTextbox();
txtNombre.AllowedData = DataType.Text;
txtNombre.DatabaseName = &quot;Nombre&quot;;
txtNombre.NullSpace = false;
</code></pre>
<hr />
