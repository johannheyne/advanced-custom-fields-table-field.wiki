## core.js

The `/js/core.js` provides the functionality of the actions and filters.

````js
ACFTableField.core.do_action( part, action, param = 'undefined' );
ACFTableField.core.add_action( part, action, callback );
ACFTableField.core.do_filter( part, filter, value );
ACFTableField.core.add_filter( part, filter, callback );
````

### do_action( part, action, param = 'undefined' )
* **part** _string_  
  `ACFTableField[{part_name}]`
* **action** _string_
* **param** _string/array_