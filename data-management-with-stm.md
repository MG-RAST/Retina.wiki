The short term memory (stm) module supports the management of data in client memory as well as import and export to files and communication with RESTful APIs.

Before we engage in API communication, lets take a look at the basic structure and simple functions of stm. The module stores all data in the property ``stm.DataStore``. The keys of this object are the data type names, the values are a hash where the key is a unique identifier of a data instance and the value the data itself. Lets assume we want to store user data.

```
stm.DataStore.users = {
  'juser': { 'firstname': 'joe',
              'lastname': 'user',
              'age': 29 },
  'jblack': { 'firstname': 'jack',
              'lastname': 'black',
              'age': 45 }
}
```

Now all javascript functions on the page can access this data. There is a function to dump this data to a file, ``stm.dump()``. It will open a download dialog that stores a textual dump of the data in the stm.DataStore. This dump can be loaded back into memory using the ``stm.file_upload`` function. It is used via an input type file element.

```
<input type='file' onchange='stm.file_upload'>
```

