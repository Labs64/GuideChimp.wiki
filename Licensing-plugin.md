![License](https://img.shields.io/badge/License-Commercial-yellow.svg)

_TODO_

Commercial GuideChimp plugins require a [valid customer account](https://www.labs64.com/guidechimp/#guidechimp-licensing) with the assigned plan and additional configuration, which will be used to validate the availability of particular GuideChimp functions or plugins for the given customer account.

### Installation

Please refer to the plugins' installation and configuration Wiki [page](https://github.com/Labs64/GuideChimp/wiki/Configure#plugins).

```html
<script src="https://cdn.jsdelivr.net/npm/guidechimp@3/dist/plugins/licensing.js">
```

### How To Use

Add Licensing plugin configuration before other commercial plugins and configure this by providing a valid `customer number`.
Your customer number can be found on the order confirmation page shown after the successful transaction.

Customer number format: `Ixxxxxxxx`

```javascript
GuideChimp.extend(guideChimpPluginLicensing, { id: "CUSTOMER-NUMBER" });
```

Please [contact us](https://www.labs64.com/contact/) in the case you cannot find your customer number by providing a valid email address used for plan acquisition.