<p>
    Type: String<br />
    Default: null.<br />
    Since: 2.8<br />
    The <a href='#monthformat'>MonthFormat</a> to be used for the <a href='https://github.com/KidSysco/jquery-ui-month-picker/wiki/AltField-Option'>AltField</a> option. This allows one month format to be shown to the user for selection purposes, while a different format is actually sent behind the scenes. For a full list of the possible formats see the <a href='https://api.jqueryui.com/datepicker/#utility-formatDate'>$.datepicker.formatDate()</a> function.
</p>
<p>
    Set the option upon init.

    <pre>
$('.selector').MonthPicker({ AltFormat: "yy-mm" });</pre>

    Get or set the option, after init.
<pre>
//getter
var disabled = $('.selector').MonthPicker('option', 'AltFormat');

//setter
$('.selector').MonthPicker('option', 'AltFormat': 'yy-mm' );
</pre>
</p>