# Shopbeam Integration Guide

Shopbeam adds eCommerce capabilities to any website. A page element such as an image or flash movie, once Shopbeam enabled, becomes the entry point to an on-site shopping experience with product detail views, a cart, and a checkout all accessible without leaving the page.

### The Shopbeam Widget

The Shopbeam 'widget' is the element that is embedded onto a hosting site's page or served over an ad network which the user can interact with to begin their on-site shopping experience. The Shopbeam widget can be either an html image made active with javascript or a flash swf. The instructions below are for creating and embedding a flash swf Shopbeam widget.

#### Doubleclick 

Double Click for Publishers Shopbeam Custom SWF Creative Instructions

1. Go to "Creatives" section
2. Click "Add creatives"
3. Select appropriate "Advertiser"
4. Select "Third party" type
5. Apply an appropriate "Name" to creative
6. Paste the following code into "Code snippet" area:

```html
  <script type="text/javascript">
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
  </script>
```
  > Characters in brackets [] require embed instance specific values, final values will have no brackets []. 

7. Select appropriate "Target ad unit size"
8. Click "Save"
9. Now you can preview Shopbeam Ad by selecting "Preview: New window"
10. Add appropriate "Line Items" to this creative to begin serving advertisement