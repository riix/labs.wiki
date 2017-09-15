```javascript
/*
* https://davidwalsh.name/javascript-debounce-function.
* var myEfficientFn = debounce(function() {
* 	// All the taxing stuff you do
* }, 250);
* window.addEventListener('resize', myEfficientFn);
*/
$.debounce = function(_func, _wait, _immediate) {
    var _timeout;
    return function() {
        var _context = this,
            _args = arguments;
        var _later = function() {
            _timeout = null;
            if (!_immediate) _func.apply(_context, _args);
        };
        var callNow = _immediate && !_timeout;
        clearTimeout(_timeout);
        _timeout = setTimeout(_later, _wait);
        if (callNow) _func.apply(_context, _args);
    };
};
```

```javascript
$.throttle = (function() {
    var _timerThrottle;
    return function(_fn, _delay) {
        clearTimeout(_timerThrottle);
        _timerThrottle = setTimeout(_fn, _delay);
    };
}());
```

```javascript
function throttle(func, delay) {
    var timer = null;
    return function() {
        var context = this,
            args = arguments;
        if ( timer === null ) {
            timer = setTimeout(function() {
                func.apply(context, args);
                timer = null;
            }, delay);
        }
    };
}

$window.on('mousewheel', throttle(function(){
    console.log('wheel');
}, 150));
```