<p>
    Type: String<br />
    Default: 'fadeToggle'<br />
    Supported values: ['fadeToggle', 'slideToggle', 'none']<br />
    Since: 2.4</br>
    Sets the animation to use when the menu both opens and closes, you can disable animation
    by passing in none.
    <p>
    If you want to have different animations for opening and closing the menu
    see the <a href='https://github.com/KidSysco/jquery-ui-month-picker/wiki/ShowAnim-Option'>ShowAnim</a> and <a href='https://github.com/KidSysco/jquery-ui-month-picker/wiki/HideAnim-Option'>HideAnim</a> options.
    </p>
</p>
<p>
    Set the option upon init.
    <pre>$('.selector').MonthPicker({ Animation: 'slideToggle' });</pre>

    Get or set the option, after init.
<pre>
//getter
var Animation = $('.selector').MonthPicker('option', 'Animation');

//setter
$('.selector').MonthPicker('option', 'Animation', 'slideToggle' );
</pre>
</p>