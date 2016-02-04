<h1>The jQuery UI Month Picker</h1>

[![Build Status](https://travis-ci.org/KidSysco/jquery-ui-month-picker.svg?branch=master)](https://travis-ci.org/KidSysco/jquery-ui-month-picker)
[![Built with Grunt](https://cdn.gruntjs.com/builtwith.png)](http://gruntjs.com/)

<p>The jQuery UI Month Picker Plugin is designed to allow user input for only a month and year when only that input is
required. Clicking on the year, allows the user to jump ahead or back 12 years at a time. Clicking anywhere on the
page, except on the month picker menu itself, will cause the month picker to hide. The Month Picker has lots of options
for date validation, setting the start year, using an icon button, input masking, internationalization and localization and more.</p>

<p>
 <b>jQuery UI Month Picker Home Page</b><br>
 <a href="https://kidsysco.github.io/jquery-ui-month-picker/" target="_new">https://kidsysco.github.io/jquery-ui-month-picker/</a>
</p>

<p>
 <b>jsFiddle with this Plugin</b><br>
 <a href="http://jsfiddle.net/kidsysco/JeZap/" target="_new">http://jsfiddle.net/kidsysco/JeZap/</a>
</p>

<h2>Upgrading from version 2.x.x?</h2>
<p>
Please read the <a href='UPGRADE.md'>3.x Upgrade Guide</a>
</p>

<h2>Prerequisites</h2>
<p>This plugin has been tested using the following configuration.</p>
<ul>
    <li>jQuery 1.11.3</li>
    <li>jQuery UI 1.11.4
        <ul>
            <li>jQuery UI Widget Factory required</li>
            <li>.button() plugin required</li>
            <li>.datepicker() plugin required</li>
            <li>.position() plugin optional (highly recommended see <a href='#position'>Position option</a>)</li>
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
&lt;script src="MonthPicker.min.js" type="text/javascript">&lt;/script>
</pre>

<h2>Source Code Example</h2>
<p>This plugin can only be called on a div, span, text input, or the HTML 5 Month Input Types as follows.</p>
<pre>
$('#TextBox1').MonthPicker({ StartYear: 2020, ShowIcon: false });
$('input[type=month]').MonthPicker().css('backgroundColor', 'lightyellow');
</pre>