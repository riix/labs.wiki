### HTML5 Boilerplate

```html
<!DOCTYPE html><html lang="ko" class="no-js suit-classic lang-ko">
<head>
<meta charset="utf-8" />
<meta http-equiv="X-UA-Compatible" content="IE=edge" />
<meta http-equiv="content-language" content="kr" />
<meta http-equiv="imagetoolbar" content="no" />
<meta name="viewport" content="width=device-width, user-scalable=no" />
<meta name="title" content="Sample" />
<title>Sample</title>
<script>document.documentElement.className = document.documentElement.className.replace(/\bno-js\b/,'js');</script>
<link rel="stylesheet/less" type="text/css" href="less/style.less">
<script src="https://cdnjs.cloudflare.com/ajax/libs/less.js/2.7.2/less.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/modernizr/2.8.3/modernizr.min.js"></script>
<!--[if (gte IE 6)&(lte IE 8)]>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/1.12.4/jquery.min.js"></script>
<![endif]-->
<!--[if (gt IE 8)|!(IE)]> <!--> <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/2.2.4/jquery.min.js"></script> <!--<![endif]-->
<script>window.jQuery || document.write('<script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/1.12.4/jquery.min.js"><\/script>')</script>
<style type="text/css">
</style>
<script>
<!--
window.params = (typeof window.params !== 'undefined') ? window.params : [];
window.params.nav = [-1, -1, -1];
-->
</script>
</head>
<body class="page-default"><!-- body class : 중요 -->
<script>
$(function(){
    var $window = $window || $(window),
        $document = $document || $(document);
});
</script>
</body>
</html>
```

### LESS CDN
```html
<link rel="stylesheet/less" type="text/css" href="less/style.less">
<script src="https://cdnjs.cloudflare.com/ajax/libs/less.js/2.7.2/less.js"></script>
```

### CDN
- jQuery 3.2.1 - https://cdnjs.cloudflare.com/ajax/libs/jquery/3.2.1/jquery.min.js
- jQuery 3.2.1 slim - https://cdnjs.cloudflare.com/ajax/libs/jquery/3.2.1/jquery.slim.min.js
- jQuery 2.2.4 - https://cdnjs.cloudflare.com/ajax/libs/jquery/2.2.4/jquery.min.js