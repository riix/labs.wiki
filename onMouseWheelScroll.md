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

function onMouseWheelScroll(_el, _func){
    var _throttleTimeout = null,
        _delta = 0,
        _actionThrottle = 0,
        _dir,
        _lastDir,
        args = arguments;
    var _core = function(e){
        e = e.originalEvent;
        clearTimeout(_throttleTimeout);
        _throttleTimeout = setTimeout(function(){
            _actionThrottle = 0;
            _delta = 0;
        }, 300);
        _delta += (e.wheelDelta || (e.deltaY + e.deltaX) * -1);
        if ( Math.abs(_delta) < 25 ) return false;
        _dir = (_delta > 0) ? 'prev' : 'next';
        _actionThrottle++;
        if ( _lastDir !== _dir ) { _actionThrottle = 0; }
        _lastDir = _dir;
        if ( _actionThrottle < 6 || _actionThrottle % 3 === 0 ) {
            _func.call(this, _dir, args);
        }
        _delta = 0;
    };
    _el.on('mousewheel', throttle(function(e){
        _core(e);
    }, 150));
}

onMouseWheelScroll($window, function(_dir){
    console.log(_dir);
});
```