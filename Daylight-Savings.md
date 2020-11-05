DST introduces challenges to timekeeping, because the alignment between `epoch` time, and *calendar* time slips twice each year.
This can make even simple date operations error-prone, if each operation is not quality-checked carefully.

Given that spacetime depends on a javascipt Date object running in a different timezone, it is subject to these problems even more often.

This document assumes a northern-hemisphere timezone, for simplicity sake. Spacetime supports timezones in both hemispheres.

### Fall - DST



### Spring - DST