## REST API repository
### add_repository

_stm.add_repository(parameters)_

***
### remove_repository

_stm.remove_repostiory(name)_

Removes the repository ``name`` from the repository list.
***
### default_repository

_stm.default_repository(name)_

Sets the repository ``name`` to be the default.
***
### get_objects

__stm.get_objects(parameters)_

Retrieves data from a REST API.
## IndexedDB
### readHardStorage

_stm.readHardStorage(name)_

Reads the IndexedDB ``name`` into ``stm.DataStore``. If ``name`` is omitted it will default to ``stm``. The function returns a promise that fulfills as soon as the data is available in the ``stm.DataStore``.
***
### existsHardStorage

_stm.existsHardStorage(name)_

Checks if the IndexedDB ``name`` exists. Returns a promise that fulfills if the check is completed and gets a boolean as a parameter that indicates if the database exists or not.
***
### clearHardStorage

_stm.clearHardStorage(name)_

Deletes the IndexedDB ``name``. Returns a promise that fulfills when the transaction has completed.
***
### updateHardStorage
## Import / Export
### import_data

_stm.import_data( {'data': data, 'merge': true, 'structure': 'list', 'id': id })_

Imports data into the ``stm.DataStore`` structure. If ``merge`` is set to false or omitted, each data type in the structure ``data`` that already exists in ``stm.DataStore`` is erased before the data import. Otherwise the data is merged. New ids will be added, existing ids will be overwritten, old ids will remain.

The ``data`` object holds the data to be imported.
***
### file_upload

***
### dump

***
### saveAs

***
## Data Management
### delete_object

***
### delete_objects

***
### delete_object_type