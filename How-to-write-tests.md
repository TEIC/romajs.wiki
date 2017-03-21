## JavaScript libraries

Tests mainly use these JavaScript libraries:

* [expect](https://github.com/mjackson/expect) - to write assertions and test results
* [redux-mock-store](https://github.com/arnaudbenard/redux-mock-store) - to emulate Redux data store
* [xml2js](https://github.com/Leonidas-from-XIV/node-xml2js) - to convert XML to JSON
* [js-traverse](https://github.com/substack/js-traverse) - to effectively parse JSON

## Writing tests for actions

At the moment tests for actions are added to [/test/actions/romajs.spec.js](https://github.com/raffazizzi/romajs/blob/master/test/actions/romajs.spec.js).

Tests for actions are simple: they only check that the action has been triggered. Take for example a test for the action `INCLUDE_MODULES`:

```javascript
it('includeModules should pass a list of modules to include in the customization', () =>{
  expect(actions.includeModules(['analysis'])).toEqual({
    type: 'INCLUDE_MODULES',
    modules: ['analysis']
  })
});
```

* The action is triggered by `actions.includeModules(['analysis'])`
* The result of the action is checked by `expect()` and `toEqual`.

## Writing tests for reducers

At the moment tests for actions are added to [/test/reducers/romajs.spec.js](https://github.com/raffazizzi/romajs/blob/master/test/reducers/romajs.spec.js).

Reducers change the state, which includes data from the customization ODD. So tests for reducers are much more comprehensive. A list of things to be tested can be found in this [wiki page](https://github.com/raffazizzi/romajs/wiki/Test-scenarios).

Typically reducer tests will need some ODD data on which to run a test. There are three ways of providing these data:

### Read in a test ODD file 

At the moment there's only one test file in the code repository, a copy of [TEI Bare](https://github.com/raffazizzi/romajs/blob/master/test/data/bare.odd).

Tests are not meant to run in the browser, so files can be read directly from the disk, then parsed into JSON

```javascript
fs.readFile('test/data/bare.odd', 'utf-8', function(err, data){
  if (err) {
    throw "Unable to read file";
  }
  x2jParser.parseString(data, (err, result) => {
    
  })
})
```

### Type an ODD XML fragment

You can use backticks (` ` `) for multiline strings. Then parse it with into JSON.

```javascript
let odd = `<schemaSpec><moduleRef key="core" except="list item p"/></schemaSpec>`
  x2jParser.parseString(odd, (err, result) => { 

  })
})
```

### Write JSON directly

The JSON must conform to the output of [xml2js](https://github.com/Leonidas-from-XIV/node-xml2js).

```javascript
let json = { schemaSpec : [{
           moduleRef : [{$ : {"key" : "core", "include" : "p list" }} ]
         }] }
```

