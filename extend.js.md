```javascript
var $document = $document || $(document);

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
    },
    /*
    call function
    */
    callFunc: function(_func, _context, _args) {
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
    },
    /*
    detect is local host
    var _isLocalHost = $.isLocalHost();
    */
    isLocalHost: function() {
        var _location = window.location,
            _result = (_location.origin == 'file://' || _location.hostname.match('192') || _location.port !== '') ? false : true;
        return _result;
    },
    /*
    detect is inview
    if ($.isInview($el, { top: 0.1, bottom: 0.1 }) === true) {
        // do
    }
    */
    isInview: function(_el, _opts) {

        var _setting = $.extend({
            top: 0, // 상단 마진, 윈도우 크기에서 몇 퍼센트 (0.25);
            bottom: 0 // 하단 마진, 윈도우 크기에서 몇 퍼센트 (0.25);
        }, _opts);

        var $el = _el,
            $window = $window || $(window),
            _windowHeight = window.innerHeight || document.documentElement.clientHeight || document.body.clientHeight, // 윈도우 크기
            _scrollTop = document.documentElement.scrollTop || document.body.scrollTop, // 스크롤 탑
            _scrollBottom = _scrollTop + _windowHeight,
            _elOffset = $el.offset(),
            _elementTop = _elOffset.top, // 객체 상단 위치
            _elementBottom = _elOffset.top + $el.height(); // 객체 하단 위치

        var _result = false;

        var _getPercent = function(_int, _percent) { // 퍼센트 처리, _getPercent(100, 0.5);
            var _result = Math.floor(_int * _percent);
            return _result;
        };

        var _marginTop = _getPercent(_windowHeight, _setting.top), // 상단 여백 구하기
            _marginBottom = _getPercent(_windowHeight, _setting.bottom); // 하단 여백 구하기

        var _isInviewElementTop = ((_scrollBottom - _marginBottom) >= _elementTop), // 스크롤 하단에 객체 상단이 들어왔는지
            _isInviewElementBottom = ((_scrollTop + _marginTop) <= _elementBottom); // 스크롤 상단에 객체 하단이 벗어나지 않았는지

        if (_isInviewElementTop === true && _isInviewElementBottom === true) {
            _result = true;
        }

        return _result;
    },
    /*
    get random value
    */
    getRandom: function(_min, _max) {
        var _result = Math.random() * (_max - _min + 1) + _min;
        _result = parseInt(_result, 10);
        return _result;
    },
    /*
    get random value in array scope
    var _color = [1, 2, 3, 4];
    var _timestamp = '?rand=' + $.getRandomInArray(_color);
    */
    getRandomInArray: function(_arr) {
        var _result = ['blue', 'red', 'green', 'orange', 'pink'];
        _result = (typeof _arr === 'object') ? _arr : _result;
        _result = _result[Math.floor(Math.random() * _result.length)];
        return _result;
    },
    /*
    get unique id
    var _timestamp = $.getUniqId();
    */
    getUniqId: function(_prefix) {
        var _result = (_prefix || 'id') + (new Date().getTime()) + "RAND" + (Math.ceil(Math.random() * 100000));
        return _result;
    },
    /*
    get uri parameter
    var _page = $.getUriParam().page;
    */
    getUriParam: function() {
        var _result = {},
            parts = window.location.href.replace(/[?&]+([^=&]+)=([^&]*)/gi, function(m, key, value) {
                _result[key] = value;
            });
        return _result;
    },
    /*
    get anchor elements
    var $this = $.getAnchor($(e.target));
    */
    getAnchor: function(e) {
        var $el = $(e.target),
            _tagName = $el[0].tagName.toLowerCase();
        $el = (_tagName != 'a' && _tagName != 'button') ? $el.closest('a') : $el;
        return $el;
    },
    /*
    open modal popup
    */
    openPopup:  function(_href, _width, _height, _scroll) {
        if (!_scroll) _scroll = 'no';
        var _left = parseInt((screen.width - _width) / 2, 10),
            _top = parseInt((screen.height - _height) / 2, 10) - 100;
        var _name = 'popup' + _left;
        _window = window.open(_href, _name, 'top=' + _top + ', left=' + _left + ', width=' + _width + ', height=' + _height + ', scrollbars=' + _scroll + ', toolbar=no, menubar=no, location=no, resizable=false, status=yes');
    },
    /*
    $.onImagesLoaded($('#foo img'), function(){
        console.log('imagesloaded');
    }, 100);
    */
    onImagesLoaded: function(_el, _func, _args) {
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
                        console.log('$.onImagesLoaded', 'imagesloaded');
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
    },
    /*
    $.toggleElementClass($target);
    $.toggleElementClass($target, 'in', 'out');
    $(document).on('click', '.js-toggle-el', function(e){
        var $this = $(e.target);
        $this = ($this.is('a')) ? $this : $this.closest('a');
        var $target = $($this.attr('href'));
        $.toggleElementClass($target);
    });
    */
    toggleElementClass: function(_el, _class, _classReverse){
        _class = _class || 'in';
        _classReverse = _classReverse || 'out';
        _el.toggleClass(_class);
        _el.toggleClass(_classReverse, (!_el.hasClass(_class)));
    },
    removeMatchClass: function(_el, _str){ // 엘리먼트의 특정 문자열을 포함한 클래스는 제거
        var _class = _el.attr('class');
        if (_class === undefined) return false;
        _class = _class.split(' ');
        _el.removeClass();
        for (var i = 0; i < _class.length; i++) {
            if (!_class[i].match(_str)){
                _el.addClass(_class[i]);
            }
        }
    }
});

/*
* https://davidwalsh.name/javascript-debounce-function.
* var myEfficientFn = debounce(function() {
*     // All the taxing stuff you do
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

/*
open modal popup
<a href="http://google.com" class="js-popup" data-size="800x600"><span></span></a>
*/
function onClickPopup(e){
    e.preventDefault();
    var $this = $(this);
    if ($this.data('isClicked') === true && $this.data('size') === undefined) return false;
    var _href = ($this.attr('href') !== undefined) ? $this.attr('href') : 'http://google.com',
        _scroll = ($this.data('scroll') === true) ? 'yes' : 'no',
        _size = $this.data('size').split('x');
    $this.data('isClicked', true);
    $.openPopup(_href, _size[0], _size[1], _scroll);
    setTimeout(function() {
        $this.removeData('isClicked');
    }, 1000);
}

$document.on('click', '.js-popup', function(e) {
    onClickPopup(e);
});
```