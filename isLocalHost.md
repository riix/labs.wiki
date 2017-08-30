```javascript
// 개발 화면 (로컬에서 조회) 인지 반환
var isLocalHost = function() { 
    var _location = window.location,
        _result = (_location.origin == 'file://' || _location.hostname.match('192') || _location.port !== '') ? false : true;
    return _result;
};
var _isLocalHost = isLocalHost();
```