GuideChimp can be extended using built-in and third-party plugins.
You can enable multiple plugins based on your needs.

## Enable Plugin as ES6 Module

```javascript
// core
import GuideChimp from 'guidechimp';

// plugins
import multiPage from 'guidechimp/dist/plugins/multiPage';
import removeAttribution from 'guidechimp/dist/plugins/removeAttribution';
// ...

// enable plugins
GuideChimp.extend(multiPage);
GuideChimp.extend(removeAttribution);
```

## Enable Plugin as HTML Dependency

```html
<script src="guidechimp/dist/guidechimp.min.js"></script>
<script src="guidechimp/dist/plugins/multiPage.js"></script>
<script src="guidechimp/dist/plugins/removeAttribution.js"></script>

<!-- Enable plugin as guideChimpPlugin{PluginName} -->
<script>
    GuideChimp.extend(guideChimpPluginMultiPage);
    GuideChimp.extend(guideChimpPluginRemoveAttribution);
</script>
```

##  Customize
You can create your own GuideChimp plugin to meet various needs.

Feel free to open a pull request to share your plugin.

GuideChimp plugin template:
```javascript


/**
 * GuideChimp Plugin Template
 * @param GuideChimpClass
 * @param GuideChimpFactory
 * @param args my custom arguments
 */
export default (GuideChimpClass, GuideChimpFactory, ...args) => {
    // extend GuideChimp()
    // e.g. add GuideChimp(tour).someMyMethod()
    GuideChimpClass.prototype.someMyMethod = (...args) => {};

    // extend GuideChimp
    // e.g. add GuideChimp.someMyMethod()
    GuideChimpFactory.someMyMethod = (...args) => {};

    // overriding existing API
    // e.g. extend GuideChimp().init()
    const parentInit = GuideChimpClass.prototype.init;
    GuideChimpClass.prototype.init = () => {
        parentInit();

        // some my extra code
        //...
    };
};
```
