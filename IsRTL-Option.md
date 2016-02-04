<p>

    Type: Boolean<br />
    Default: false<br />
    Since: 2.5<br />
    Sets the menu's run direction as right to left.
</p>
<p>
<b>IMPORTANT:</b> This option expects that the html or body tag's dir='rtl'.
</p>
<p>
    Set the option upon init.
    <pre>$('.selector').MonthPicker({ IsRTL: true });</pre>

    Get or set the option, after init.
<pre>
//getter
var IsRTL = $('.selector').MonthPicker('option', 'IsRTL');

//setter
$('.selector').MonthPicker('option', 'IsRTL', true );
</pre>
</p>