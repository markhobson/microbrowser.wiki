## API

* Handle server errors uniformly in jsoup & Selenium by introducing an error API to translate responses into exceptions using microdata embedded in error page
* Make MicrobrowserException abstract
* Consider moving implementation support classes from API into support module

## TCK

* Add invalid URL/404/500 tests for get/follow/submit
* Add getLink(s) ITs for multiple rels
* Add getItem(s) ITs for multiple types
* Add getProperty ITs for multiple names
* Relative itemid
* itemref support
* Deep property values

## HATEAOS

* Clone cookies on microbrowser state change?
