<p>
    <h3>ShowIcon</h3>
    Type: Boolean<br />
    Default: true<br />
    Shows an icon that opens the month picker. Without an icon, the month picker menu will show upon focus of the text box.
</p>
<p><br>
    Set the option upon init.
    <pre>$('.selector').MonthPicker({ ShowIcon: true });</pre>

    Get or set the option, after init.
<pre>
//getter
var disabled = $('.selector').MonthPicker('option', 'ShowIcon');

//setter
$('.selector').MonthPicker('option', 'ShowIcon', false );
</pre>
</p>