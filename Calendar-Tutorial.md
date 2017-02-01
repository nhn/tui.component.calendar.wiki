### Load required files

```html
....
<script type="text/javascript" src="jquery1.8.3.js"></script>
<script type="text/javascript" src="code-snippet.js"></script>
<script type="text/javascript" src="component-calendar.js"></script>
....
```

### Create calendar

* You can create calendar with next options

| Name | Feature |
|-------|-------|
| element | A root element |
| classPrefix | A prefix for calendar structure |
| year | A init year for calendar(default value is this year) |
| month | A init month for calendar(default value is this month) |
| titleFormat | A title format(yyyy-mm-dd) |
| todayFormat | A today format(yyyy-mm-dd) |
| yearTitleFormat | A year date format(yyyy or yy) |
| monthTitleFormat | A month date format(mm or m) |
| monthTitles | A month titles ['Jan', 'Fab', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'] |
| dayTitles | A day title ['Sun', 'Mon', 'Tus', 'Wed', 'Thu', 'Fri', 'Sat']|

* Template for calendar

  * The next markup is default markup of calendar component.
  * You can change markup with several rule.

````html
....
<div id="layer" class="layer"> <!-- container -->
    <div class="calendar-header">
        <a href="#" class="rollover calendar-btn-prev-year">Last year</a> <!-- Last year (optional markup) -->
        <a href="#" class="rollover calendar-btn-prev-month">Last month</a> <!-- Last month (optional markup) -->
        <strong class="calendar-title"></strong> <!-- Title (optional markup) -->
        <!--<strong class="calendar-title-year"></strong> &lt;!&ndash; A year title (optional markup) &ndash;&gt;-->
        <!--<strong class="calendar-title-month"></strong> &lt;!&ndash; A month title (optional markup) &ndash;&gt;-->
        <a href="#" class="rollover calendar-btn-next-month">Next month</a> <!-- Next month (optional markup) -->
        <a href="#" class="rollover calendar-btn-next-year">Next year</a> <!-- Next year (optional markup) -->
    </div>
    <table cellspacing="0" cellpadding="0">
        <thead>
        <tr>
            <th class="sun">Su</th><th>Mo</th><th>Tu</th><th>We</th><th>Th</th><th>Fa</th><th class="sat">Sa</th>
        </tr>
        </thead>
        <tbody>
        <tr class="calendar-week"> <!-- A week template -->
            <td class="calendar-date"></td> <!-- A day template -->
            <td class="calendar-date"></td>
            <td class="calendar-date"></td>
            <td class="calendar-date"></td>
            <td class="calendar-date"></td>
            <td class="calendar-date"></td>
            <td class="calendar-date"></td>
        </tr>
        </tbody>
    </table>
    <div class="calendar-bottom">
        <p>Today <em class="calendar-today"></em></p>
    </div>
</div>
....
````


*  You can create calendar with next code.

```javascript
var calendar1 = new tui.component.Calendar({
    element: '#layer1'
});

// Or

var calendar2 = new tui.component.Calendar('#layer1');
```

* You can create calendar without markup template

```html
<!-- ... -->
<div id="layer"></div>

<script>
    var calendar = new tui.component.Calendar('#layer');
</script>
```


* Create calendar with options
```javascript
var calendar2 = new tui.component.Calendar({
            element: '#layer3',
            classPrefix: 'calendar-',
            titleFormat: 'yyyy-mm',
            todayFormat: 'yyyy/mm/dd (D)',
            yearTitleFormat: 'yyyy',
            monthTitleFormat: 'm',
            monthTitles: ['JAN', 'FEB', 'MAR', 'APR', 'MAY', 'JUN', 'JUL', 'AUG', 'SEP', 'OCT', 'NOV', 'DEC'],
            dayTitles: ['Su', 'M', 'Tu', 'W', 'Th', 'F', 'Sa']
});
````

### Add Custom event

* The next example is about calendar with custom event to set effect today.
* The event callback take next values by parameter.
   * type A custom event name
   * isPrevMonth Whether the day belong with previous month.
   * isNextMonth Whether the day belong with next month.
   * $date A date element 
   * $dateContainer A date container element, that is child of who has className '[prefix]week'. It could be same elDate.
   * date A date to draw.
   * month A month to draw.
   * year A year to draw.
   * html A html to draw.

````javascript
calendar.on('draw', function(drawData) {
    var today = new Date(),
    isToday = true;
    if(drawData.year !== today.getFullYear()) {
        isToday = false;
    }
    if(drawData.month !== (today.getMonth() + 1)) {
        isToday = false;
    }
    if(drawData.date !== (today.getDate())) {
        isToday = false;
    }

    if(isToday) {
        drawData.$date.html('<span class="today">' + drawData.html + '</span>');
    }
});
````

* Custom event 'draw', will fire every date to draw.
* You can check today with drawData from callback function, if the draw data matched, you can change html to give effect.

### Date picker
[How to use date picker](https://github.com/nhnent/fe.component-date-picker/wiki)