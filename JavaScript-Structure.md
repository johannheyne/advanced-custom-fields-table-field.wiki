The Pro version of the plugin is based on the script of the free version. The script of the free version is provided with actions and filters, similar to how it is handled in WordPress with PHP. The functionality of the actions and filters are located in `core.js`. The script `core.js` loads first and initializes the global plugin variable `ACFTableField`.

````txt
/js/
    core.js // inits ACFTableField and extend it ACFTableField.core
    input-v5.js // ACFTableField.main
/modules/
    module_name/
        script.js // ACFTableField.module_name
````

`var ACFTableField = {};`