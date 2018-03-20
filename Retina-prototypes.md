## Number
### round

_Number.round(decimals)_

Rounds a number to ``decimals`` decimals.
***
### baseSize

_Number.baseSize()_

Returns a formatted string of the number with , as a delimiter and a magnitude ending, e.g. ``10,000 kbp``.
***
### byteSize

_Number.byteSize()_

Returns a formatted string of the number with , as a delimiter and a magnitude ending, e.g. ``10,000 KB``. The number is divided by 1024 for every magnitude.
***
### timestring

_Number.timestring(precision, long)_

Converts a number of milliseconds into a string describing the time, e.g. ``10 days 13 hours 12 minutes``. If ``long`` is true, the magnitude descriptors will be words, i.e. ``minutes``, if it is false it will be abbreviated, i.e. ``m``. The precision is an integer where each number skips one magnitude. If precision is 1, the milliseconds will be skipped, 2 means seconds will be skipped and so forth.
***
### formatString

_Number.formatString(decimals, decimalSeparator, magnitudeSeparator)_

Converts a number into a formatted string. The number will be rounded to ``decimals`` decimals. The ``decimalSeparator`` and ``magnitudeSeparator`` default to ``.`` and ``,`` respectively but can be changed to match the country formatting.
***
### padLeft

_Number.padLeft(base, character)_

Converts the number into a string padded with ``character`` to the left until the resulting string has the same length as the string ``base``. Default for ``base`` is 10 and the default ``character`` is 0.
***
## Array
### min

_Array.max()_

Returns the largest numerical value of the array.
***
### min

_Array.min()_

Returns the smallest numerical value of the array.
***
## String
### hexDecode

_String.hexDecode()_

Returns the string representation of a hex encoded string.
***
### hexEncode

_String.hexEncode()_

Returns the hex representation of a string.
***
### capitalize

_String.capitalize()_

Returns the string with the first letter capitalized.