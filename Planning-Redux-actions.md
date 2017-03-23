# Out of date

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
*Notes*: Loading a local file still needs to be implemented. Received ODD is parsed as json with [xml2js](https://github.com/Leonidas-from-XIV/node-xml2js).

## Users selects local source (optional)
TODO

## System retrieves p5subset.json
*Description*: The system retrieves the file with an ajax call to TEI Vault.
*Actions*: `REQUEST_P5`, `RECEIVE_P5`  
*Thunks*: `fetchP5`  
*Reducers*: `receivedP5`  
*Tests written*: yes  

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




