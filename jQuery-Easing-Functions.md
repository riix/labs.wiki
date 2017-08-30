```javascript
// Extend jQuery Easing Function
$.extend($.easing, {
    def: 'easeOutQuad', // alert($.easing.default);
    swing: function(x, t, b, c, d) {
        return $.easing[$.easing.def](x, t, b, c, d);
    },
    easeInQuad: function(x, t, b, c, d) {
        return c * (t /= d) * t + b;
    },
    easeOutQuad: function(x, t, b, c, d) {
        return -c * (t /= d) * (t - 2) + b;
    },
    easeInOutQuad: function(x, t, b, c, d) {
        if ((t /= d / 2) < 1) return c / 2 * t * t + b;
        return -c / 2 * ((--t) * (t - 2) - 1) + b;
    }
});
```

```javascript
var _extendjQAnimationEasing = (function() {

    var easingNames = {};

    $.each(["Quad", "Cubic", "Quart", "Quint", "Expo"], function(i, name) {
        easingNames[name] = function(p) {
            return Math.pow(p, i + 2);
        };
    });

    $.each(easingNames, function(name, easeIn) {
        $.easing["easeInOut" + name] = function(p) {
            return p < 0.5 ? easeIn(p * 2) / 2 : 1 - easeIn(p * -2 + 2) / 2;
        };
    });

    $.easing.def = 'easeInOutQuad';

}());
```