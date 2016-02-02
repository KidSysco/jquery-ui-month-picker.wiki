<p>The MonthPicker plugin uses the jQuery UI CSS Framework to style its look and feel, including the colors of buttons and background textures. We recommend using the <a href='http://jqueryui.com/themeroller/' target='_blank'>ThemeRoller</a> tool to create and download custom themes that are easy to build and maintain.</p>

<h3>Widget Specific Classes</h3>
<p>If a deeper level of customization is needed, there are widget-specific classes referenced within the MonthPicker.css stylesheet that can be modified. These classes are highlighted below.</p>
<p> <b>.month-picker-disabled</b>

<br />Customize the disabled look of the MonthPicker text box.</p>
<p> <b>.month-picker-invalid-message</b>

<br />Customize the look of validation message.</p>

<h3>Additional Decoration Classes</h3>
<p>Here are some additional classes that you can experiment with which are also in use on the <a href="https://kidsysco.github.io/jquery-ui-month-picker/" target="blank">Demo Site</a>. Tese classes are not widget specific and are not included by default. However, these classes still show how standard CSS can be used to help the Month Picker fit into your design.
<pre>
.icon {
    vertical-align: bottom;
    margin-top: 2px;
    margin-bottom: 3px;
    cursor: pointer;
}

.icon:active {
    opacity: .5;
}

.ui-button-text {
    padding: .4em .6em;
    line-height: 0.8;
}

input[type='text'] {
  width: 60px;
  margin-right: 2px;
}
</pre>
</p>
