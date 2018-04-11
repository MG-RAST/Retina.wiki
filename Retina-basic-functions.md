### keys

_Retina.keys(object, noFunctions)_

Returns an array of keys of ``object``. If ``noFunctions`` is true, functions will be omitted in the array. This function only iterates over the topmost object level.
***
### values

_Retina.values(object)_

Returns an array of values of ``object``. This function only iterates over the topmost object level.
***
### traverse

_Retina.traverse(object, function)_

Calls ``function`` on each scalar value of an object. This will traverse the entire object hierarchy.
***
### mouseCoords

_Retina.mouseCoords(event)_

This can be called with an event to receive an object with the properties ``x`` and ``y`` which are the mouse coordinates relative to the top left corner of the HTML document.
***
### wait

_Retina.wait(milliseconds)_

Synchronous function that will return after ``millliseconds`` milliseconds.
***
### dateString

_Retina.dateString(date)_

Given a date object or a string representing a date this function will return an ISO 8601 date-time.
***
### uuidv4

_Retina.uuidv4(a, b)_

Given two numbers ``a`` and ``b`` returns a RFC4122 compliant UUID v4.
***
### findPos

_Retina.findPos(DOMObject)_

Given a DOMObject returns an array of the x- and y-coordinates on the HTML page of that object.
***
### propSort

_Retina.propSort(property, direction)_

This can be used as a sorting function in ``array.sort()``. The array must contain objects which will be sorted by the property ``property``. Default sort order is alphabetically ascending. Setting ``direction`` to true will sort descending.
***
### numSort

_Retina.numSort(a, b)_

This can be used as a sorting function in ``array.sort()``. It will sort ascending numerically;
***
### sortDesc

_Retina.sortDesc(a, b)_

This can be used as a sorting function in ``array.sort()``. It will sort descending numerically or alphabetically depending on the data type in the array.
***
### stripHTML

_Retina.stripHTML(string)_

Given a string returns the string without any HTML tags.
***
### svg2png

_Retina.svg2png(source, target, width, height)_

This function converts an SVG image to PNG. ``source`` must be a selector string of an SVG element. ``target`` must be a DOMObject to hold the PNG image. ``width`` and ``height`` must be integers specifying the size of the target image.
***
### Base64

_Retina.Base64.encode(string)_
_Retina.Base64.decode(string)_

Base64 encodes and decodes a string.
***
### cgiParam

_Retina.cgiParam(paramName)_

Returns the value of the CGI parameter ``paramName`` from URL.
***
### reverseComplement

_Retina.reverseComplement(sequence)_

Returns the reverse complement of the genome sequence ``sequence``.
***
### log10

_Retina.log10(number)_

Returns the log base 10 of ``number``.
***
### niceScale

_Retina.niceScale({ min, max, ticks })_

Given an object of parameters returns the minimum, maximum and tick-space of a scale in the return object ``{ 'min': niceMin, 'max': niceMax, 'space': tickSpace }``. The numbers of the scale will be "nice" numbers.
***
### d2h

_Retina.d2h(number)_

Returns the hexadecimal value of a decimal number.
***
### h2d

_Retina.h2d(number)_

Returns the decimal value of a hexadecimal number.
***
### md5

_Retina.md5(string)_

Returns the md5 sum of a string.
***
### round

_Retina.round(number, precision)_

Returns ``number`` rounded to ``precision``.