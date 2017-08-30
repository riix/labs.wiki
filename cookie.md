```javascript
function getCookie(_name) { // setCookie('text');
    if (typeof $.cookie !== 'function') return false;
    var _val = $.cookie(_name);
    console.log('get cookie ' + _name + ' is ' + _val);
    return _val;
}

function setCookie(_name, _val) { // setCookie('text', true);
    if (typeof $.cookie !== 'function') return false;
    $.cookie(_name, _val, {
        expires: 7,
        path: '/'
    });
    console.log('set cookie ' + _name + ' is ' + _val);
}

function removeCookie(_name) { // removeCookie('text');
    if (typeof $.cookie !== 'function') return false;
    $.cookie(_name, {
        path: '/'
    });
    console.log('remove cookie ' + _name);
}
```