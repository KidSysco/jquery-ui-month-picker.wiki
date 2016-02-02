<p>
This is an article on how to use the Internationalization, Localization with i18n and RTL support. All buttons, labels and other text can be changed out using different combinations of these features.<br/>
<pre>
$('.selector').MonthPicker({
      i18n: {
         year: "année",
         prevYear: "l'année dernière",
         nextYear: "l'année prochaine"
      }
});
</pre>
You can set the menu's run direction as right to left by using the <a href='#isrtl'>IsRTL option.</a><br/>
<pre>
$('.selector').MonthPicker({
      IsRTL: true
});
</pre>
Here is an example that translates the menu to hebrew:
<pre>
$(".selector").MonthPicker({
    // Use the IsRTL option if you are translating the menu to a 
    // language that is written from right to left like Hebrew or Arabic.
    IsRTL: true,
    i18n: {
       year: 'שנת',
       buttonText: 'פתח תפריט',
       prevYear: "שנה קודמת",
       nextYear: "שנה הבאה",
       next12Years: 'עבור 12 שנים קדימה',
       prev12Years: 'עבור 12 שנים אחורה',
       nextLabel: "הבא",  
       prevLabel: "הקודם",
       jumpYears: "בכר שנה",
       backTo: "חזור ל",
       months: ["ינו'", "פבר'", "מרץ", "אפר'", "מאי", "יוני", "יולי", "אוג'", "ספט'", "אוק'", "נוב'", "דצמ'"]\
    }
});
</pre>
</p>