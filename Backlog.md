## API

* Handle server errors uniformly in jsoup & Selenium by introducing an error API to translate responses into exceptions using microdata embedded in error page
* Make MicrobrowserException abstract
* Consider adding separate form `Parameter` class (allows it to be `Unwrappable`)

## TCK

* Ensure nested properties are not visible from outer item
* Use hamcrest-compose or `samePropertyValuesAs` to build matchers
* Use OkHttp's `MockWebServerRule`
* `MicrodataDocument.getItems()`
* `MicrodataItem.getProperties()`
* `MicrodataItem.hasProperty`
* `MicrodataItem.getValues`
* itemref
* Links with multiple rels
* Items with multiple types
* Properties with multiple names
* Relative itemid
* Add invalid URL/404/500 tests for get/follow/submit
* Support all form control types

## Test

* Add `microbrowser-test` module for fake implementations to test with

## HATEAOS

* Clone cookies on microbrowser state change?
