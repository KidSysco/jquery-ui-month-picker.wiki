<p>
    Type: Object<br />
	Since: 2.3<br />
    Default: <pre>{ my: 'left top+1', at: 'left bottom', collision: 'flip', of: $('.selector') }</pre>
</p>
<p>
    If the <a href='http://api.jqueryui.com/position/'>jQuery UI .position() plugin</a> is loaded
    the menu will be moved to an alternative position when it overflows the window in some direction. 
</p>
<p>
   For more information see the <a href='http://api.jqueryui.com/position/#position-options'>collision option</a>.
</p>    
<p>
    In addition you can specify where you would like the menu to positiond using the <a href='http://api.jqueryui.com/position/#position-options'>jQuery IU .position() plugin options</a>.
</p>
<p>
 The properties you specify in the position hash will be merged with the default properties (shown above). <br />
 See example below:
</p>
<p>
    Set the option upon init.
    <pre>
// The collision property will be morged with the defualt properties so the position plugin will receive:
// { my: 'left top+1', at: 'left bottom', collision: 'fit flip', of: $('.selector') }
$('.selector').MonthPicker({
 Position: {
    collision: 'fit flip'
 }
});
</pre>

    Get or set the option, after init.
<pre>
//getter
var position = $('.selector').MonthPicker('option', 'Position');

//setter
$('.selector').MonthPicker('option', 'Position', {collision: 'fit', at: 'left bottom'});
</pre>
</p>