```javascript
// call function
function callFunc(_func, _context, _args) {
    _func = (typeof _func == 'string') ? window[_func] : _func;
    if (typeof _func == 'function') {
        _context = (typeof _context == 'undefined') ? null : _context;
        _args = (_args === null) ? '' : _args;
        setTimeout(function() {
            try {
                _func.call(_context, _args);
            } catch (e) {
                console.log('callFunc', _func);
            }
        }, 1);
    } else {
        console.log('callFunc', _func);
        return false;
    }
}
```