```javascript
// 클릭 이벤트 객체 반환
// var $this = getAnchor(e);
function getAnchor(e) {
    var $el = $(e.target),
        _tagName = $el[0].tagName.toLowerCase();
    $el = (_tagName != 'a' && _tagName != 'button') ? $el.closest('a') : $el;
    return $el;
}
```