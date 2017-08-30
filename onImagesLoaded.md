```javascript
/*
* onImagesLoaded($('#foo img'), function(){
*     alert('done');
* }, 100);
*/
function onImagesLoaded(_el, _func, _args) {
    var _items = _el.filter('img'),
        _len = _items.length,
        _totalLen = 0,
        _timer = null,
        _blankImageSrc = 'data:image/gif;base64,R0lGODlhAQABAIAAAAAAAP///ywAAAAAAQABAAACAUwAOw==';
    _items.one('load.imgloaded', function() {
        _totalLen = --_len;
        if (_totalLen <= 0 && this.src !== _blankImageSrc) {
            _items.off('load.imgloaded');
            if ($.isFunction(_func)) {
                _timer = setTimeout(function() {
                    _func.call(null, _args);
                }, 1);
            }
        }
    });
    _items.each(function() {
        if (this.complete || this.complete === undefined) {
            var _src = this.src; // + '?time = ' + new Date().getTime();
            this.src = _blankImageSrc;
            this.src = _src;
        }
    });
    return this;
}
```