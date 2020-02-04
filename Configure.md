## Initialize
```javascript
var guideChimp = new GuideChimp(tour);
```
* `tour`: The name of the tour if you use HTML attributes to define steps or an array of steps. If you use HTML attributes and you only have one tour per page, the tour variable may be undefined

## Options

GuideChimp can be initialized with the following options.

```javascript
var guideChimp = new GuideChimp(tour, options);
```

* `position`: Define position of the tour steps (top, bottom, right or left) (default 'top')
* `useKeyboard`: Allow keyboard navigation between the steps (default true)
* `exitEscape`: Stop tour on escape click (default true)
* `exitOverlay`: Stop tour on overlay click (default true)
* `showPagination`: Show pagination (default true)
* `showProgressbar`: Show progress bar (default true)
* `interaction`: Interact with the highlighted components (default true)

## Step Definition

You can define steps in two different ways:

### HTML Attributes

You can use these HTML attributes:
* `data-guidechimp-name`: Indicates tour names (list)
* `data-guidechimp-{tourname-}step`: Tour step number (Number)
* `data-guidechimp-(tourname)-title`: Tour step title
* `data-guidechimp-(tourname)-description`: Tour step description (HTML supported)
* `data-guidechimp-(tourname)-position`: Position of the tour steps
* `data-guidechimp-(tourname)-interaction`: Interact with the highlighted components

If you have several tours on the page, you need to add a unique tour name to the attributes.
Example:

```html
<!-- HTML-->
<div class="mytour-element"
     guidechimp-mytour
     guidechimp-mytour-step="1"
     guidechimp-mytour-title="Step title"
     guidechimp-mytour-description="Step description"
     guidechimp-mytour-position="top"
     guidechimp-mytour-interaction="false">
     YOUR-CONTENT-HERE
</div>
```
```javascript
// js
var guideChimp = new GuideChimp('mytour', { position: 'bottom' });
```
### JS object
Here is the set of options that you can pass while defining steps as the object:

* `element`: Query selector string or HTMLElement, if not defined, the tooltip will be centered on the screen
* `step`: Optional parameter indicating step sequence number
* `title`: Title on the tooltip
* `description`: Description on the tooltip
* `position`: Preferred tooltip position
* `interaction`: Interact with the highlighted element
* `buttons`: Custom buttons definitions

## Methods

* `start()`: Start the tour
* `onBeforeChange()`: This function is called before the step changes
* `onAfterChange()`: This function is called after the step changes
