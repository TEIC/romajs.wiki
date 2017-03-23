## JavaScript libraries

Tests mainly use these JavaScript libraries:

* [expect](https://github.com/mjackson/expect) - to write assertions and test results
* [redux-mock-store](https://github.com/arnaudbenard/redux-mock-store) - to emulate Redux data store
* [enzyme](https://github.com/airbnb/enzyme) - to test React components
* [xml2js](https://github.com/Leonidas-from-XIV/node-xml2js) - to convert XML to JSON
* [js-traverse](https://github.com/substack/js-traverse) - to effectively parse JSON

## Writing tests for actions

At the moment tests for actions are all added to [/test/actions/romajs.spec.js](https://github.com/raffazizzi/romajs/blob/master/test/actions/romajs.spec.js).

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

At the moment tests for reducers are all added to [/test/reducers/romajs.spec.js](https://github.com/raffazizzi/romajs/blob/master/test/reducers/romajs.spec.js).

Reducers change the state, which includes data from the customization ODD. So tests for reducers are much more comprehensive. A list of things to be tested can be found in this [wiki page](https://github.com/raffazizzi/romajs/wiki/Test-scenarios).

Like for action tests, the `it()` function is used to wrap tests. If the data is loaded asynchronously, a callback needs to be passed as parameter and called when the test is completed.

```javascript
it('should handle some ACTION', (done) => {

 // test code with and asynchronous function
 x2jParser.parseString(odd, (err, result) => { 
   // then call the callback
   done();
 })

})
```

Typically reducer tests will need some ODD data on which to run a test. There are three ways of providing these data:

### Read in a test ODD file (asynchronous)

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

### Type an ODD XML fragment (asynchronous)

You can use backticks (`) for multiline strings. Then parse it with into JSON.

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
### Update state and test

Update the app state with the ODD data and an action whose reducer you want to test.

```javascript
let state = romajsApp({
       odd: { customization: { json: { schemaSpec : [{
           moduleRef : [
             {$ : {"key" : "core", "include" : "p list" }},
             {$ : {"key" : "tei"}}]
         }] } } },
       selectedOdd: ''
    }, {
      type: 'EXCLUDE_ELEMENTS',
      elements: ['p', 'list'],
      module: "core"
    })
```

Finally, test for the expected changed state:

```javascript
var expectedModule = state.odd.customization.json.schemaSpec[0].moduleRef
expect(expectedModule.length).toEqual(1)
```
## Writing tests for Components

Components need little testing since most of the work is done by React functions. When tested, there are two types of components to test.

### Simple components

Test that a component's elements are generated and the parameters are set correctly.

Create a component using Enzyme's `shallow()` and set the expected parameters. Functions can be mocked with `expect.createSpy()`:

```JavaScript
const onClick = expect.createSpy();
let Component;

beforeEach(() => {
	Component = shallow(
		<components.Module
			onClick={onClick}
			selected={true}
      ident={"core"}
		/>
	);
});
```
Then verify properties and simulate events.

```JavaScript
it('should render', () => {
  expect(Component.find('li span').text()).toEqual("core");
  Component.find('li span').simulate('click');
  expect(onClick).toHaveBeenCalled();
});
```
### Containers

Containers are more complex components that derive data from the state, so a state needs to be mocked and provided to the components with `<Provider>`.

```JavaScript
const store = mockStore({
   odd: {
     customization: { json : { } }, // fill this in with ODD data
     localsource: { json : P5 } // P5 is a version of p5subset.json that is available globally to the tests
   },
   selectedOdd: ''
})

let Component, ModuleListComponent;

beforeEach(() => {
  const wrapper = mount(
    <Provider store={store}>
      <containers.FullModuleList />
    </Provider>
  );

  Component = wrapper.find(containers.FullModuleList);
  ModuleListComponent = Component.find(components.ModuleList);
});

it('should render', () => {
  expect(Component.length).toBeTruthy();
  expect(ModuleListComponent.length).toBeTruthy();
})
```

## Writing tests for selectors

Some containers need to perform more complex operations to derive data from the state (because the state holds a JSON serialization of the ODD XML). These operations should be written as [Selectors](http://redux.js.org/docs/recipes/ComputingDerivedData.html) for performance and so that they can be tested independently.

A store needs to be mocked and passed to the selector as well as any required parameter. The following example mocks a store and passes a module's name as a parameter to determine which elements from that module are currently included:

```JavaScript
it('should select all elements with moduleRef', (done) => {

  let odd = `<schemaSpec><moduleRef key="core"/></schemaSpec>`
  x2jParser.parseString(odd, (err, result) => {
    const state = {
       odd: {
         customization: { json : result },
         localsource: { json : P5 }
       },
       selectedOdd: ''
    }

    let elements = selectors.getElementsForModule(state, {module: "core", module_selected: true})
    let deselected = elements.filter((el)=>{
      return !el.selected
    })

    expect(deselected.length).toEqual(0)

    done()
  })
})
```
