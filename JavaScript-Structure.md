## The Basic Structure

````txt
/js/
    core.js
    main-v5.js
/modules/
    module_name/
        init.php
        script.js
````

The Pro version of the plugin is just based on a script `/js/main-v5.js` that has the same functionality of the free version. But this main script `/js/main-v5.js` provides actions and filters, similar to WordPress´s PHP filters and actions. So every Pro feature is an own module `/modules/{module_name}/script.js` that extends the basic script using actions and filters.

## The Plugins Main global Property

`var ACFTableField = {}`

The core script `/js/core.js`, the main script `/js/main-v5.js` and all modules scripts extending this property `ACFTableField`.

````js
ACFTableField.core = new ACFTableFieldCore();
ACFTableField.main = new ACFTableFieldMain();
ACFTableField.module_name = new ACFTableFieldModuleName();
````

## core.js

The `/js/core.js` provides the functionality of the actions and filters.

````js
ACFTableField.core.do_action( part, action, param = 'undefined' );
ACFTableField.core.add_action( part, action, callback );
ACFTableField.core.do_filter( part, filter, value );
ACFTableField.core.add_filter( part, filter, callback );
````

## Registering of the Scripts

The `/js/core.js`and `/js/main-v5.js`scripts are registered by:
````js
"/acf-table-v5.php", class acf_field_table::input_enqueue_scripts()
````

### Modules
The scripts of the modules are registered in their init.php `modules/{module_name}/init.php` which are loaded in:
````js
"acf-table-v5.php", class acf_field_table::init_modules()
````

## Initializing

Before the main script `/js/main-v5.js` can do its work, all other module scripts must be loaded and initialized to add their filters and actions. To let the main script know about the modules which contain a `script.js` file, they are added to the global property `ACFTableFieldModules` by their folder names in:
````js
"/acf-table-v5.php", class acf_field_table::input_enqueue_scripts()
ACFTableFieldModules = ['module_1','module_2'];
````
Before the main script initialize it self in `ACFTableField.main.init_main()` it waits for all module scripts registered in `ACFTableFieldModules` to be loaded and then initialized at `ACFTableField.main.init_modules()`.
