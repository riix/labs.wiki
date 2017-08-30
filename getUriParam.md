```javascript
// get uri parameter, var _page = getUriParam().page;
function getUriParam() {
    var _result = {},
        parts = window.location.href.replace(/[?&]+([^=&]+)=([^&]*)/gi, function(m, key, value) {
            _result[key] = value;
        });
    return _result;
};
```