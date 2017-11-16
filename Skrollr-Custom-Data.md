[Skrollr](https://github.com/Prinzhorn/skrollr)

```html
<div class="js-skrollr grid" data-30-top-bottom="opacity: 0;" data-200-top-bottom="opacity: 1;" data--200-bottom-top="opacity: 1;" data--30-bottom-top="opacity: 0;">
```
or 

```javascript
var $window = $(window),
    $skrollrItems = $('.js-skrollr');

for (var i = 0; i < $skrollrItems.length; i++) {
    $this = $skrollrItems.eq(i);
    $this.attr('data-30-top-bottom', 'opacity: 0');
    $this.attr('data-200-top-bottom', 'opacity: 1');
    $this.attr('data--200-bottom-top', 'opacity: 1');
    $this.attr('data--30-bottom-top', 'opacity: 0');
}

$window.imagesLoaded(function(){
    setTimeout(function(){
        _skroller = skrollr.init({
            forceHeight: false,
            smoothScrolling: true,
            mobileDeceleration: 0.004,
            render: function(data) {
                // console.log('curTop', data.curTop);
            }
        });
    }, 800);
});
```