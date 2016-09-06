## core.js

The `/js/core.js` provides the functionality of the actions and filters.

````js
ACFTableField.core.do_action( part, action, param = 'undefined' );
ACFTableField.core.add_action( part, action, callback );
ACFTableField.core.do_filter( part, filter, value );
ACFTableField.core.add_filter( part, filter, callback );
````

### add_action( part, action, callback )

Example:
````js
ACFTableField.core.add_action( 'main', 'table_render_end', function( param ) {
    
    // Do something after the table was rendered in main-v5.js.
    // May use some given parameter.
} );
````
* **part** `string` _required_  
  `ACFTableField[{part_name}]`  
   The action must defined in the part, where the action is provided. The actions of a part are stored in the property `ACFTableField[{part_name}].actions`
* **action** `string` _required_  
    The name of the action.
* **callback** `function` _required_  