<p>
    Type: Selector or jQuery or Element<br />
    Default: null.<br />
    Since: 2.8<br />
    An input element that is to be updated with the selected month from the month picker. Use the <a href='https://github.com/KidSysco/jquery-ui-month-picker/wiki/AltFormat-Option'>AltFormat</a> option to change the format of the date within this field. Leave as blank for no alternate field.
</p>
<p>
    Set the option upon init.

    <pre>
$('.selector').MonthPicker({ AltField: '#field' });</pre>

    Get or set the option, after init.
<pre>
//getter
var disabled = $('.selector').MonthPicker('option', 'AltField');

//setter
$('.selector').MonthPicker('option', 'AltField': '#OtherField' );
</pre>
</p>