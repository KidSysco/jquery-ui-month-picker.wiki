<p>
    Type: Selector or jQuery or Element<br />
    Default: null.<br />
    Since: 2.8<br />
    An input element that is to be updated with the selected month from the month picker. Use the [[AltFormat option |AltFormat-Option]]</a> to change the format of the date within this field. Leave as blank for no alternate field.
</p>
<p>
    Set the option upon init.

    <pre>
$('.selector').MonthPicker({ AltField: '#field' });</pre>

    Get or set the option, after init.
<pre>
//getter
var AltField = $('.selector').MonthPicker('option', 'AltField');

//setter
$('.selector').MonthPicker('option', 'AltField': '#OtherField' );
</pre>
</p>