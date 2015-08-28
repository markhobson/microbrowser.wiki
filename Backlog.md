## API

* Handle server errors uniformly in jsoup & Selenium by introducing an error API to translate responses into exceptions using microdata embedded in error page
* Make MicrobrowserException abstract
* Consider adding separate form `Parameter` class (allows it to be `Unwrappable`)

## TCK

* Ensure nested properties are not visible from outer item
* Use hamcrest-compose or `samePropertyValuesAs` to build matchers
* Use OkHttp's `MockWebServerRule`

### Document

* `MicrodataDocument.getItems()`

### Item

* Relative itemid
* `MicrodataItem.getProperties()`
* `MicrodataItem.hasProperty`
* `MicrodataItem.getValues`
* itemref
* Items with multiple types

### Property

* Properties with multiple names

### Link

* Links with multiple rels
* Add invalid URL/404/500 tests for get/follow/submit

### Form

* Support all form control types
* Support overloaded form control names
* Support form encodings
* Don't submit disabled controls
* Support required attribute

## Test

* Add `microbrowser-test` module for fake implementations to test with

## HATEAOS

* Clone cookies on microbrowser state change?
