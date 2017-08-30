```javascript
// call function
function callFunc(_callback, _el, _param) {
    _callback = (typeof _callback == 'string') ? window[_callback] : _callback;
    if (typeof _callback == 'function') {
        _el = (typeof _el == 'undefined') ? null : _el;
        _param = (_param === null) ? '' : _param;
        setTimeout(function() {
            try {
                _callback.call(_el, _param);
            } catch (e) {
                console.log('callFunc', _callback);
            }
        }, 1);
    } else {
        console.log('callFunc', _callback);
        return false;
    }
}
```