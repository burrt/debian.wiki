
## HTML

```html
<!DOCTYPE html>

<html> ... </html>
<head> <title> head only contains the title of the page
<body> ... contains everything else
<h1> <h2> ... headings
<p> paragraphs
<ul> unorded lists <ol> ordered
<li> list item
<a> href="url.com" <img> src"url.com"</> </a>
<br line break/> 
<!-- comment -->
<link href="/style.css ie. filename" type="text/css, ie. path" rel="stylesheet ie. relationship">
<div class="somegroupname one">
    <h1></h1>
    <p></p>
    ...
</div>
<div class="somegroupname two">
</div>

```


## CSS

```css
element {
        color: Blue;
        }
* {
    applying to all elements 
    color: rgba(12, 13, 14, 1);      // get color values from a color picker, 4th arg opacity
    color: #AABBCC;                  // or represent it in hex
    color: hsl(182, 20%, 50%, 0.5);  // hsl: hue, saturation, lightness, opacity : careful of browser support
    text-align: center;

    }
div.classname {
    font-family: Roboto, Helvetica, sans-serif;
    }
.somegroupname {
    font-weight: 100;
    letter-spacing: 2px;
    margin: 20px;
    text-transform: uppercase;
    }
.one {
    min-height: 100px;
    max-width: 200px;
    overflow: scroll;  // or hidden, useful when you overflow your boxes
    }

/* Box model shit */
.two {
    border-style: solid; //many options, default is hidden
    border-width: 2px; // or thin/medium/thick
    border-top-width: 1px; // or border-width: 1px 2px 3px 4px; clockwise
    border-radius: 10px; //curved borders
    visibility: hidden; // only hides the element, web page still renders the object
    display: none; // removes element from the web page. inline or inline-block like text wrapping
    padding: 1px;
    margin: 1px;
    box-sizing: border-box; // make padding and margins INSIDE the box 
    }
  
/* Positioning stuff */
div.header {
    position: relative; // moves relative from def pos
    position: absolute; // pin element to page but disappear when scrolled
    position: fixed; // for headers, you want it always visible when scrolling
    z-index: 100; // "forwardsness", like bring-to-front
    float: left; // element can move as far left/right of page
    }
  
/* Images and stuff */
.btn {
    background-image: url("blah");
    width: 100%;
    background-repeat: no-repeat; // good idea
    display: block; // make it a block element to center
    margin: 0px auto;
    position: top-center; 
    background-attachment: fixed; // the image doesn't move as you scroll
    background-size: cover; // basically fills it 
    background-image: -webkit-linear-gradient(#666CCC, #BC1324); // instead of images,  gradients
}
```

