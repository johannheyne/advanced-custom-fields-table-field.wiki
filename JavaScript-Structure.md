The Pro version of the plugin just extends a script with the same functionality of the free version. The script of the free version is provided with actions and filters, similar to how it is handled in WordPress with PHP. Every pro feature is an single module that extends the basic free version using actions and filters. On this basis, the plugin can also be extended by external add ons.

````txt
/js/
    core.js
    main.js
/modules/
    module_name/
        script.js
````

The script `core.js` loads first and initializes the global plugin variable `ACFTableField`. The Core script, the main script and all modules extend this variable.

## core.js

The core.js provides the functionality of the actions and filters.

````js
ACFTableField.core.do_action( part, action, param = 'undefined' );
ACFTableField.core.add_action( part, action, callback );
ACFTableField.core.do_filter( part, filter, value );
ACFTableField.core.add_filter( part, filter, callback );
````

