# Bootstrap Basics

Note teh fonts need to be deployed in the directory `../fonts` relative to the location of the 
bootstrap css file.

## CSS

Basic Structure for landing page

```html
<div class="container">
    <header class="page-header">
        <ul class="nav nav-pills">
            <li class="active"><a href="#">Home</a></li>
            <li><a href="#">About Toko</a></li>
            <li><a href="#">Mint Labs</a></li>
        </ul>
        <h3>Toko</h3>
    </header>

    <div class="jumbotron">
        <h1>Self Destructing Message App</h1>
        <p>Learn how to build iPhone and iPad books from my book!</p>
        <p><a href="#">Download the app!</a></p>
    </div>

    <div class="row">
        <div class="col-sm-6">
            <h3>learn how to make this app</h3>
            <p>We will create an app that will allow users to send photo or video messages to other users
            that will be deleted once viewed.</p>
            <div class="row">
                <div class="col-sm-6"><img class="img-responsive" src="images/4235642-desktop-wallpaper.jpg"></div>
                <div class="col-sm-6">Buy may book at <a href="#">Amazon.com</a></div>
            </div>
        </div>
        <div class="col-sm-6">
            <h3>About the book</h3>
            <p>The book provides an extensive library of training exercises that will give you a wide range
            of in-demand technology skills that will help you create iOS apps.</p>
        </div>
    </div>

    <div>
        <p>&copy; 2013 Toko - Mint Labs</p>
    </div>
</div>
</body>
</html>
```