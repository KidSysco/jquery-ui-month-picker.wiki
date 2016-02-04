<p>
    Type: Bool<br />
    Default: false<br />
    Directs the MonthPicker to use the <a href="http://digitalbush.com/projects/masked-input-plugin/">Digital Bush Masked Input jQuery Plugin</a> on text inputs, the plugin must be loaded to the page if this option is to be used. This option will be ignored if the HTML 5 Input Type is used.
</p>
<p>
In version 2.4 and later the mask is constructed according to the <a href='https://github.com/KidSysco/jquery-ui-month-picker/wiki/MonthFormat-Option'>MonthFormat option</a>.
</p>
<p>
<b>NOTE:</b> numeric literals in the MonthFormat will be editable by the user, if this is not the desired behavior you will have to use the <a href='http://digitalbush.com/projects/masked-input-plugin/'>.mask()</a> method manually.
</p>
<p>
    Set the option upon init.
    <pre>$('.selector').MonthPicker({ UseInputMask: true });</pre>

    Get or set the option, after init.
<pre>
//getter
var disabled = $('.selector').MonthPicker('option', 'UseInputMask');

//setter
$('.selector').MonthPicker('option', 'UseInputMask', false );
</pre>
</p>