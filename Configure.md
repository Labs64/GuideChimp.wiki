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

## Methods

* `start(stepNumber = 0, useIndex = true)`: Start the tour
   * `stepNumber`: The number of the step from which the tour begins. Default: 0
   * `useIndex `: if set to true, the stepNumber will be used as step index instead of the step number. Default: true
* `go(stepNumber = 0, useIndex = true)`: Go to specific step number
  * `stepNumber`: The number of the step from which the tour begins. Default: 0
  * `useIndex `: if set to true, the stepNumber will be used as step index instead of the step number.
* `previous()`: Go to previous step
* `next()`: Go to nextstep
* `stop()`: Stop the tour
* `on(event, callback)`: Register an event listener for a tour event.

## Events
* `onStart`: Called at the start of the tour
* `onBeforeChange`: Called before the step changes
* `onAfterChange`: Called after the step changes
* `onStop`: Called when tour is stopped
* `onComplete`: Called when tour is successfully completed

## Step Definition

You can define steps in two different ways:

### HTML Attributes

You can use these HTML attributes:
* `data-guidechimp-tour`: Indicates the name of the tour or tours. The names of several tours are separated by a comma
* `data-guidechimp-step`: Tour step number (Number)
* `data-guidechimp-title`: Tour step title
* `data-guidechimp-description`: Tour step description (HTML supported)
* `data-guidechimp-position`: Position of the tour steps
* `data-guidechimp-interaction`: Interact with the highlighted components

If you use an html element in several tours and you need to redefine the attributes for a specific step of the tour, add the name of your tour to the attribute name. Example data-guidechimp-{mytourname}-position="top"

**Example:**
```html
<!-- HTML-->
<div class="myfirsttour-element"
     data-guidechimp-name="myfirsttour"
     data-guidechimp-step="1"
     data-guidechimp-title="Step title"
     data-guidechimp-description="Step description">
     YOUR-CONTENT-HERE
</div>
<div class="myfirsttour-and-mysecondttour-element"
     data-guidechimp-name="myfirsttour,mysecondttour"
     data-guidechimp-myfirsttour-step="2"
     data-guidechimp-mysecondttour-step="1"
     data-guidechimp-myfirsttour-description="myfirsttour step description"
     data-guidechimp-mysecondttour-description="mysecondttour step description"
     data-guidechimp-position="bottom" // common to all tours using this html element
>
     YOUR-CONTENT-HERE
</div>
```

```javascript
// js
var guideChimp = new GuideChimp('myfirsttour', { position: 'bottom' });
```
### JS object
Here is the set of options that you can pass while defining steps as the object:

* `element`: Query selector string or HTMLElement, if not defined, the tooltip will be centered on the screen
* `step`: Optional parameter indicating step sequence number
* `title`: Title on the tooltip
* `description`: Description on the tooltip
* `position`: Preferred tooltip position
* `interaction`: Interact with the highlighted element
* `buttons`: Definitions of custom buttons. It can be an object or an HTML element, properties for the object:
  * `tag`: Button tag to render. Default: "button"
  * `title`: Button title
  * `class`: Button classes
  * `onClick`: This listener function is called on the onclick event.
* `onBeforeChange()`: This listener function is called before the step changes.
* `onAfterChange()`: This listener function is called after the step changes.