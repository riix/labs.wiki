```javascript
$(function() {
    var t = navigator.userAgent,
        _isMobile = -1 != t.search(/iPhone/) || -1 != t.search(/iPad/) || -1 != t.search(/iPod/) || -1 != t.search(/Android/);
    $.ajax((_isMobile === true) ? {
        url: "/js/ui_mobial.js",
        dataType: "script",
        cache: false
    } : {
        url: "/js/ui_classic.js",
        dataType: "script",
        cache: false
    })
});
```