```javascript
/*
* imagesLoaded($('#foo img'), function(){
*     alert('done');
* }, 100);
*/
function imagesLoaded(_el, _callback, _delay) {
    var _items = _el.filter('img'),
        _len = _items.length,
        _totalLen = 0,
        _timer = null,
        _blankImageSrc = 'data:image/gif;base64,R0lGODlhAQABAIAAAAAAAP///ywAAAAAAQABAAACAUwAOw==';
    _delay = _delay || 0;
    _items.one('load.imgloaded', function() {
        _totalLen = --_len;
        if (_totalLen <= 0 && this.src !== _blankImageSrc) {
            _items.off('load.imgloaded');
            if ($.isFunction(_callback)) {
                _timer = setTimeout(function() {
                    _callback.call(_items, this);
                }, _delay);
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