## Include elements 
*Action: INCLUDE_ELEMENTS*

* remove from `moduleRef[@exclude]`
* add to `moduleRef[@include]` (when there is no `moduleRef[@exclude]`)
* create `moduleRef` when there isn't one and add element to its `@include`
* remove `elementSpec[@mode='delete']`

## Exclude elements
*Action: EXCLUDE_ELEMENTS*

* remove from `moduleRef[@include]`
* remove module when this element is the only (or last) in `moduleRef[@include]`
* add to `moduleRef[@exclude]` (when there is no `moduleRef[@include]`)
* remove `elementRef`
* change `elementSpec` to `elementSpec[@mode='delete']