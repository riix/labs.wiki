```javascript
// get random
function getRandom(_min, _max) {
	return Math.random() * (_max - _min + 1) + _min;
}
```

```javascript
$.extend({
    getRandom: function(_min, _max){ // get random
        var _result = Math.random() * (_max - _min + 1) + _min;
        _result = parseInt(_result, 10);
        return _result;
    }
});
```