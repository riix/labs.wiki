```javascript
/*
* https://davidwalsh.name/javascript-debounce-function.
* var myEfficientFn = debounce(function() {
* 	// All the taxing stuff you do
* }, 250);
* window.addEventListener('resize', myEfficientFn);
*/
var debounce = function(_func, wait, immediate) {
	var timeout;
	return _function() {
		var context = this,
			args = arguments;
		var later = _function() {
			timeout = null;
			if (!immediate) _func.apply(context, args);
		};
		var callNow = immediate && !timeout;
		clearTimeout(timeout);
		timeout = setTimeout(later, wait);
		if (callNow) _func.apply(context, args);
	};
};
```