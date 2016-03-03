
<p>
    <h3>OnBeforeMenuOpen</h3>
    Type: function<br />
    Default: null<br />
    Since: 2.5<br />
    This event is triggered before the Month Picker menu will open and it allows you to prevent the menu from opening. this refers to the associated input field.</p>
<p>
    Supply a callback function to handle the event as an init option.
    <pre>
$('.selector').MonthPicker({
	OnBeforeMenuOpen: function(event){
		// Make sure the user is aware of the consequences, and prevent opening if they say no.
		if ( !confirm('The field "' + this.id + '" is destructive. Are you sure you want to proceed?') ) {
			event.preventDefault();
		}
	}
});
</pre>

    Get or set the callback function, after init.
<pre>
//getter
var callback = $('.selector').MonthPicker('option', 'OnBeforeMenuOpen');

//setter
$('.selector').MonthPicker('option', 'OnBeforeMenuOpen', function(){ ... } );
</pre>
</p>

<p>
    <h3>OnAfterMenuOpen</h3>
    Type: function<br />
    Default: null<br />
    This event is triggered after the Month Picker menu opens. As of version 2.4 this refers to the associated input field.
</p>
<p>
    Supply a callback function to handle the event as an init option.
    <pre>$('.selector').MonthPicker({ OnAfterMenuOpen: function(){ ... } });</pre>

    Get or set the callback function, after init.
<pre>
//getter
var disabled = $('.selector').MonthPicker('option', 'OnAfterMenuOpen');

//setter
$('.selector').MonthPicker('option', 'OnAfterMenuOpen', function(){ ... } );
</pre>
</p>

<p>
    <h3>OnBeforeMenuClose</h3>
    Type: function<br />
    Default: null<br />
    Since: 2.5<br />
    This event is triggered before the Month Picker menu will close, and it allows you to prevent the menu from closing. this refers to the associated input field.</p>
<p>
    Supply a callback function to handle the event as an init option.
    <pre>
$('.selector').MonthPicker({
	OnBeforeMenuClose: function(event){
		// Prevent the menu from closing when clicking on
		// the external button or one of it's child nodes.
		//
		// Note: The first argument of $.contains() must be a DOM element,
		// not a jQuery object or plain JavaScript object.
		if ( $.contains($('#extarnal_button')[0], event.target) ) {
			event.preventDefault();
		}
	}
});
</pre>

    Get or set the callback function, after init.
<pre>
//getter
var callback = $('.selector').MonthPicker('option', 'OnBeforeMenuClose');

//setter
$('.selector').MonthPicker('option', 'OnBeforeMenuClose', function(){ ... } );
</pre>
</p>

<p>
    <h3>OnAfterMenuClose</h3>
    Type: function<br />
    Default: null<br />
    This event is triggered after the Month Picker menu closes. As of version 2.4 this refers to the associated input field.
</p>
<p>
    Supply a callback function to handle the event as an init option.
    <pre>$('.selector').MonthPicker({ OnAfterMenuClose: function(){ ... } });</pre>

    Get or set the callback function, after init.
<pre>
//getter
var disabled = $('.selector').MonthPicker('option', 'OnAfterMenuClose');

//setter
$('.selector').MonthPicker('option', 'OnAfterNextYear', function(){ ... } );
</pre>
</p>

<p>
    <h3>OnAfterSetDisabled</h3>
    Type: function<br />
    Default: null<br />
    Since: 2.5<br />
    This event is triggered after the [[Disabled|Disabled-Option]] options was changed.
<p>
    Supply a callback function to handle the event as an init option.
    <pre>
$('.selector').MonthPicker({
	OnAfterSetDisabled: function(isDisabled){

	}
});
</pre>

    Get or set the callback function, after init.
<pre>
//getter
var callback = $('.selector').MonthPicker('option', 'OnAfterSetDisabled');

//setter
$('.selector').MonthPicker('option', 'OnAfterSetDisabled', function(){ ... } );
</pre>
</p>

<p>
    <h3>OnAfterNextYear</h3>
    Type: function<br />
    Default: null<br />
    This event is triggered after the Month Picker next year button has been clicked. As of version 2.4 this refers to the associated input field.
</p>
<p>
    Supply a callback function to handle the event as an init option.
    <pre>$('.selector').MonthPicker({ OnAfterNextYear: function(){ ... } });</pre>

    Get or set the callback function, after init.
<pre>
//getter
var disabled = $('.selector').MonthPicker('option', 'OnAfterNextYear');

//setter
$('.selector').MonthPicker('option', 'OnAfterNextYear', function(){ ... } );
</pre>
</p>

<p>
    <h3>OnAfterNextYears</h3>
    Type: function<br />
    Default: null<br />
    This event is triggered after the Month Picker next 5 years button has been clicked. As of version 2.4 this refers to the associated input field.
</p>
<p>
    Supply a callback function to handle the event as an init option.
    <pre>$('.selector').MonthPicker({ OnAfterNextYears: function(){ ... } });</pre>

    Get or set the callback function, after init.
<pre>
//getter
var disabled = $('.selector').MonthPicker('option', 'OnAfterNextYears');

//setter
$('.selector').MonthPicker('option', 'OnAfterNextYears', function(){ ... } );
</pre>
</p>

<p>
    <h3>OnAfterPreviousYear</h3>
    Type: function<br />
    Default: null<br />
    This event is triggered after the Month Picker previous year button has been clicked. As of version 2.4 this refers to the associated input field.
</p>
<p>
    Supply a callback function to handle the event as an init option.
    <pre>$('.selector').MonthPicker({ OnAfterPreviousYear: function(){ ... } });</pre>

    Get or set the callback function, after init.
<pre>
//getter
var disabled = $('.selector').MonthPicker('option', 'OnAfterPreviousYear');

//setter
$('.selector').MonthPicker('option', 'OnAfterPreviousYear', function(){ ... } );
</pre>
</p>

<p>
    <h3>OnAfterPreviousYears</h3>
    Type: function<br />
    Default: null<br />
    This event is triggered after the Month Picker previous 5 years button has been clicked. As of version 2.4 this refers to the associated input field.
</p>
<p>
    Supply a callback function to handle the event as an init option.
    <pre>$('.selector').MonthPicker({ OnAfterPreviousYears: function(){ ... } });</pre>

    Get or set the callback function, after init.
<pre>
//getter
var disabled = $('.selector').MonthPicker('option', 'OnAfterPreviousYears');

//setter
$('.selector').MonthPicker('option', 'OnAfterPreviousYears', function(){ ... } );
</pre>
</p>

<p>
    <h3>OnAfterChooseMonth</h3>
    Type: function<br />
    Default: null<br />
    This event is triggered after the Month Picker month button has been clicked. As of version 2.4 this refers to the associated input field.
</p>
<p>
    Supply a callback function to handle the event as an init option.
    <pre>$('.selector').MonthPicker({ OnAfterChooseMonth: function( selectedDate ){ ... } });</pre>

    Get or set the callback function, after init.
<pre>
//getter
var disabled = $('.selector').MonthPicker('option', 'OnAfterChooseMonth');

//setter
$('.selector').MonthPicker('option', 'OnAfterChooseMonth', function(){ ... } );
</pre>
</p>

<p>
    <h3>OnAfterChooseMonths</h3>
    Type: function<br />
    Default: null<br />
    This event is triggered after the Month Picker choose months button has been clicked. As of version 2.4 this refers to the associated input field.
</p>
<p>
    Supply a callback function to handle the event as an init option.
    <pre>$('.selector').MonthPicker({ OnAfterChooseMonths: function(){ ... } });</pre>

    Get or set the callback function, after init.
<pre>
//getter
var disabled = $('.selector').MonthPicker('option', 'OnAfterChooseMonths');

//setter
$('.selector').MonthPicker('option', 'OnAfterChooseMonths', function(){ ... } );
</pre>
</p>

<p>
    <h3>OnAfterChooseYear</h3>
    Type: function<br />
    Default: null<br />
    This event is triggered after the Month Picker choose year button has been clicked. As of version 2.4 this refers to the associated input field.
</p>
<p>
    Supply a callback function to handle the event as an init option.
    <pre>$('.selector').MonthPicker({ OnAfterChooseYear: function(){ ... } });</pre>

    Get or set the callback function, after init.
<pre>
//getter
var disabled = $('.selector').MonthPicker('option', 'OnAfterChooseYear');

//setter
$('.selector').MonthPicker('option', 'OnAfterChooseYear', function(){ ... } );
</pre>
</p>

<p>
    <h3>OnAfterChooseYears</h3>
    Type: function<br />
    Default: null<br />
    This event is triggered after the Month Picker choose years button has been clicked. As of version 2.4 this refers to the associated input field.
</p>
<p>
    Supply a callback function to handle the event as an init option.
    <pre>$('.selector').MonthPicker({ OnAfterChooseYears: function(){ ... } });</pre>

    Get or set the callback function, after init.
    <pre>
//getter
var disabled = $('.selector').MonthPicker('option', 'OnAfterChooseYears');

//setter
$('.selector').MonthPicker('option', 'OnAfterChooseYears', function(){ ... } );
    </pre>
</p>