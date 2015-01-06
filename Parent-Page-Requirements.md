Shopbeam's buying modal and cart/checkout modal must be able to achieve full screen capabilities. Therefore, the publication's parent page must give Shopbeam permission to do so. This can be achieved in a few ways.

### Script Tag Approach

Embed the following code anywhere on the parent page. Preferably, this will be embedded on the header, body, or footer of the site in which all pages share the same data. This is so that the cart can follow the user after adding an item (cross-page functionality). Shopbeam's goal is to become the Shopping cart for the web and to allow cross-site functionality, this is the only approach.

```html
<script class="shopbeam-script" type="text/javascript" 
src="https://www.shopbeam.com/js/widget.loader.js" async="true"></script>
```

### Friendly Iframe Approach

Create an html document on your website with the following code. In my example, I used the following path - http://www.example.com/shopbeam/fif.html

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Shopbeam Friendly Iframe</title>
  <meta name="description" content="Shopbeam Friendly Iframe">
  <meta name="author" content="Shopbeam Friendly Iframe">
  <script type="text/javascript" src="https://www.shopbeam.com/js/friendly.iframe.loader.js"></script>
</head>
<body>
</body>
</html>
```

Then, within DFP's 3rd party creative section you'll need to include the following Friendly Iframe along with the creative code.

```html
<iframe width="0" scrolling="no" height="0" frameborder="0" seamless="seamless" src="http://www.example.com/shopbeam/fif.html">
```