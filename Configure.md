## Definition
```javascript
var guideChimp = new GuideChimp(tour);
```
* `tour`: The name of the tour if you use html attributes to define steps or an array of steps. If you use html attributes and you only have one tour per page, the tour variable may be undefined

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

## Step Defenition

You can define steps in two different ways:

#### Html attributes

You can use these HTML attributes:
* `guidechimp`: Indicates tour
* `guidechimp-step`: Tour step number (Number)
* `guidechimp-title`: Tour step title
* `guidechimp-description`: Tour step description (HTML supported)
* `guidechimp-position`: Position of the tour steps
* `guidechimp-interaction`: Interact with the highlighted components

If you have several tours on the page, you need to add a unique tour name to the attributes.
Example:

```html
<!-- HTML-->
<div class="myfirsttour-element"
     guidechimp-myfirsttour
     guidechimp-myfirsttour-step="1"
     guidechimp-myfirsttour-title="Some step title"
     guidechimp-myfirsttour-description="Some step description"
     guidechimp-myfirsttour-position="top"
     guidechimp-myfirsttour-interaction="false">
     Some title
</div>
```
```javascript
// js
var guideChimp = new GuideChimp('myfirsttour', { position: 'bottom' });
```
#### JS object
Here are the set of options that you can pass while defining steps as the object:

* `element`: Query selector string or HTMLElement, if not defined, the tooltip will be centered on the screen
* `step`: Optional parameter indicating step sequence number
* `title`: Title on the tooltip
* `description`: Description on the tooltip
* `position`: Preferred tooltip position
* `interaction`: Interact with the highlighted element
* `onBeforeChange`: The function is called before the step changes.
* `onAfterChange`: The function is called before the step changes.
* `buttons`: The custom buttons definitions

## Methods

* `guideChimp.start()`: Start the tour
* _TODO_