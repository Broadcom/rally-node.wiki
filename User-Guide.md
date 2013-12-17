The Rally REST API for Node.js provides an intuitive interface for accessing your Rally Data.  
It provides a rich set of capabilities for querying, along with methods for creating, reading, updating, and deleting individual items.

### Setup
The toolkit is distributed as an NPM module: https://npmjs.org/package/rally.  
Simply install it from the command line or add it to the dependencies section of your package.json.

```
npm install rally
```
or  
```
"dependencies": {
    "rally": "0.1.x"
}
```

### Usage

To get started simply require the rally module and instantiate it with your options:

```javascript
var rally = require('rally'),
    restApi = rally({
        user: 'userName', //defaults to process.env.RALLY_USERNAME
        pass: 'password', //defaults to process.env.RALLY_PASSWORD
        apiVersion: 'v2.0', //this is the default and may be omitted
        server: 'https://rally1.rallydev.com',  //this is the default and may be omitted
        requestOptions: {
            headers: {
                'X-RallyIntegrationName': 'My cool node.js program',
                'X-RallyIntegrationVendor': 'My company',
                'X-RallyIntegrationVersion': '1.0'
            },
            //any additional request options (proxy options, etc.)     
        }
    });
```

The excellent [request](https://github.com/mikeal/requesthttps://github.com/mikeal/request) module is used for all underlying i/o.

### Examples

The following code illustrates how to create, read, update, and delete a defect using the toolkit in a promise-based style.  This code is also available in the [examples](https://github.com/krmorse/rally-node/tree/master/examples/) directory, along with its callback-style counterpart.

```javascript
var rally = require('rally'),
    restApi = rally(),
    refUtils = rally.util.ref;

function createDefect() {
    console.log('Creating defect...');
    return restApi.create({
        type: 'defect',
        data: {
            Name: 'My Defect',
            Environment: 'Test'
        }
    });
}

function readDefect(result) {
    console.log('Defect created:', refUtils.getRelative(result.Object));
    console.log('Reading defect...');
    return restApi.get({
        ref: result.Object,
        fetch: ['FormattedID', 'Name']
    });
}

function updateDefect(result) {
    console.log('Defect read:', result.Object.FormattedID, '-', result.Object.Name);
    console.log('Updating defect...');
    return restApi.update({
        ref: result.Object,
        data: {
            Name: 'My Updated Defect'
        },
        fetch: ['Name']
    });
}

function deleteDefect(result) {
    console.log('Defect updated:', result.Object.Name);
    console.log('Deleting defect...');
    return restApi.delete({
        ref: result.Object
    });
}

function onSuccess(result) {
    console.log('Success!', result);
}

function onError(errors) {
    console.log('Failure!', errors);
}

createDefect()
    .then(readDefect)
    .then(updateDefect)
    .then(deleteDefect)
    .then(onSuccess)
    .fail(onError);
```

The following code illustrates how to query for open defects using the toolkit in a callback-based style.  This code is also available in the [examples](https://github.com/krmorse/rally-node/tree/master/examples/) directory, along with its promise-style counterpart.

```javascript
var rally = require('rally'),
    restApi = rally(),
    queryUtils = rally.util.query;

function queryOpenDefects(callback) {
    restApi.query({
        type: 'defect',
        start: 1,
        pageSize: 1,
        limit: 10,
        order: 'FormattedID',
        fetch: ['FormattedID', 'Name', 'Priority', 'Severity'],
        query: queryUtils.where('State', '=', 'Open')
    }, callback);
}

function processResults(error, result) {
    if (error) {
        console.log('Failure!', error);
    } else {
        console.log('Success!', result);
    }
}

queryOpenDefects(processResults);
```
