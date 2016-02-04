<p>
    Type: Int<br />
    Default: Current Year<br />
    Sets the starting year in the month picker. This option will override all other start year behaviors.
</p>
<p>
    Set the option upon init.
    <pre>$('.selector').MonthPicker({ StartYear: 2023 });</pre>

    Get or set the option, after init.
<pre>
//getter
var disabled = $('.selector').MonthPicker('option', 'StartYear');

//setter
$('.selector').MonthPicker('option', 'StartYear', false );
</pre>
</p>