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
### propSort

_Retina.propSort(property, direction)_

This can be used as a sorting function in ``array.sort()``. The array must contain objects which will be sorted by the property ``property``. Default sort order is alphabetically ascending. Setting ``direction`` to true will sort descending.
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
***
### numSort
***
### sortDesc
***
### stripHTML
***
### svg2png
***
### Base64
***
### cgiParam
***
### reverseComplement
***
### log10
***
### niceNum
***
### niceScale
***
### d2h
***
### h2d
***
### md5