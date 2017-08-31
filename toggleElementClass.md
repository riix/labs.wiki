```javascript
$.extend({
    /*
    $.toggleElementClass($target);
    $.toggleElementClass($target, 'in', 'out');
    $(document).on('click', '.js-toggle-el', function(e){
        var $this = $(e.target);
        $this = ($this.is('a')) ? $this : $this.closest('a');
        var $target = $($this.attr('href'));
        $.toggleElementClass($target);
    });
    */
    toggleElementClass: function(_el, _class, _classReverse){
        _class = _class || 'in';
        _classReverse = _classReverse || 'out';
        _el.toggleClass(_class);
        _el.toggleClass(_classReverse, (!_el.hasClass(_class)));
    }
});
```