```javascript
function getUniqId(_prefix) {
    var _result = (_prefix || 'id') + (new Date().getTime()) + "RAND" + (Math.ceil(Math.random() * 100000));
    return _result;
}
```