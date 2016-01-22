
<p>
    <h3>ButtonIcon</h3>
    Type: String<br />
    Default: ui-icon-calculator<br />

    Allows setting a different primary <a href='http://api.jqueryui.com/theming/icons/'>icon class name</a> for the default icon. Feel free to use this option in your custom buttons as show in the <a href='https://github.com/KidSysco/jquery-ui-month-picker/wiki/Options-:-ButtonIcon'>Button option</a> examples.
</p>
<p><br>
    Set the option upon init.
    <pre>$('.selector').MonthPicker({ ButtonIcon: 'ui-icon-clock' });</pre>

    Get or set the option, after init.
<pre>
//getter
var image = $('.selector').MonthPicker('option', 'ButtonIcon');

//setter
$('.selector').MonthPicker('option', 'ButtonIcon', false );
</pre>
</p>