**Table of Contents**

* [Using from a CDN](#1-using-from-a-cdn)
* [Install as Node.js/npm Module](#2-install-as-nodejsnpm-module)
* [Install as ES6 Module](#3-install-as-es6-module)
* [Manual Installation](#4-manual-installation)

[[_TOC_]]

***

In order to use GuideChimp, you must include the compiled and minified JavaScript file in your project. There are multiple options for including these pre-compiled files, also known as a distribution, in your website or application.


## 1) Using from a CDN

- jsDelivr - https://www.jsdelivr.com/package/npm/guidechimp


## 2) Install as Node.js/npm Module

GuideChimp is available on [npmjs](https://www.npmjs.com/package/guidechimp). Add the following to your `package.json` file and then run `npm install`:
```json
"dependencies": {
    "guidechimp": "x.y.z"
}
```

or execute the following command in your Node.js environment:

```bash
$ npm install guidechimp
```

## 3) Install as ES6 Module

If you are using ES6 modules, import the library and CSS file:

```javascript
import GuideChimp from 'guidechimp';
import 'guidechimp/dist/guidechimp.min.css';
```

## 4) Manual Installation

We strongly recommend that you use either a CDN or a package manager like npm. This will make it easier for you to deploy your project in different environments, and easily update GuideChimp when new versions are released. Nonetheless, if you prefer to integrate GuideChimp into your project manually, you can [download the release of your choice](https://github.com/Labs64/guidechimp/releases) from GitHub and copy the files from the `dist` directory into your project.

Include the compiled files in your HTML page:
```html
<script src="guidechimp/dist/guidechimp.min.js"></script>
<link rel="stylesheet" href="guidechimp/dist/guidechimp.min.css">
```
GuideChimp styles can be imported directly in your CSS files:
```css
@import url('guidechimp/dist/guidechimp.min.css');
```