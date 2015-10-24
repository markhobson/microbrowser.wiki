## API

* Handle server errors uniformly in jsoup & Selenium by introducing an error API to translate responses into exceptions using microdata embedded in error page
* Make MicrobrowserException abstract
* Allow implementation elements to be wrapped (to complement `unwrap`)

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
* Support auto-submit forms (need to return refreshed document)
* Support Bootstrap-style control markup with overlaid label (Chrome cannot click invisible control)

## Selenium

* `SeleniumMicrodataDocument` should work from the root `WebElement` rather than `WebDriver` to enforce stale elements

## Test

* Add `microbrowser-test` module for fake implementations to test with

## HATEAOS

* Clone cookies on microbrowser state change?
