<p>
    Type: Number or String<br />
    Default: 'fadeToggle'<br />
    Supported values: ['normal', 'fast', 'slow'] or number of milliseconds<br />
    Since: 2.4<br />
    Sets the speed of the animation used to open and close the menu.
</p>
<p>F
	You choose from three predefined speeds:
	<ul>
	<li>normal (the default) 400ms</li>
	<li>fast 200ms</li>
	<li>slow 600ms</li>
	</ul>

	Or you can specify the speed in milliseconds by passing in a number.
</p>
<p>
    Set the option upon init.
    <pre>$('.selector').MonthPicker({ Duration: 'fast' });</pre>

    Get or set the option, after init.
<pre>
//getter
var Duration = $('.selector').MonthPicker('option', 'Duration');

//setter
$('.selector').MonthPicker('option', 'Duration', 'fast' );
</pre>
</p>