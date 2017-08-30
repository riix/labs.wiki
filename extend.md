```javascript
// var _opts = _extend(_setting, _options);
var _setting = {
  name: 'john',
  age: 22
};
var _opts = {};
var _extend = function(a, b) {
	for (var key in b) {
		if (b.hasOwnProperty(key)) {
			a[key] = b[key];
		}
	}
	return a;
};
var _init = function(_options){
    _opts = _extend(_setting, _options);
    console.log(_opts);
};

_init({
  age: 123
});
```