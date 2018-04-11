Using the Retina matrix functions requires loading of the numeric.min.js module in the Retina/js directory via ``Retina.require('numeric.min.js')``.

### pca

_Retina.pca(matrix)_

Given a distance matrix ``matrix`` as is returned from ``Retina.distanceMatrix`` returns an object with the properties ``coordinates`` containing the pca matrix and ``weights`` containing a list of dimension weights.
***
### transpose

_Retina.transpose(matrix)_

Returns the ``matrix`` transposed along the x-y-diagonal.
***
### logMatrix

_Retina.logMatrix(matrix)_

Returns the ``matrix`` with log10 called on every element.
***
### standardizeMatrix

_Retina.standardizeMatrix(matrix)_

Returns a standardized version of ``matrix``, see [standardization](https://en.wikipedia.org/wiki/Standard_score).
***
### normalizeMatrix

_Retina.normalizeMatrix(matrix)_

Returns a normalized version of ``matrix`` where each cell is divided by the sum of its column.
***
### scaleMatrix

_Retina.scaleMatrix(matrix)_

Returns a scaled version of ``matrix`` where each cell is divided by the maximum of its column.
***
### heatMatrix

_Retina.heatMatrix(matrix)_

Returns a heatmap matrix of ``matrix``.
***
### average

_Retina.average(vector)_

Returns the average value of the elements in ``vector``.
***
### distanceMatrix

_Retina.distanceMatrix(matrix, measure)_

Returns the distance matrix of ``matrix``. The ``measure`` defaults to euclidean distance and can be one of
* euclidean
* maximum
* manhattan
* minkowski
* braycurtis
***
### copyMatrix

_Retina.copyMatrix(matrix)_

Returns a copy of ``matrix`` which does not maintain a reference to the original.
***
### roundMatrix

_Retina.roundMatrix(matrix, precision)_

Returns ``matrix`` with every entry rounded to ``precision``.