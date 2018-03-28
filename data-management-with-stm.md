The short term memory (stm) module supports the management of data in client memory as well as import and export to files and communication with RESTful APIs.

Before we engage in API communication, lets take a look at the basic structure and simple functions of stm. The module stores all data in the property ``stm.DataStore``. The keys of this object are the data type names, the values are a hash where the key is a unique identifier of a data instance and the value the data itself. Lets assume we want to store user data.

```javascript
stm.DataStore.users = {
  'juser': { 'firstname': 'joe',
              'lastname': 'user',
              'age': 29 },
  'jblack': { 'firstname': 'jack',
              'lastname': 'black',
              'age': 45 }
}
```

Now all javascript functions on the page can access this data.

## data persistence
Depending on how and how much data was put into the stm.DataStore, significant time and bandwidth may have been used to get it there. Since the data is just in client memory, it will vanish as soon as the user leaves the current page or closes the browser. There are two ways offered by stm to make this data persistent, dumping to a file and IndexedDB.

### file dump
There is a function to dump this data to a file, ``stm.dump()``. It will open a download dialog that stores a textual dump of the data in the stm.DataStore. You can pass one or more object types you want to export. For details look at the stm.dump function description on the [stm functions page](stm-functions). This dump can be loaded back into memory using the ``stm.file_upload`` function. It is used via an input type file element.

```html
<input type='file' onchange='stm.file_upload'>
```

If a dump file is selected via this file dialog, it will be parsed and the contents loaded into the stm.DataStore. You can also load data into stm through the init function via the ``data`` parameter.

### IndexedDB
To use IndexedDB you need to configure stm to do so. In the init function, set the property ``useDB`` to true. You can specify name for the IndexedDB via the property ``dbName`` or let it default to stm. If the current webpage has an IndexedDB of that name, the data in it will be loaded into the stm.DataStore.

To save the current status of the stm.DataStore into the IndexedDB, use the ``stm.dump`` method. Passing true as the first parameter enables the dump to IndexedDB. The second parameter is the optional database name, again defaulting to stm.

For more details on how to use the IndexedDB with stm, check out the according function descriptions on the [stm functions page](stm-functions).

## REST API connection
The stm module can connect to and query REST API resources that offer data. In the ``stm.init`` function you can add a repository. You can also do it at a later time using the ``stm.add_repository`` function.

```javascript
stm.init( { 'DataRepositories': [
    { url: 'http://some.api.org/',
      name: 'mydata',
      description: 'the database that holds my data',
      auth: false,
      isDefault: true
  ] } );
```

Then you can use the ``stm.get_objects`` function to retrieve data. Simply pass an object type and an id for a single data instance or options for a query. The function returns a promise that fulfills when all data has been received and is available in ``stm.DataStore``. You can even add a DOM element with the id ``progressIndicator`` to get a progress bar.

```javascript
stm.get_objects( { 'type': 'user', 'options': { 'offset': 0, 'limit': 10 } } ).then( 
  function () {
    alert(JSON.stringify(stm.DataStore.user, true, 1));
  }
);
```

If the data resource requires authentication, you can set ``stm.authHeader`` during run time to hold the authentication header and set the ``auth`` property of the data repository to ``true``. It will then be sent along with any ``stm.get_objects`` request.

The ``stm.get_objects`` method expects the return data from the API to be in a certain format. It needs to return a JSON object with some keys that represent status information and an array of data items that match the query. The default names are ``total_count`` for the total number of items that the query returns, ``id`` for the attribute in the data items that is the unique key and ``data`` for the array that holds the data items. You can add these keys to the attributes of the data repository and map them to different keys.

For a list of all stm functions refer to the [stm functions page](stm-functions).

In the next section we explore

 [>> an extended example](extended-example)