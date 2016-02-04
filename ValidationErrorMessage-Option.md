<p>
    Type: Nullable String<br />
    Default: null<br />
    Sets the validation error message for use with text input types. Set to null to omit this behavior. This option will be ignored if the HTML 5 Input Type is used.
</p>
<p>
    Set the option upon init.
    <pre>$('.selector').MonthPicker({ ValidationErrorMessage: 'Invalid Date!' });</pre>

    Get or set the option, after init.
<pre>
//getter
var disabled = $('.selector').MonthPicker('option', 'ValidationErrorMessage');

//setter
$('.selector').MonthPicker('option', 'ValidationErrorMessage', null );
</pre>
</p>
