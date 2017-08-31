```javascript
$.extend({
    /*
    jquery easing
    https://gist.github.com/gre/1650294
    */
    easing: {
        linear: function(t) { return t; },
        easeInQuad: function(t) { return t * t; },
        easeOutQuad: function(t) { return t * (2 - t); },
        easeInOutQuad: function(t) { return (t < 0.5) ? 2 * t * t : -1 + (4 - 2 * t) * t; },
        easeInCubic: function(t) { return t * t * t; },
        easeOutCubic: function(t) { return (--t) * t * t + 1; },
        easeInOutCubic: function(t) { return (t < 0.5) ? 4 * t * t * t : (t - 1) * (2 * t - 2) * (2 * t - 2) + 1; },
        easeInQuart: function(t) { return t * t * t * t; },
        easeOutQuart: function(t) { return 1 - (--t) * t * t * t; },
        easeInOutQuart: function(t) { return (t < 0.5) ? 8 * t * t * t * t : 1 - 8 * (--t) * t * t * t; },
        easeInQuint: function(t) { return t * t * t * t * t; },
        easeOutQuint: function(t) { return 1 + (--t) * t * t * t * t; },
        easeInOutQuint: function(t) { return (t < 0.5) ? 16 * t * t * t * t * t : 1 + 16 * (--t) * t * t * t * t; },
        easeInElastic: function(t) { return (0.04 - 0.04 / t) * Math.sin(25 * t) + 1; },
        easeOutElastic: function(t) { return 0.04 * t / (--t) * Math.sin(25 * t); },
        easeInOutElastic: function(t) { return (t -= 0.5) < 0 ? (0.01 + 0.01 / t) * Math.sin(50 * t) : (0.02 - 0.01 / t) * Math.sin(50 * t) + 1; },
        def: 'easeOutQuad' // console.log('easing', $.easing.default);
    }
});
```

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