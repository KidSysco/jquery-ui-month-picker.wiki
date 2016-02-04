<p>
    Type: String<br />
    Since: 2.5<br />
    Default: button or focus only<br />
    Set the menu to open on both clicking the button and focusing on the associated input field.
</p>
<p>
    Set the option upon init.
    <pre>$('.selector').MonthPicker({ ShowOn: 'both' });</pre>

    Get or set the option, after init.
<pre>
//getter
var ShowOn = $('.selector').MonthPicker('option', 'ShowOn');

//setter
$('.selector').MonthPicker('option', 'ShowOn', 'both' );
</pre>
</p>
