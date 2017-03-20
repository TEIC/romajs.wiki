## Include elements 
*Action: INCLUDE_ELEMENTS*

* :white_check_mark: remove from `moduleRef[@except]`
* :white_check_mark: add to `moduleRef[@include]` (when there is no `moduleRef[@except]`)
* :white_check_mark: remove `@except` when the last element is removed from `@except`
* :white_check_mark: create `moduleRef` when there isn't one and add element to its `@include`
* remove `elementSpec[@mode='delete']`
* include element already included (should not do anything)
* all of the above with more than one element at the time
* create a `moduleRef` when there are no `moduleRef`s at all (edge/unusual case)

## Exclude elements
*Action: EXCLUDE_ELEMENTS*

* :white_check_mark: remove from `moduleRef[@include]`  
* :white_check_mark: remove module when this element is the only (or last) in `moduleRef[@include]`
* :white_check_mark: add to `moduleRef[@except]` (when there is no `moduleRef[@include]`)
* :white_check_mark: remove `elementRef`
* :white_check_mark: change `elementSpec` to `elementSpec[@mode='delete']
* exclude element already included (should not do anything)
* all of the above with more than one element at the time