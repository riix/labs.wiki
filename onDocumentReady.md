```javascript
function onDocumentReady(_func) { // handler
    if (document.readyState != 'loading') {
        _func();
    } else {
        document.addEventListener('DOMContentLoaded', _func);
    }
}
```