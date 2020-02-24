## Plugin
_Work in Progress section_

GuideChimp can be extended using out-of-the-box and third-party plugins.

By default, GuideChimp comes with core code only and no installed plugins. 

You can load multiple plugins based on your need.

## Loading plugins as ES6 module
```javascript
// core
import GuideChimp from 'guidechimp';

// plugins
import multiPage from 'guidechimp/dist/plugins/multiPage';
import removeAttribution from 'guidechimp/dist/plugins/removeAttribution';
// ...

// use plugins
GuideChimp.extend(multiPage);
GuideChimp.extend(removeAttribution);
``` 
## Loading plugins in the browser
```
<script src="path/to/guidechimp/dist/guidechimp.min.js"></script>
<script src="path/to/guidechimp/dist/plugins/multiPage.js"></script>
<script src="path/to/guidechimp/dist/plugins/removeAttribution.js"></script>

<!-- Load plugin as guideChimpPlugin{PluginName} -->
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

## Out-of-the-Box Plugins
### Open Source
* **multiPage** - Use guided tour accross the pages

### Commercial
* **removeAttribution** - remove "Made with GuideChimp" attribution

## Third-Party Plugins
* _TODO_

## MultiPage
The multiPage plugin expands the features of the GuideChimp allowing you to use guided tour across the pages.

MultiPage plugin adds a new `.continue()` method, which automatically starts a tour in case it needs to be continued.

_first-page.html_
```html
<div id="step1">First step</div>
<div id="step3">Third step</div>
<div><button id="startTour" class="start-tour">Start Tour</button></div>
<script>
GuideChimp.extend(guideChimpPluginMultiPage);

     var tour = [
        {
            element: '#step1',
            title: 'Step 1',
            description: 'Lorem ipsum dolor sit amet, consectetur adipiscing elit.',
            multiPage: {
                page: 'first-page.html',
            },
        },
        {
            element: '#step2',
            title: 'Step 2',
            description: 'Lorem ipsum dolor sit amet, consectetur adipiscing elit.',
            multiPage: {
                page: 'second-page.html',
            },
        },
        {
            element: '#step3',
            title: 'Step 3',
            description: 'Lorem ipsum dolor sit amet, consectetur adipiscing elit.',
            multiPage: {
                page: 'first-page.html',
            },
        },
    ];

    const guide = GuideChimp(tour);

    // detect that the tour should be continued, and automatically continue the tour with the necessary step
    guide.continue();

    document.getElementById('startTour').onclick = () => {
        guide.start();
    }
</script>
```

_second-page.html_
```html
<div id="step2">Second step</div>

<script>
    GuideChimp.extend(guideChimpPluginMultiPage);

     var tour = [
        {
            element: '#step1',
            title: 'Step 1',
            description: 'Lorem ipsum dolor sit amet, consectetur adipiscing elit.',
            multiPage: {
                page: 'first-page.html',
            },
        },
        {
            element: '#step2',
            title: 'Step 2',
            description: 'Lorem ipsum dolor sit amet, consectetur adipiscing elit.',
            multiPage: {
                page: 'second-page.html',
            },
        },
        {
            element: '#step3',
            title: 'Step 3',
            description: 'Lorem ipsum dolor sit amet, consectetur adipiscing elit.',
            multiPage: {
                page: 'first-page.html',
            },
        },
    ];

    const guide = GuideChimp(tour);

    // detect that the tour should be continued, and automatically continue the tour with the necessary step
    guide.continue();
</script>
```

## RemoveAttribution
Remove "Made with GuideChimp" attribution.

```javascript
import GuideChimp from 'guidechimp';
import removeAttribution from 'guidechimp/dist/plugins/removeAttribution';

GuideChimp.extend(removeAttribution);
```

