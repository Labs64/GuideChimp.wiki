**Table of Contents**

* [Initialize](#initialize)
* [Options](#options)
* [Methods](#methods)
* [Events](#events)
* [Step Definition](#step-definition)
* [Plugins](#plugins)
* [Styling](#styling)

***

## Initialize
```javascript
var guideChimp = GuideChimp(tour);
```
* `tour`: The name of the tour if HTML configuration being used or tour JavaScript object.

## Options

Options can be used to control GuideChimp behaviour and look-and-feel.

```javascript
var guideChimp = GuideChimp(tour, options);
```

* `position`: Define the position of the tour steps (_top, bottom, right_ or _left_) _(default: 'top')_
* `useKeyboard`: Allow keyboard navigation between the steps _(default: true)_
* `exitEscape`: Stop tour on escape click _(default: true)_
* `exitOverlay`: Stop tour on overlay click _(default: true)_
* `showPagination`: Show pagination _(default: true)_
* `showProgressbar`: Show progress bar _(default: true)_
* `interaction`: Allow interaction with the highlighted components _(default: true)_
* `padding`: Padding between highlighted element and tooltip _(default: 10)_
* `scrollPadding`: Padding between top screen border and highlighted element _(default: 10)_
* `scrollBehavior`: Property that determines the scrolling behavior to the highlighted element _(default: auto)_

## Methods

* `start(stepNumber = 0, useIndex = true)`: Start the tour
   * `stepNumber`: Step number to start the tour from _(default: 0)_
   * `useIndex`: Use step index (top-down step position in HTML document) instead of the step number (`step` or `data-guidechimp-step` attribute) _(default: true)_
* `go(stepNumber = 0, useIndex = true)`: Go to the specific step number
  * `stepNumber`: Step number to continue the tour from _(default: 0)_
  * `useIndex`: Use step index (top-down step position in HTML document) instead of the step number (`step` or `data-guidechimp-step` attribute) _(default: true)_
* `previous()`: Go to the previous step
* `next()`: Go to the next step
* `stop()`: Stop the tour
* `on(event, callback)`: Register an event listener for a tour event

Methods *start(), go(), stop(), previous(), next()* support additional context, which will be made available in the corresponding events, such as `onStop()` and similar.

#### Example

```javascript
guide.stop({ flag: true });

guide.on('onStop', (context) => {
    const { flag } = context || {};

    if (flag) {
        // ...
    } else {
        // ... 
    }
});
```

## Events

* `onStart`: Called at the start of the tour
* `onBeforeChange`: Called before the step change
* `onAfterChange`: Called after the step change
* `onStop`: Called when the tour is stopped
* `onComplete`: Called when the tour is completed
* `onPrevious`: Called before the tour returns to the previous step
* `onNext`: Called before the tour move to the next step

#### Example

```javascript
guideChimp.on('onBeforeChange|onAfterChange', (to, from)=>{});

guideChimp.on('onStart|onStop|onComplete', ()=>{});
```

## Step Definition

You can define steps in two different ways ([HTML Attributes](#html-attributes) or [JavaScript Object](#javascript-object)):

### HTML Attributes

Use these HTML attributes:

* `data-guidechimp-tour`: Name of the tour(-s); multiple tours need to be separated by a comma
* `data-guidechimp-step`: Tour step number (number)
* `data-guidechimp-title`: Tour step title
* `data-guidechimp-description`: Tour step description (HTML supported)
* `data-guidechimp-position`: Position of the tour steps
* `data-guidechimp-interaction`: Interact with the highlighted components
* `data-guidechimp-scrollPadding`: Override global padding between top screen border and highlighted element

In case the same HTML element being used in the multiple tours, you can define tour specific step attributes using the following pattern: `data-guidechimp{-tourname}-title`

#### Example

```html
<!-- Single tour -->
<div class="tour-element"
     data-guidechimp-tour="tour"
     data-guidechimp-step="1"
     data-guidechimp-title="Step title"
     data-guidechimp-description="Step description">
     YOUR-CONTENT-HERE
</div>

<!-- Multiple tours -->
<div class="tour-element"
     data-guidechimp-tour="tour1,tour2"
     data-guidechimp-tour1-step="2"
     data-guidechimp-tour2-step="1"
     data-guidechimp-title="Step title"
     data-guidechimp-tour1-description="Step description"
     data-guidechimp-tour2-description="Step description"
     data-guidechimp-scrollPadding="100"
     data-guidechimp-position="bottom">  // common for all defined for this element tours
     YOUR-CONTENT-HERE
</div>
```

```javascript
// js
var guideChimp = GuideChimp('tour');
```

### JavaScript Object

Following options can be used to configure tour via JavaScript:

* `element`: Query selector string or HTML element; if not defined, the tooltip will be centred on the screen; see also [How to verify CSS selector](https://netlicensing.io/blog/2020/10/12/validate-css-selectors/)
* `step`: Step number _(optional)_
* `title`: Tour step title
* `description`: Tour Step description
* `position`: Position of the tour steps
* `interaction`: Allow interaction with the highlighted components
* `buttons`: Custom action buttons; can be an object or HTML element
  * `tagName`: HTML element to be used for button rendering _(default: 'button')_
  * `title`: Button title
  * `class`: Button style class(-es)
  * `onClick`: Listener function called on the element click
* `scrollPadding`: Override global padding between top screen border and highlighted element
* `onBeforeChange()`: Listener function called before the step change
* `onAfterChange()`: Listener function called after the step change

#### Example

```javascript
var tour = [
    {
        element: '#element-id',
        title: 'Step title',
        description: 'Step description',
        buttons: [
            {
                title: 'See more',
                class: 'tour-button',
                onClick: function () {
                    alert("Step button click");
                }
            }
        ]
    },
];
var guideChimp = GuideChimp(tour);
guideChimp.start();
```

## Plugins

GuideChimp can be extended using [Built-In](https://github.com/Labs64/GuideChimp/wiki/Plugins#build-in-plugins) and [Third-Party](https://github.com/Labs64/GuideChimp/wiki/Plugins#third-party-plugins) plugins.

You can enable multiple plugins based on your needs.

### Enable Plugin as ES6 Module

```javascript
// core
import GuideChimp from 'guidechimp';

// plugins
import licensing from 'guidechimp/dist/plugins/licensing';
import beacons from 'guidechimp/dist/plugins/beacons';
import multiPage from 'guidechimp/dist/plugins/multiPage';
import googleAnalytics from 'guidechimp/dist/plugins/googleAnalytics';
import triggers from 'guidechimp/dist/plugins/triggers';
import lazyLoading from 'guidechimp/dist/plugins/lazyLoading';
// ...

// enable plugins
GuideChimp.extend(licensing, { id: %CUSTOMER_NUMBER% });
GuideChimp.extend(beacons);
GuideChimp.extend(multiPage);
GuideChimp.extend(googleAnalytics);
GuideChimp.extend(triggers);
GuideChimp.extend(lazyLoading);
```

### Enable Plugin as HTML Dependency

```html
<script src="guidechimp/dist/guidechimp.min.js"></script>
<script src="guidechimp/dist/plugins/licensing.js"></script>
<script src="guidechimp/dist/plugins/beacons.js"></script>
<script src="guidechimp/dist/plugins/multiPage.js"></script>
<script src="guidechimp/dist/plugins/googleAnalytics.js"></script>
<script src="guidechimp/dist/plugins/triggers.js"></script>
<script src="guidechimp/dist/plugins/lazyLoading.js"></script>

<!-- Enable plugin as guideChimpPlugin{PluginName} -->
<script>
    GuideChimp.extend(guideChimpPluginLicensing, { id: %CUSTOMER_NUMBER% });
    GuideChimp.extend(guideChimpPluginBeacons);
    GuideChimp.extend(guideChimpPluginMultiPage);
    GuideChimp.extend(guideChimpPluginGoogleAnalytics);
    GuideChimp.extend(guideChimpPluginTriggers);
    GuideChimp.extend(guideChimpPluginLazyLoading);
</script>
```

### Licensing

Commercial GuideChimp plugins require a [valid customer account](https://www.labs64.com/guidechimp/#guidechimp-licensing) with the assigned plan and [additional configuration](https://github.com/Labs64/GuideChimp/wiki/Licensing-plugin), which will be used to validate the availability of particular GuideChimp functions or plugins for the given customer account.

### Plugins Development

You can contribute and create own GuideChimp Plugin to meet various needs; e.g. integrate with other services such as User Surveys, Analytics, Collaboration and many others.

Use GuideChimp [plugin boilerplate](https://github.com/Labs64/GuideChimp/tree/master/plugins/_boilerplate) as a starting point for your plugin development.


## Styling

You can override GuideChimp [styles](https://github.com/Labs64/GuideChimp/blob/master/src/assets/imports/_base.scss) and define your individual Look and Feel for the visual elements.

#### Example

```css
/* Change the background of the highlighted element */
.gc-highlight {
    background: none;
}

/* Change overlay color and transparency */
.gc-overlay {
    opacity: 0.5;
    background-color: #F08B53;
}

/* Change progressbar color */
.gc-progressbar {
    background-color: #7B2A10;
}

/* Wide tooltip */
.gc-tooltip {
    min-width: 700px;
    max-width: 800px;
}

/* Extended (high) decription area */
.gc-description {
    max-height: 500px;
}
```