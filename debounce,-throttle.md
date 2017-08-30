```javascript
/*
* https://davidwalsh.name/javascript-debounce-function.
* var myEfficientFn = debounce(function() {
* 	// All the taxing stuff you do
* }, 250);
* window.addEventListener('resize', myEfficientFn);
*/
function debounce(_func, _wait, _immediate) {
    var timeout;
    return _function() {
        var _context = this,
            _args = arguments;
        var _later = _function() {
            timeout = null;
            if (!_immediate) _func.apply(_context, _args);
        };
        var callNow = _immediate && !timeout;
        clearTimeout(timeout);
        timeout = setTimeout(_later, _wait);
        if (callNow) _func.apply(_context, _args);
    };
};
```