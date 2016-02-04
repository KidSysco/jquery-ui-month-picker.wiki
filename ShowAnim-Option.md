<p>
    Type: String<br />
    Default: 'fadeIn'<br />
    Supported values: ['fadeIn', 'slideDown', 'none']<br />
    Since: 2.4</br>
    Sets the animation to use only when the  menu is open, you can disable the show animation by
    passing in none.
    <p>
    If you want to have the same animation for both opening and closing the menu use
    the <a href='https://github.com/KidSysco/jquery-ui-month-picker/wiki/Animation-Option'>Animation option</a> instead.
    </p>

    <p>
    To set the animation for closing the menu see the <a href='https://github.com/KidSysco/jquery-ui-month-picker/wiki/HideAnim-Option'>HideAnim option</a>.
    </p>
</p>
<p>
    Set the option upon init.
    <pre>$('.selector').MonthPicker({ ShowAnim: 'slideDown' });</pre>

    Get or set the option, after init.
<pre>
//getter
var ShowAnim = $('.selector').MonthPicker('option', 'ShowAnim');

//setter
$('.selector').MonthPicker('option', 'ShowAnim', 'slideDown' );
</pre>
</p>