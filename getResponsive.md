```javascript
(function($){

    'use strict'

    function getResponsive(){ // get responsive mode
        var _html = '<div class="md-detector"><span id="detectorSm" class="detector-sm">&nbsp;</span>';
        $('body').append(_html);
        var $detectorSm = $('#detectorSm'),
            _isDetected = false,
            _prevMode = null,
            _isSm = true, // 초기,
            _isOldIE = window.params.is.oldIE || false;
        var _core = function(){
            if (_isDetected !== true){
                $detectorSm = ($detectorSm.length) ? $detectorSm : $('#detectorSm');
                _isDetected = true;
            }
            if (_isOldIE === true) {
                _isSm = false;
                $html.toggleClass('is-sm', _isSm);
                $html.toggleClass('is-lg', !_isSm);
            } else { // for old ie
                if (_prevMode === null) {
                    _prevMode = (_isSm === true) ? true : false;
                }
                _prevMode = _isSm;
                _isSm = ($detectorSm.is(':visible')) ? true : false;
                if (_prevMode !== _isSm) {
                    $html.toggleClass('is-sm', _isSm);
                    $html.toggleClass('is-lg', !_isSm);
                    console.log('responsiv isSm', _isSm);
                }
            }
        }
        $window.on('resize', function(){
            _core();
        });
        _core();
    };
    getResponsive();

})(window.jQuery);
```