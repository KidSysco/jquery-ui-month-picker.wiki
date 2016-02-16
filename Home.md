<p>Welcome to the The jQuery UI Month Picker Wiki Documenation. There are numerous links on the right leading to implementation articles, options, events and API call docs.</p>

<h2>Upgrading from version 2.x.x?</h2>
<p>
Please read the [[3.x Upgrade Guide|3.x-Upgrade-Guide]]</a>
</p>

<h2>Supported Versions</h2>
<p>
This plugin supports the following configuration with all modern browsers and even those ancient IE 8 - 10 browsers.
</p>

<ul>
    <li>jQuery 1.9.1+</li>
    <li>jQuery UI 1.9.2+
        <ul>
            <li>jQuery UI Widget Factory required</li>
            <li>.button() plugin required</li>
            <li>.datepicker() plugin required</li>
            <li>.position() plugin optional (highly recommended see [[Position option|Position-Option]])</li>
        </ul>
    </li>
    <li>(optional) <a target="_new" href="http://digitalbush.com/projects/masked-input-plugin/">Digital Bush Masked Input jQuery Plugin</a></li>
</ul>

<h2>Installation</h2>
<p>Attach all required CSS and JS files to the web page as follows...</p>
<pre>
&lt;link href="http://code.jquery.com/ui/1.10.2/themes/smoothness/jquery-ui.css" media="all" rel="stylesheet" type="text/css" />
&lt;link href="css/MonthPicker.min.css" media="all" rel="stylesheet" type="text/css" />

&lt;script src="http://ajax.googleapis.com/ajax/libs/jquery/1.9.1/jquery.min.js" type="text/javascript">&lt;/script>
&lt;script src="http://code.jquery.com/ui/1.10.2/jquery-ui.js" type="text/javascript">&lt;/script>
&lt;script src="https://raw.github.com/digitalBush/jquery.maskedinput/1.3.1/dist/jquery.maskedinput.min.js" type="text/javascript">&lt;/script>
&lt;script src="demo/MonthPicker.min.js" type="text/javascript">&lt;/script>
</pre>

<h2>Source Code Example</h2>
<p>This plugin can only be called on a div, span, text input, or the HTML 5 Month Input Types as follows.</p>
<pre>
$('#TextBox1').MonthPicker({ StartYear: 2020, ShowIcon: false });
$('input[type=month]').MonthPicker().css('backgroundColor', 'lightyellow');
</pre>