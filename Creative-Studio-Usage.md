## Flite

1. In your Flite dashboard add a new "HTML5 Ad" item.

  ![create new html5 ad](http://shopbeam.github.io/examples/img/flite-create-new-html5.png)

2. Set Width and Height the same as in your flash project.

  ![set the size](http://shopbeam.github.io/examples/img/flite-set-size.png)

3. Add a WebView component in the body, set the same width and height if it were necessary.

  ![use WebView component](http://shopbeam.github.io/examples/img/flite-webview.png)

4. Paste this code into the WebView Javascript text area:
  
  ```js
  !function() {
    function setParam(obj, name, value) {
        var prm = document.createElement('param');
        prm.setAttribute('name', name);
        prm.setAttribute('value', value);
        obj.appendChild(prm);
    }
  
    var swf = document.createElement('object');
    swf.setAttribute('type', 'application/x-shockwave-flash');
    swf.setAttribute('data', '[[swf-file-url.swf]]');
    swf.setAttribute('id', 'shopbeam-widget-swf-unbootstrapped-[[UUID]]');
    swf.setAttribute('width', '[[400]]');
    swf.setAttribute('height', '[[250]]');
    setParam(swf, 'movie', '[[swf-file-url.swf]]');
    setParam(swf, 'FlashVars', 'widgetUuid=[[UUID]]');
    setParam(swf, 'allowscriptaccess', 'always');
    document.body.appendChild(swf);
  
    var js = document.createElement('script');
    js.setAttribute('type', 'text/javascript');
    js.setAttribute('class', 'shopbeam-script');
    js.setAttribute('src', 'https://www.shopbeam.com/js/widget.loader.js');
    document.getElementsByTagName('head')[0].appendChild(js);
  }();
  ```
  > Characters in brackets [[X]] require embed instance specific values, final values will have no brackets. 

5. Save and Publish

  ![paste js code and save](http://shopbeam.github.io/examples/img/flite-webview-js-save.png)

6. Click on TRAFFIC on the top of the page, then click on Placements, click on Make New, and then Generate Tags.

  ![placement section](http://shopbeam.github.io/examples/img/flite-placement.png)

7. Copy the tags code, and paste it in the Ad Server of your choice.

  ![copy the tags code](http://shopbeam.github.io/examples/img/flite-placement-tag.png)

You can find a working example here <http://demo.shopbeam.com/examples/flite-javascript-only.html>