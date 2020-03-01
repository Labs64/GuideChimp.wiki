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

## Plugins Development

You can contribute and create own GuideChimp Plugin to meet various needs; e.g. integrate with other services such as User Surveys, Analytics, Collaboration and many others.

Use GuideChimp [plugin boilerplate](https://github.com/Labs64/GuideChimp/tree/master/plugins/boilerplate) as a starting point for your plugin development.