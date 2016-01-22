<p>
    <h3>MinMonth</h3>
    Type: Date or Number or String<br />
    Default: null<br />
    Since: 2.6<br />
    The minimum selectable month. When set to null, there is no minimum.
</p>

<p>
<b>Multiple types supported:</b>
<ul>
	<li><b>Date:</b> A <a href='https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Date'>Date</a> object containing the minimum month.</li>
	<li><b>Number:</b> A number of months from today. For example 2 represents two months from today and -1 represents the last month.</li>
	<li><b>String:</b> A string in the format defined by the <a href='#monthformat'>MonthFormat option</a>, or a relative month.<p> Relative months must contain value and period pairs; valid periods are "m" for months, and "y" for years. For example, "+1y +3m" represents one year and three months from today.</p></li>
</ul>
</p>