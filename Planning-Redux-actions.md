Document for planning actions that the application needs to support.

## User selects ODD
*Description*: this could be from a drop-down list of pre-sets, or marking an ODD file for upload from the local system.  
*Actions*: `SELECT_ODD`  
*Thunks*: n/a  
*Reducers*: `selectedOdd`  
*Tests written*: yes  
*Notes*:

## System retrieves ODD file
*Description*: The system retrieves the file, either with an ajax call or by loading a local file via the browser.   
*Actions*: `REQUEST_ODD`, `RECEIVE_ODD`  
*Thunks*: `fetchOdd`  
*Reducers*: `receivedOdd`  
*Tests written*: yes  
*Notes*: Loading a local file still needs to be implemented  

## System compiles ODD using OxGarage
*Description*: The system posts the ODD to OxGarage and receives the compiled ODD.    
*Actions*: `REQUEST_OXGARAGE_TRANSFORM`, `RECEIVE_FROM_OXGARAGE`  
*Thunks*: `postToOxGarage`  
*Reducers*: `receivedOdd`  
*Tests written*: yes  
*Notes*: OxGarage expects the posted ODD to be an octet-stream, so we use the HTML5 File API to bundle the string in a Blob.

## System parses compiled ODD so that i can be used by the application as effectively as possible
*Description*: The system posts the ODD to OxGarage and receives the compiled ODD.    
*Actions*: `SET_COMPILED_ODD`  
*Thunks*: `compiledOdd`  
*Reducers*: `receivedOdd`  
*Tests written*: yes  
*Notes*: The current approach is to convert the data into a JSON object using [xml2js](https://github.com/Leonidas-from-XIV/node-xml2js). The librabry performs this transformation asynchronously, so we need a thunk.

## System processes compiled ODD data into useful units and adds them to the application state
Units:
 * Modules
 * Elements
 * Element classes
 * Attribute classes
 * Macros
Notes: 
 * Distinguish at this stage which units were deleted, added, modified, or unchanged from P5. This will be useful for user interaction as well as data visualization

## User edits and adds metadata
Notes:
 * Predetermined fields (like in the current Roma)
 * XML editor? Wellformedness can be checked locally, OxGarage for validation

## Interaction with modules
 * User requests list of modules
 * User selects/deselection modules
 * System updates data representation (e.g. by marking relevant units as deleted)

## Interaction with elements
 * Add new or edit existing element 
  * Description
  * Class membership
  * Element-specific attributes
  * Content
  * Schematron
  * Examples

## Interaction with Attribute classes
 * Show included/excluded/modified classes
 * Include, exclude classes
 * Edit

## Interaction with Attributes
 * Create new (and add to class or element) 
  * Name
  * Description
  * optional/required
  * datatype, cardinality
  * default value (maybe not??)
  * List of values 
   * Expand for descriptions, etc

## Request documentation
 * User sets Format
 * Post and Get from OxGarage

## Export




