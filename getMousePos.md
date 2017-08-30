```javascript
/*
http://www.quirksmode.org/js/events_properties.html#position
*/
var getMousePos = function(e) {
	var _event = e,
		posx = 0,
		posy = 0;
	if (!e) {
		_event = window.event;
	}
	if (_event.pageX || _event.pageY) {
		posx = _event.pageX;
		posy = _event.pageY;
	} else if (_event.clientX || _event.clientY) {
		posx = _event.clientX + document.body.scrollLeft + document.documentElement.scrollLeft;
		posy = _event.clientY + document.body.scrollTop + document.documentElement.scrollTop;
	}
	return {
		x: posx,
		y: posy
	}
};
```