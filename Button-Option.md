
<p>
    Types:
    <ul>
    	<li>Function that returns jQuery</li>
    	<li>HTML string</li>
    	<li>jQuery selector</li>
    	<li>DOM element.</li>
	</ul>
<pre>WARNING: 
Make sure to escape/HTML encode any user (or database) input you pass to this option.  

Most JavaScript template engines will HTML encode data passed to the template by default.</pre>
Since: 2.5 <br>
    Default:
    <pre>
// Creates the default button.
Button: function(options) {
    // this refers to the associated input field.
    return $('&lt;span id="MonthPicker_Button_' + this.id + '" class="month-picker-open-button">' + options.i18n.buttonText + '&lt;/span>')
        .button({
            text: false,
            icons: {
                // Defaults to 'ui-icon-calculator'.
                primary: options.ButtonIcon
            }
        });
}
    </pre>
    Create or assign an existing element as a button that opens the month picker menu. Set to false to hide the button and show the menu upon focus of the text box.
</p>

<p><br>
If you just want to use a different <a href='http://api.jqueryui.com/theming/icons/'>icon class name</a> for the default icon see the <a href='#'>ButtonIcon option</a>.
</p>

<p>
    Create a button similar to the default button created by jQuery UI Datepicker's <a href='http://api.jqueryui.com/datepicker/#option-showOn'>showOn:</a> 'both' option.
<pre id='newelbtn'>
$('.selector').MonthPicker({
    Button: '&lt;button type="button" class="ui-datepicker-trigger">...&lt;/button>'
});
</pre>

    Create a button out of an image.
<pre>
$('.selector').MonthPicker({
    Button: '&lt;img src="images/calendar.gif" title="Select date" />'
});
</pre>

    Create a button with different images for enabled and disabled state.
<pre id='disabledimgbtn'>
$('.selector').MonthPicker({
    Button: function(opts) {
	    var src = 'images/calendar_' + (opts.Disabled ? 'disabled' : 'enabled') + '.gif';
	    return '&lt;img src="' + src + '" title="Select date" />';
    }
});
</pre>

    Create a button using a <a href='http://handlebarsjs.com/'>Handlebars.js</a> template. The same can be done with other popular template engines.
<pre>
&lt;script id='template' type='text/template'>
&lt;img src="images/{{ButtonIcon}}{{#if Disabled}}-disabled{{/if}}.gif" title="{{i18n.buttonText}}" />
&lt;/script>
&lt;script>
$('.selector').MonthPicker({
    Button: Handlebars.compile( $('#template').html() )
});
&lt;/script>
</pre>

    Assign an existing element with a class of button that immediately follows
    the associated input field as a button.
<pre id='existingelbtn'>
$('.selector').MonthPicker({
    Button: function() {
        return $(this).next('.button');
    }
});
</pre>

    Assign a specific element with the class button.
<pre>
$('.selector').MonthPicker({
    Button: '.button'
});
</pre>

    Get or set the option, after init.
<pre>
//getter
var button = $('.selector').MonthPicker('option', 'Button');

//setter (hide the button and show the menu upon focus of the text box).
$('.selector').MonthPicker('option', 'Button', false );
</pre>
</p>

<p>
You can create a button out of a <a href='#'>new element</a> that will be inserted after the associated input field or pass in an <a href='#'>existing element</a> that is already placed somewhere else in the DOM.
</p>

<p>
When you change the <a href='#'>Disabled</a> option the button will be visually disabled if it's a <a href='https://jqueryui.com/button/'>jQuery UI button</a> or if it's a <a href='https://developer.mozilla.org/en/docs/Web/HTML/Element/button'>button tag</a> or an <a href='https://developer.mozilla.org/en/docs/Web/HTML/Element/Input'>input</a> etc...).  <br />
</p>

<p>
If the button is not one of the elements above then you have to disable the element yourself as shown in the <a href='#'>example</a> above.
</p>
