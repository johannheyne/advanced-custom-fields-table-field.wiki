## The Basic Structure

The Pro version of the plugin just based on a script with the same functionality of the free version. This basic script is provided with actions and filters, similar to how it is handled in WordPress with PHP. Every pro feature is an own module that extends the basic script using actions and filters. On this basis, the plugin can also be extended by external add ons.

````txt
/js/
    core.js
    main.js
/modules/
    module_name/
        init.php
        script.js
````

## The Plugins Main Property

The script `core.js` loads first by `acf-table-v5.php acf_field_table::input_enqueue_scripts();` and initializes the global plugin variable `ACFTableField`.  

`var ACFTableField = {}`

The core script `js/core.js`, the main script `js/input-v5.js` and all module scripts extending this property `ACFTableField`.

````js
ACFTableField.core = new ACFTableFieldCore();
ACFTableField.main = new ACFTableFieldMain();
ACFTableField.module_name = new ACFTableFieldModuleName();
````

## core.js

The core.js provides the functionality of the actions and filters.

````js
ACFTableField.core.do_action( part, action, param = 'undefined' );
ACFTableField.core.add_action( part, action, callback );
ACFTableField.core.do_filter( part, filter, value );
ACFTableField.core.add_filter( part, filter, callback );
````
