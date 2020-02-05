## Basic Usage (HTML)
```javascript
const guideChimp = new GuideChimp('mytour');
guideChimp.start();
```

```html
<div data-guidechimp-tour="mytour"
     data-guidechimp-step="1"
     data-guidechimp-title="Step 1"
     data-guidechimp-description="Lorem ipsum dolor sit amet, consectetur adipiscing elit.">
</div>
```

_See it in action - https://codepen.io/netlicensing/full/RwPwRNw_

## Basic Usage (JavaScript)
```html
<script>
// init GuideChimp
var guideChimp = new GuideChimp([{
    element: '#step1',
    title: 'Step 1',
    description: 'Lorem ipsum dolor sit amet, consectetur adipiscing elit.',
}]);

// start tour
guideChimp.start();
</script>
```

_See it in action - https://codepen.io/netlicensing/full/QWwXRoQ_

## Examples

See other GuideChimp examples [here](Examples).