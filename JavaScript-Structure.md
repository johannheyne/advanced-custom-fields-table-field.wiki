## The Basic Structure

The Pro version of the plugin just based on a script `js/main-v5.js` with the same functionality of the free version. This main script `js/main-v5.js` is provided with actions and filters, similar to how it is handled in WordPress with PHP. Every Pro feature is an own module `modules/{module_name}/script.js` that extends the basic script using actions and filters.

````txt
/js/
    core.js
    main-v5.js
/modules/
    module_name/
        init.php
        script.js
````

## The Plugins Main Property

The script `js/core.js` is loading first and initializes the global plugin variable `ACFTableField`.  

`var ACFTableField = {}`

The core script `js/core.js`, the main script `js/main-v5.js` and all modules scripts extending this property `ACFTableField`.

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

## Registering of the Scripts

The `js/core.js`and `js/main-v5.js`scripts are registered by `acf-table-v5.php` `acf_field_table::input_enqueue_scripts();`

The scripts of the modules are registered in their init.php `modules/{module_name}/init.php` which are loaded in `acf-table-v5.php acf_field_table::init_modules()`.

## The Global Property `ACFTableFieldModules`

To let the main script know about the modules, they are registering by their folder names in an global propery `ACFTableFieldModules = ['module_1','module_2']` in `acf-table-v5.php acf_field_table::init_modules()`.

## Initializing of the Scripts

Before the main script `js/main-v5.js` can do its work, all other module scripts must be initialized to add their filters and actions. Before the main script initialize in `ACFTableField.main.init_main()` it waits for all module scripts in `ACFTableField.main.init_modules()` to be loaded and initialized. `ACFTableField.main.init_modules()` uses the global propery `ACFTableFieldModules`.

