## Options

GuideChimp can be initialized with the following options.

```javascript
var guideChimp = new GuideChimp({options});
```

* `position`: Define position of the tour steps (top, bottom, right or left) (default 'top')
* `useKeyboard`: Allow keyboard navigation between the steps (default true)
* `exitEscape`: Stop tour on escape click (default true)
* `exitOverlay`: Stop tour on overlay click (default true)
* `showPagination`: Show pagination (default true)
* `showProgressbar`: Show progress bar (default true)
* `interaction`: Interact with the highlighted components (default true)

## Attributes

HTML element attributes can be used to add tour steps definition directly in the HTML source code.

* `data-guidechimp-step`: Tour step number (int)
* `data-guidechimp-title`: Tour step title
* `data-guidechimp-description`: Tour step description (HTML supported)
* `data-guidechimp-position`: Position of the tour steps
* `data-guidechimp-interaction`: Interact with the highlighted components

## Methods

* `guideChimp.start()`: Start the tour
* _TODO_