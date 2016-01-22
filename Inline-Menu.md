<h2>Inline Month Picker Menu</h2>
<p>
You can create an inline month picker menu by calling the month picker function on a &lt;div> or &lt;span> tag, example:
<pre>
$('div').MonthPicker({
	SelectedMonth: '+1y -3M', // Set the selected month.
	AltField: '#hiddenInput' // Populate a hidden field and send to send the selected value to the server.

	OnAfterChooseMonth: function(selectedDate) {
		// Do something with selected JavaScript date.
        // console.log(selectedDate);
	}
});
</pre>
</p>