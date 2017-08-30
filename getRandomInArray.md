```javascript
/**
 * 배열에서 랜덤 값 추출하기
 * var _color = [1, 2, 3, 4];
 * var _timestamp = '?rand=' + getRandomInArray(_color);
 */
function getRandomInArray(_arr) {
    var _result = ['blue', 'red', 'green', 'orange', 'pink'];
    _result = (typeof _arr === 'object') ? _arr : _result;
    _result = _result[Math.floor(Math.random() * _result.length)];
    return _result;
}
```