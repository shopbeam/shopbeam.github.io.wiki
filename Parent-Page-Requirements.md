Shopbeam's buying modal and cart/checkout modal must be able to achieve full screen capabilities. Therefore, the publication's parent page must give Shopbeam permission to do so. This can be achieved in a few ways.

### Script Tag Approach

Embed the following code anywhere on the parent page. Preferably, this will be embedded on the header, body, or footer of the site in which all pages share the same data. This is so that the cart can follow the user after adding an item (cross-page functionality). Shopbeam's goal is to become the Shopping cart for the web and to allow cross-site functionality, this is the only approach.

```html
<script class="shopbeam-script" type="text/javascript" src="https://www.shopbeam.com/js/widget.loader.js" async="true"></script>
```

### Friendly Iframe Approach

### Future Approach