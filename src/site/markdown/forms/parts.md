# Form Input Parts

Within a [Form Definition](index.html) you can define different type of input parts within a `imixs-form-section`:

```xml
<imixs-form-section label="Controlling">
    <item name="name" type="text" label="Name" />
    <item name="description" type="textarea" label="Short Description" />
</imixs-form-section>
```

Each section can has a label and can be displayed in edit mode (default) or in readonly mode (readonly="true"). If the readonly mode is `true` all input parts defined in this section will be displayed in readonly mode expect the input part overwrites the edit mode.

You can place various input parts within a form-section:

## Text Input

A simple text input field.

```xml
    <item name="description" type="text" label="Topic" />
```

<img class="screenshot" src="item-text.png" />

## Textlist

A textlist is displayed as a input textarea. The entries of separate lines are stored as multiple values in an Item List. This input type can be useful e.g. for lists of E-Mail addresses or a list of order-numbers.

```xml
    <item name="references" type="textlist" label="Order References" />
```

<img class="screenshot" src="item-textlist.png" />

## Textarea Input

A text area for longer text with multiple lines.

```xml
    <item name="description" type="textarea" options="height: 15em;" label="Description" />
```

<img class="screenshot" src="item-textarea.png" />

The parameter 'options' is optional and can be used for css styles only.

## HTML/RichText Input

A HTHML WYSIWYG Editor

```xml
    <item name="description" type="html" label="Description" />
```

## Date Input

Date input part. The date format is aligned to the users locale.

```xml
    <item name="invoice.date" type="date" label="Date" />
```

<img class="screenshot" src="item-date.png" />

## HTML5 Date Input

The default HTML 5 Date input provided by the web browser

```xml
    <item name="invoice.date" type="html5date" label="Date" />
```

<img class="screenshot" src="item-html5date.png" />

## HTML5 Date Time Input

The default HTML 5 Date/Time input provided by the web browser

```xml
    <item name="invoice.date" type="html5datetime" label="Date/Time" />
```

<img class="screenshot" src="item-html5datetime.png" />

## HTML5 Month Input

Input Month/Year - based on the HTML 5 Date/Time input provided by the web browser

```xml
    <item name="invoice.period" type="html5month" label="Booking Period" />
```

<img class="screenshot" src="item-html5month.png" />

## Currency Input

A currency input to enter monetary values.

```xml
    <item name="invoice.amount" type="currency" label="Amount" />
```

<img class="screenshot" src="item-currency.png" />

By default, a currency value is displayed with exactly 2 fraction digits (e.g. `1.234,50`).

### Locale

The input/output format (decimal and grouping separators) is resolved from the user's language settings. You can overwrite this setting with the option `locale`:

```xml
   <item name="invoice.total" type="currency" label="Amount CHF:"
         required="true" options="locale=de_CH" />
```

### Fraction Digits

Some values, such as unit prices, need more than 2 fraction digits (e.g. `1,2751`). You can set the maximum number of fraction digits with the option `maxFractionDigits`. The minimum always stays at 2.

```xml
   <item name="invoice.unitprice" type="currency" label="Unit Price:"
         options="maxFractionDigits=4" />
```

With this setting, `1,2751` is displayed and stored with all 4 digits, while `1,5` is still displayed as `1,50`.

**Note:** Without this option, all digits after the second fraction digit are rounded when the value is displayed. If the form is saved again, the rounded value is stored and the extra digits are lost. Always set `maxFractionDigits` for fields that need more than 2 fraction digits.

You can combine both options:

```xml
   <item name="invoice.unitprice" type="currency" label="Unit Price CHF:"
         options="locale=de_CH;maxFractionDigits=4" />
```

## Number Input

A number input to enter numeric values.

```xml
    <item name="invoice.count" type="number" label="count" />
```

## IBAN / BIC Input

IBAN / BIC input with automatic validation.

```xml
    <item name="dbtr.iban" type="iban" label="IBAN" />
    <item name="dbtr.bic" type="bic"  label="BIC" />
```

<img class="screenshot" src="item-ibanbic.png" />

Supports a IBAN/BIC Input validation.

## Select Boxes

You can also create different type of select boxes with predefined values:

```xml
     <item name="invoice.currency" type="selectOneMenu"
    	label="Currency:"
    	options="EUR;CHF;SEK;NOK;GBP;USD" />
```

<img class="screenshot" src="item-select.png" />

You can choose one of the following types for select boxes:

- _selectOneMenu_ - a dropdown menu
- _selectBooleanCheckbox_ - a single checkbox
- _selectManyCheckbox_ - a list of checkboxes (layout=line direction)
- _selectOneRadio_ - radio buttons (layout=line direction)

_selectManyCheckbox_ and _selectOneRadio_ are displayed in line direction per default. If you want to display them in page direction use:

- _selectManyCheckboxPageDirection_ - a list of checkboxes (layout=page direction)
- _selectOneRadioPageDirection_ - radio buttons (layout=page direction)

You can also add a mapping of the name displayed in the select box and an optional value by using the '|' char:

```xml
    <item name"myfield" type="selectOneMenu" required="true" label="Your Choice"
      options="management.it|Option A;management.backoffice|Option B" />
```

## Markup

With the Markup Editor you can provide a WYSIWYG Editor for Markup Text

```xml
  <item name="request.response.text" type="custom" path="markdowneditor" />
```

<img class="screenshot" src="item-markdown.png" />

## Information

Use the type `info` to output information text only.

<img class="screenshot" src="item-info.png" />

The text is part of the item content.

```xml
  <item  type="info">Some important notes!"</item>
```

You can also output XHTML code as the information text:

```xml
  <item  type="info">Find more information on <a href='https://www.imixs.org'>imixs.org</a>!</item>
```

**Note:** Information text is not stored in the workitem.
