## API

* Handle server errors uniformly in jsoup & Selenium by introducing an error API to translate responses into exceptions using microdata embedded in error page
* Make MicrobrowserException abstract
* Consider moving implementation support classes from API into support module

## TCK

* itemref
* Links with multiple rels
* Items with multiple types
* Properties with multiple names
* Duplicated property names (getProperties or getValues?)
* hasProperty if no getProperties
* Relative itemid
* Add invalid URL/404/500 tests for get/follow/submit

## HATEAOS

* Clone cookies on microbrowser state change?
