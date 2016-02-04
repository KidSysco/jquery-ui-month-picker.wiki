<p>
    Type: Date or Number or String<br />
    Default: null<br />
    Since: 2.8<br />
    Set the selected month. When set to null nothing is selected.
</p>

<p>
<b>Multiple types supported:</b>
<ul>
	<li><b>Date:</b> A <a href='https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Date'>Date</a> object containing the selected month.</li>
	<li><b>Number:</b> A number of months from today. For example 2 represents two months from today and -1 represents the last month.</li>
	<li><b>String:</b> A string in the format defined by the <a href='https://github.com/KidSysco/jquery-ui-month-picker/wiki/MonthFormat-Option'>MonthFormat option</a> option, or a relative month. <p> Relative months must contain value and period pairs; valid periods are "m" for months, and "y" for years. For example, "+1y +3m" represents one year and three months from today.</p></li>
</ul>
</p>

Set the option upon init.
<p>
    <pre>$('.selector').MonthPicker({ SelectedMonth: 0 });</pre>

    Get or set the option, after init.
<pre>
//getter
var minMonth = $('.selector').MonthPicker('option', 'SelectedMonth');

// setter
$('.selector').MonthPicker('option', 'SelectedMonth', '+1y -3m');
</pre>
</p>