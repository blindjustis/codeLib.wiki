# Jade tempalate engine.
The Jade template engine produces html.

## static content
The format of a jade template assumes that the element to be created is a div unless told otherwise

so (\ for markdown escape)

\#main                      =>                  <div id="main">

.content                    =>                  <div class="content">

Jade is indent structured like python so

``` jade
#main
    .content
```

becomes

``` html
<div id="main">
    <div class="content">
    </div>
</div>
```

Other tags are expressed by name:

``` jade
#main
    .content
        p.first this is the first paragraph
```

becomes

``` html
<div id="main">
    <div class="content">
        <p class="first">this is the first paragraph</p>
    </div>
</div>
```