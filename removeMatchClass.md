```javascript
// 엘리먼트의 특정 문자열을 포함하는 클래스는 제거
function removeMatchClass(_el, _str){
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
```