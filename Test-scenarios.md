## Include elements 
*Action: INCLUDE_ELEMENTS*

* remove from `moduleRef[@except]`
* add to `moduleRef[@include]` (when there is no `moduleRef[@except]`)
* create `moduleRef` when there isn't one and add element to its `@include`
* remove `elementSpec[@mode='delete']`
* include element already included (should not do anything)
* all of the above with more than one element at the time

## Exclude elements
*Action: EXCLUDE_ELEMENTS*

* remove from `moduleRef[@include]` :white_check_mark: 
* remove module when this element is the only (or last) in `moduleRef[@include]` :white_check_mark:
* add to `moduleRef[@except]` (when there is no `moduleRef[@include]`) :white_check_mark:
* remove `elementRef` :white_check_mark:
* change `elementSpec` to `elementSpec[@mode='delete'] :white_check_mark:
* exclude element already included (should not do anything)
* all of the above with more than one element at the time