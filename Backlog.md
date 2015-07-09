## API

* Handle server errors uniformly in jsoup & Selenium by introducing an error API to translate responses into exceptions using microdata embedded in error page
* Make MicrobrowserException abstract
* Consider moving implementation support classes from API into support module

## TCK

* Nested item property values
* itemref
* Links with multiple rels
* Items with multiple types
* Properties with multiple names
* Duplicated property names 
* Relative itemid
* Add invalid URL/404/500 tests for get/follow/submit

## HATEAOS

* Clone cookies on microbrowser state change?
