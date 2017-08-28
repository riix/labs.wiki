```javascript
/*
if (isInview($el, { top: 0.1, bottom: 0.1 }) === true) {
    // do
}
*/
var isInview = function(_el, _opts) {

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

    var _getPercent = function(_int, _percent){ // 퍼센트 처리, _getPercent(100, 0.5);
        var _result = Math.floor(_int * _percent);
        return _result;
    };

    var _marginTop = _getPercent(_windowHeight, _setting.top), // 상단 여백 구하기
        _marginBottom = _getPercent(_windowHeight, _setting.bottom); // 하단 여백 구하기

    var _isInviewElementTop = ((_scrollBottom - _marginBottom) >= _elementTop), // 스크롤 하단에 객체 상단이 들어왔는지
        _isInviewElementBottom = ((_scrollTop + _marginTop) <= _elementBottom); // 스크롤 상단에 객체 하단이 벗어나지 않았는지

    var _result = false;

    if (_isInviewElementTop === true && _isInviewElementBottom === true) {
        _result = true;
    }

    return _result;

};
```