```
<script>
    var tour = [
        {
            element: '[data-id="id-1"]',
            title: 'Try & Buy',
            description: 'This licensing model is useful in case you want to distribute secure trial or demo version of your product. Trial licenses are granted for a short time and allow customers to try the product before buying it. Usually, production-level work is not allowed and some features may be limited or disabled in demo mode. The product is completely disabled after trial license has expired, unless full-featured license is granted.',
            buttons: [
                {
                    title: 'See more',
                    class: 'NL_button button_main NL_dark_btn NL_wide_btn',
                    onClick: function () {
                        console.log('button click');
                        window.location.href = 'http://nlic.io/nlTNB';
                    }
                }
            ]
        },
        {
            element: '[data-id="id-3"]',
            title: 'Pricing Table',
            description: '<strong>Price</strong> and package in minutes without having to re-code or re-engineer back-office systems.',
            buttons: [
                {
                    title: 'See more',
                    class: 'NL_button button_main NL_dark_btn NL_wide_btn',
                    onClick: function () {
                        window.location.href = 'http://nlic.io/nlPTB';
                    }
                }
            ]
        }
    ];

    var guideChimp = new GuideChimp(tour);

    setTimeout(function () {
        guideChimp.start();
    }, 500);

</script>

<style>
    .gc-tooltip {
        min-width: 600px;
        max-width: 750px;
    }
</style>
```