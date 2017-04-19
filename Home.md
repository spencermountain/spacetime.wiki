Spacetime is a small-and-punchy dateTime library, which hopes to make it easier to work with remote timezones in javascript on both client-and-serverside.

It is based, with love, on [moment-timezone](http://momentjs.com/timezone/).

# Limitations
* all timezone details are political, subject to change, and historically-sensitive. Spacetime ignores that America/Dawsons_Creek may have had different timekeeping in the 1600's, and may change rules in future decades.
* spacetime doesn't depend on, but works better with the [Internationalization API](http://caniuse.com/#feat=internationalization), which has high-support.

Something this tricky is going to have bugs :bug:. If you are scheduling heart-surguries, or landing spacecraft, please use a library with more institutional hardening.