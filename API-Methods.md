<p> <b>$('.selector').MonthPicker('Clear')</b>
<br />Clears the state of all input and validation warnings.</p>

<p> <b>$('.selector').MonthPicker('ClearAllCallbacks')</b>
<br />Disables all previously assigned event callbacks listed in the Events tab.</p>

<p> <b>$('.selector').MonthPicker('Close')</b>
<br />Closes the month picker if it's already open. You can prevent the menu from closing using the <a href='#'>OnBeforeMenuClose event</a> and calling <a href='http://api.jquery.com/event.preventdefault/'>event.preventDefault()</a>. (Added in version 2.5).

<p> <b>$('.selector').Destroy()</b>
<br />Destroys the month picker widget.</p>

<p> <b>$('.selector').MonthPicker('Disable')</b>
<br />Disables the MonthPicker and its associated elements.</p>

<p> <b>$('.selector').MonthPicker('Enable')</b>
<br />Enables the MonthPicker and its associated elements.</p>

<p> <b>$('.selector').MonthPicker('GetSelectedDate')</b>
<br />Returns the selected month as a <a href='https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Date'>Date</a> object. (Added in version 2.4)</p>

<p> <b>$('.selector').MonthPicker('GetSelectedMonthYear')</b>
<br />Validates the selected month/year and returns the selected value as a string (for example '1/2015') if it is a valid date. Returns null if there is no valid date, displays an error message if the message is specified, focuses and selects the violating text.
NOTE: This method is <b>not</b> affected by the <a href='https://github.com/KidSysco/jquery-ui-month-picker/wiki/MonthFormat-Option'>MonthFormat option</a>.</p>

<p> <b>$('.selector').MonthPicker('GetSelectedMonth')</b>
<br />Returns only the month portion of the selected date as an integer. Returns NaN if there is no valid date.</p>

<p> <b>$('.selector').MonthPicker('GetSelectedYear')</b>
<br />Returns only the year portion of the selected date as an integer. Returns NaN if there is no valid date.</p>

<p> <b>$('.selector').MonthPicker('Open')</b>
<br />Opens the month picker menu and keeps it open if it's already open, see the <a href='#'>OnBeforeMenuClose event</a> to prevent the menu from closing on click (or other) events. (Added in version 2.5).
<p><b>IMPORTANT:</b> If you are <b>Opening</b> or <b>Toggling</b> the menu in response to events like click, mousedown, mouseup, focus etc...
The menu will immediately close itself, you can prevent the menu from closing using the
<a href='#'>OnBeforeMenuClose event</a> (example included) and calling <a href='http://api.jquery.com/event.preventdefault/'>event.preventDefault()</a> for the element triggering the event.

<p><b>NOTE:</b> It might be possible to prevent the menu from closing by calling <a href='https://api.jquery.com/event.stoppropagation/'>event.stopPropagation()</a> in the click event that called the Open method.

However this is <b>not supported</b> and might stop working in future releases if we change the way the plugin handles events.  To prevent the menu from hiding use the <a href='#'>OnBeforeMenuClose event</a> (example included) and call <a href='http://api.jquery.com/event.preventdefault/'>event.preventDefault()</a> for the element triggering the event.

<p> <b>$('.selector').MonthPicker('Toggle')</b>
<br />Opens the month picker menu or closes the menu if it's already open, see the <a href='#'>OnBeforeMenuClose event</a> to prevent the menu from closing on click (or other) events. (Added in version 2.5).

<p> <b>$('.selector').val()</b>
<br />Use jQuery .val() to get the input without any date validation.</p>

<p> <b>$('.selector').MonthPicker('Validate')</b>
<br />Validates the selected month/year and returns the selected value as a <a href='https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Date'>Date</a> object if it is a valid date. Returns null if there is no valid date, displays an error message if the message is specified, focuses and selects the violating text. (Added in version 2.4)</p>