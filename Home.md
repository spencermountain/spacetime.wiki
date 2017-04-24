Spacetime is a small-and-punchy dateTime library, which hopes to make it easier to work with remote timezones in javascript on both client-and-serverside.

It is based, with love, on [moment-timezone](http://momentjs.com/timezone/).

Something this tricky is going to have bugs :bug:. If you are scheduling heart-surguries, or landing spacecraft, please use a library with more institutional hardening.

# Considerations:

### Historical timezone changes
Spacetime ignores the fact that timezones change.

Timezone details are political, historically-complex, and certain to change. Spacetime ignores that America/Dawsons_Creek may have had a different timekeeping system in the 1600's, and that it may change timekeeping rules in future centuries or decades. If you need support for historical timezones, we recommend [moment-timezone](http://momentjs.com/timezone/).

### International date line
If you're in London, and you set the timezone to be in Paris, it is intuitive that you travel 1 hour 'to the right'. 

But if you're in `Pacific/Fiji` (right side of the map), and you goto `Pacific/Midway` (left side of the map), `.goto()` will subtract a tonne of hours, instead of just adding one. The `.goto()` method will never pass the [international date line](https://en.wikipedia.org/wiki/International_Date_Line), because the method will always respect the idea of 'now over-there', instead of some kind of geographical-movement.

### Destructive-changes
when making changes, some commands are 'greedy' to smaller values, and others are not. For example:
```js
s= spacetime().seconds(5)
s.year(2025)
s.seconds()//still 5

//but this method 0's it out:
s.quarter('q2')
s.seconds()//now 0
```
The destructive methods include `week()`, `quarter()`, `season()`, `time()`.

`month()` and `year()` methods are *sometimes destructive* - 
```js
s = spacetime('March 30 2016')
s.month('february')
// 'February 28th` - there is no Feb 30th
```
Likewise, if it's february 29th, and you move to a non-leap year, it becomes feb 28th.

### Browser-sensitivity
spacetime doesn't depend on, but works better with the [Internationalization API](http://caniuse.com/#feat=internationalization), which has high-support now among browsers.
