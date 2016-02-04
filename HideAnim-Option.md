<p>
    Type: String<br />
    Default: 'fadeOut'<br />
    Supported values: ['fadeOut', 'slideUp', 'none']<br />
    Since: 2.4<br />
    Sets the animation to use only when the menu is opened, you can disable the hide animation by
    passing in none.
    <p>
    If you want to have the same animation for both opening and closing the menu use
    the <a href='https://github.com/KidSysco/jquery-ui-month-picker/wiki/Animation-Option'>Animation option</a> instead.
    </p>

    <p>
    To set the animation for opening the menu see the <a href='https://github.com/KidSysco/jquery-ui-month-picker/wiki/ShowAnim-Option'>ShowAnim option</a>.
    </p>
</p>
<p>
    Set the option upon init.
    <pre>$('.selector').MonthPicker({ HideAnim: 'slideUp' });</pre>

    Get or set the option, after init.
<pre>
//getter
var HideAnim = $('.selector').MonthPicker('option', 'HideAnim');

//setter
$('.selector').MonthPicker('option', 'HideAnim', 'slideUp' );
</pre>
</p>