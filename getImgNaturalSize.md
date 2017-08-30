```javascript
function getImgNaturalSize(_el){
    var $this = _el,
        $$this = $this.get(0),
        _src = $this.attr('src'),
        _result = {
            width: 0,
            height: 0
        };
    if ($$this.naturalWidth) {
        _result.width = $$this.naturalWidth;
        _result.height = $$this.naturalHeight;
    } else {
        var $$temp = new Image();
        $$temp.src = $$this.src;
        _result.width = $$temp.width;
        _result.height = $$temp.height;
    }
    return _result;
}
```