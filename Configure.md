## Initialize
```javascript
var guideChimp = new GuideChimp(tour);
```
* `tour`: The name of the tour if HTML configuration being used or tour JavaScript object.

## Options

Options can be used to control GuideChimp behaviour and look-and-feel.

```javascript
var guideChimp = new GuideChimp(tour, options);
```

* `position`: Define the position of the tour steps (_top, bottom, right_ or _left_) _(default: 'top')_
* `useKeyboard`: Allow keyboard navigation between the steps _(default: true)_
* `exitEscape`: Stop tour on escape click _(default: true)_
* `exitOverlay`: Stop tour on overlay click _(default: true)_
* `showPagination`: Show pagination _(default: true)_
* `showProgressbar`: Show progress bar _(default: true)_
* `interaction`: Allow interaction with the highlighted components _(default: true)_

## Methods

* `start(stepNumber = 0, useIndex = true)`: Start the tour
   * `stepNumber`: Step number to start the tour from _(default: 0)_
   * `useIndex `: Use step number instead of the step index _(default: true)_
* `go(stepNumber = 0, useIndex = true)`: Go to the specific step number
  * `stepNumber`: Step number to continue the tour from _(default: 0)_
  * `useIndex `: Use step number instead of the step-index _(default: true)_
* `previous()`: Go to the previous step
* `next()`: Go to the next step
* `stop()`: Stop the tour
* `on(event, callback)`: Register an event listener for a tour event

## Events

* `onStart`: Called at the start of the tour
* `onBeforeChange`: Called before the step change
* `onAfterChange`: Called after the step change
* `onStop`: Called when the tour is stopped
* `onComplete`: Called when the tour is completed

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

In case the same HTML element being used in the multiple tours, you can define tour specific step attributes using the following pattern: `data-guidechimp{-tourname}-title`

#### Example

```html
<!-- HTML-->
<div class="tour-element"
     data-guidechimp-name="tour"
     data-guidechimp-step="1"
     data-guidechimp-title="Step title"
     data-guidechimp-description="Step description">
     YOUR-CONTENT-HERE
</div>

<div class="tour-element"
     data-guidechimp-name="tour1,tour2"
     data-guidechimp-tour1-step="2"
     data-guidechimp-tour2-step="1"
     data-guidechimp-title="Step title"
     data-guidechimp-tour1-description="Step description"
     data-guidechimp-tour2-description="Step description"
     data-guidechimp-position="bottom">  // common for all defined for this element tours
     YOUR-CONTENT-HERE
</div>
```

```javascript
// js
var guideChimp = new GuideChimp('myfirsttour', { position: 'bottom' });
```

### JavaScript Object

Following options can be used to configure tour via JavaScript:

* `element`: Query selector string or HTMLElement, if not defined, the tooltip will be centred on the screen
* `step`: Optional parameter indicating the step sequence number
* `title`: Title on the tooltip
* `description`: Description on the tooltip
* `position`: Preferred tooltip position
* `interaction`: Interact with the highlighted element
* `buttons`: Definitions of custom buttons. It can be an object or an HTML element, properties for the object:
  * `tag`: Button tag to render. Default: "button"
  * `title`: Button title
  * `class`: Button classes
  * `onClick`: This listener function is called on the onClick event.
* `onBeforeChange()`: This listener function is called before the step changes.
* `onAfterChange()`: This listener function is called after the step changes.

#### Example

```javascript
var tour = [
    {
        element: '#id',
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
var guideChimp = new GuideChimp(tour);
```
