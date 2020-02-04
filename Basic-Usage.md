## Basic Usage (HTML)
```javascript
const guideChimp = new GuideChimp('mytour');
guideChimp.start();
```

```html
<div data-guidechimp-tour="mytour"
     data-guidechimp-step="1"
     data-guidechimp-title="Title: Step 1"
     data-guidechimp-description="Description: Lorem Ipsum is simply dummy text of the printing and typesetting industry.">
</div>
```

See in action - _TODO_

## Basic Usage (JavaScript)
```html
<script>
// init GuideChimp
var guideChimp = new GuideChimp([{
    element: '#step1',
    title: 'Title: Step 1',
    description: 'Description: Lorem Ipsum is simply dummy text of the printing and typesetting industry.',
}]);

// start tour
guideChimp.start();
</script>
```

See in action - https://codepen.io/netlicensing/full/QWwXRoQ