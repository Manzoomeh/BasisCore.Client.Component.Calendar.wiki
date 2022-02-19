# Basis Calendar

![Image of Yaktocat](wiki/img/wiki-datepicker.jpg)

### Features

- Support Jalali and Gregorian calendar
- Support for various languages (Farsi , English)
- Support define different Style for your calendar
- Support select date range
- Support switch between Jalali and Gregorian
- Show All Months and Years for filter by users

# samples
- [DatePicker Fa](../blob/main/wwwroot/datePicker/datePickerFaCulture.html) 
- [datePickerFa with input](../blob/main/wwwroot/datePicker/datePickerFaCultureWithInput.html) 
- [datePicker fa with second Culture (en)](../blob/main/wwwroot/datePicker/datePickerFaCultureWithEnCulture.html) 
- [datePicker fa with second Culture (en) input](../blob/main/wwwroot/datePicker/datePickerFaCultureWithEnCultureWithInput.html) 
- [datePicker En](../blob/main/wwwroot/datePicker/datePickerEnCulture.html)
- [datePickerFa with input](../blob/main/wwwroot/datePicker/datePickerEnCultureWithInput.html)
- [zero config](../blob/main/wwwroot/datePicker/zeroConfig.html)
- [datePicker With Switch Button.html](../blob/main/wwwroot/datePicker/datepicker/datePickerWithSwitchButton.html.html)

# Getting started

### installation

Add last version of BasisCore client library to your project

```html
<script src="https://cdn.basiscore.net/_js/basiscore-2.4.16.min.js"></script>
```

```javascript
const host = {
  repositories: {
    "bc.datepicker": "/basiscore.datepicker.component.js"
  },
};
```

### Usage

Here's an example of basic usage of Calendar:

```html
<Basis
  core="component.bc.datepicker"
  run="atclient"
  name="db.datepicker"
></Basis>
```

**congratulations**

**Now you have a DatePicker Component**

# additional settings
### You can add additional settings for your DatePicker
### Example of settings
### .

```javascript
<script>
    const mySetting = {
        dateProvider: "basisCalendar",
        culture: "fa",
        lid: 1
    }
</script>
```

# User guide

### Properties

| Name           | Description                      | Default Value                                                           | Values values                                                            |
| -------------- | -------------------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| dateProvider           | Name of date provider              | basisCalendar                                   | basisCalendar / persianCalendar                                                                |
| culture             | Culture of Datepicker                | fa                                    | fa / en                                                                |
| lid           | language of DatePicker         | 1                                                                      | 1  / 2                                   |
| todayButton       | Show Today Button for show  current month        | false                                                                       | false / true                                                                   |
| yearsList | Show all years for user selection  |false | false / true |
monthList | Show all months for user selection | false | false / true |
rangeDates | Allow the user to select a range of dates  | false | false / true | 
switchType  | show swtich button between  Jalali and Gregorian calendar | false | false / true|
secondCulture | show 2 cultures in DatePicker | false  | false / true|
theme | Use diffrent Themes | - | basic / ( add more themes ...  )|
type | Show Datepicker with input or Show DatePicker in page load | load | load / click
