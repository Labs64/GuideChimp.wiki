![License](https://img.shields.io/badge/License-Commercial-yellow.svg)

Remove _"Made with GuideChimp"_ attribution.

### Use Cases

- Remove GuideChimp attribution for the white-label [commercial](https://www.labs64.com/guidechimp/#guidechimp-licensing) use

### Installation

Please refer to the plugins' installation and configuration Wiki [page](https://github.com/Labs64/GuideChimp/wiki/Configure#plugins).

**Note:**
Commercial GuideChimp plugins require a [valid customer account](https://www.labs64.com/guidechimp/#guidechimp-licensing) with the assigned plan and [additional configuration](https://github.com/Labs64/GuideChimp/wiki/Licensing-plugin), which will be used to validate the availability of particular GuideChimp functions or plugins for the given customer account.

### How To Use

```javascript
import GuideChimp from 'guidechimp';
import removeAttribution from 'guidechimp/dist/plugins/removeAttribution';

GuideChimp.extend(removeAttribution);
```
