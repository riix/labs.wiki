```javascript
var _timerPopup = null;

function openPopup(_href, _width, _height, _scroll) {
    if (!_scroll) _scroll = 'no';
    var _left = parseInt((screen.width - _width) / 2, 10),
        _top = parseInt((screen.height - _height) / 2, 10) - 100;
    var _name = 'popup' + _left;
    _window = window.open(_href, _name, 'top=' + _top + ', left=' + _left + ', width=' + _width + ', height=' + _height + ', scrollbars=' + _scroll + ', toolbar=no, menubar=no, location=no, resizable=false, status=yes');
}

var _onClickPopup = function(e){
    e.preventDefault();
    var $this = $(this);
    if ($this.data('isClicked') === true && $this.data('size') === undefined) return false;
    var _href = ($this.attr('href') !== undefined) ? $this.attr('href') : 'http://google.com';
    var _scroll = ($this.data('scroll') === true) ? 'yes' : 'no';
    var _size = $this.data('size').split('x'),
        _width = _size[0],
        _height = _size[1];
    $this.data('isClicked', true);
    _openPopup(_href, _width, _height, _scroll);
    _timerPopup = setTimeout(function() {
        $this.removeData('isClicked');
    }, 1000);
};

$document.on('click', '.js-popup', function(e) {
    _onClickPopup(e);
});
```