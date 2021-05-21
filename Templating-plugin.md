![License](https://img.shields.io/badge/License-Commercial-yellow.svg)

This plugin allows you to easily theme your GuideChimp, replace the default templates with your custom templates. 

## Installation

Please refer to the plugins' installation and configuration Wiki [page](https://github.com/Labs64/GuideChimp/wiki/Configure#plugins).

**Note:**
Commercial GuideChimp plugins require a [valid customer account](https://www.labs64.com/guidechimp/#guidechimp-licensing) with the assigned plan and [additional configuration](https://github.com/Labs64/GuideChimp/wiki/Licensing-plugin), which will be used to validate the availability of particular GuideChimp functions or plugins for the given customer account.


## Templating engine
GuideChimp template engine has a number of features to help applying arbitrary data to your templates:

* Nested data and arbitrary Javascript ({{title}})
* Registration of event handlers (@click="next()")
* Conditional evaluation (if="condition")
* Looping (for="(step, index) in steps")
* Updates the element’s innerHTML with html attribute (html="{{title}}")
* Inserting variables containing DOM Element({{document.createElement('div')}})
* Template tag (<template>)

### Nested data and arbitrary Javascript ({{currentStep.title}})
```{{...}}``` blocks can be in attribute values and in HTML content.When used in an attribute value, the retrieved data is converted to a string before being added to the DOM. When used in element content, ```{{...}}``` blocks can return either strings or return DOM elements, in which case the DOM element will be added to the tree.

Simple use:
```html
<div class="gc-title">{{title}}</div>
```

Using javascript expressions:
```html
<div class="gc-navigation-next {{ (!nextStep || !showNavigation) ? 'gc-hidden': '' }}"></div>
```

### Registration of event handlers (@click="next()")
You can use the ```@eventName``` attribute to listen events and run some function when they’re triggered.

```html
<div class="gc-navigation-next"
     @click="next"></div>
```
The template above is equal to:
```javascript
const next = ()=>{ console.log('User clicked Next') };

const el = document.createElement('div');

el.classList.add('gc-navigation-next');

el.addEventListener('click', ()=>{
  return next();
});
```

Sometimes you need to pass an event object, it is available in the $event variable
```html
<div class="gc-navigation-next"
     @click="next($event)"></div>
```
```javascript
const next = (e)=>{ console.log(e) };
```

### Conditional evaluation (if="condition")
If an element contains an "if" attribute, then its value will be evaluated, and if the result is "false", then the entire element will be removed from the tree. This allows for simple if statements.

```html
<div if="title"
     class="gc-title">{{ title }}</div>

```
You can also use elseif and else 

```html
<div>
   <div if="condition1">
     ...
   </div>
   <div elseif="condition2">
     ...
   </div>
   <div else>
     ...
   </div>
</div>
```
### Looping (for="(step, index) in steps")
If an element contains a for attribute, then that element will be repeated in the final document once for each member of the array returned by the attribute value.

```html
<div for="step in steps">
  {{ step.title }}
</div>
```

You can also specify an alias for the index or object key

```html
<div for="(step, index) in steps"></div>
```
### Updates the element’s innerHTML with html attribute (html="{{title}}")
The html attribute inserts its value into the innerHTML 

```javascript
const title= '<div>Lorem ipsum</div>'
```
```
<div html="{{ title }}"></div>
```
It will be rendered to
```html
<div>
  <div>Lorem ipsum</div>
</div>
```

### Inserting variables containing DOM Element ({{document.createElement('div')}})
You can insert Dom element and NodeList

```javascript
const el = document.createElement('div');
el.classList.add('gc-title');
el.innerHTML = 'Lorem ipsum'
el.addEventListener('click', (e) => {
   console.log(e);
});
```

```html
<!--template-->
<div>{{ el }}</div>
```
It will be rendered to

```html
<div>
  <div class="gc-title">Lorem ipsum</div>
</div>
```

### Template tag (```<template>```)
Sometimes you need to use if or for attributes, but you don't want to display their html el, in which case you can use the ```<template>``` tag that won't display.

```html
<!--template-->
<div>
   <template if="title">
      {{ title }}
   </template>

   <template else>
      no title
   </template>
</div>
```
In case title is false, it will be rendered to

```html
<div>
    no title
</div>
```

## Templates
The plugin allows you to modify the following templates: 

