# Actions / Reducers

## Include modules
*Action: INCLUDE_MODULES*

* :white_check_mark: add `moduleRef`
* :white_check_mark: do not create if already included

## Exclude modules
*Action: EXCLUDE_MODULES*

* :white_check_mark: remove `moduleRef`

## Include elements 
*Action: INCLUDE_ELEMENTS*

* :white_check_mark: remove from `moduleRef[@except]`
* :white_check_mark: add to `moduleRef[@include]` (when there is no `moduleRef[@except]`)
* :white_check_mark: remove `@except` when the last element is removed from `@except`
* :white_check_mark: create `moduleRef` when there isn't one and add element to its `@include`
* :white_check_mark: remove `elementSpec[@mode='delete']`
* :white_check_mark: do not include element already included
* :white_check_mark: all of the above with more than one element at the time
* :white_check_mark: create a `moduleRef` when there are no `moduleRef`s at all (edge/unusual case)

## Exclude elements
*Action: EXCLUDE_ELEMENTS*

* :white_check_mark: remove from `moduleRef[@include]`  
* :white_check_mark: remove module when this element is the only (or last) in `moduleRef[@include]`
* :white_check_mark: add to `moduleRef[@except]` (when there is no `moduleRef[@include]`)
* :white_check_mark: remove `elementRef`
* :white_check_mark: change `elementSpec` to `elementSpec[@mode='delete']`
* :white_check_mark: do not exclude element already excluded (i.e. already in `moduleRef/@except`)
* :x: do not exclude elements already excluded with `elementSpec[@mode='delete']`
  * can't fix: it would require traversing the ODD again and I'd rather keep the redundancy in the ODD (`moduleRef/@exclude` AND `elementSpec[@mode='delete']`as it doesn't change the ODD at compilation.
* :white_check_mark: all of the above with more than one element at the time

# Components / Selectors

## Determine and (de)select a module's elements for display
*Selector: getElementsForModule*

* :white_check_mark: select all elements when `moduleRef[not(@include or #except)]`
* :white_check_mark: select elements included with `moduleRef/@include`
* :white_check_mark: select elements referred with `elementRef`
* :white_check_mark: deselect elements excluded with `moduleRef/@except`
* :white_check_mark: deselect elements excluded with `elementSpec[@mode="delete"]`