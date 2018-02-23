#Images

In css backgrounds, the height and width crop the image.

if `tick-cross.png` is 50 px high, then the following 
style will show only the TOP half. I thas a tick in the top 
and a cross in the bottom. The intention is to use the class
to show true and false.

    .true, .false {
        background: url("../images/tick-cross.png");
        height: 25px;
        width: 25px;}

Adding this would show the BOTTOM half for the class: false.

    .false {
        background-position: 0 -25px;}

# backgrounds
The following will set a background image to fill a block

    body {
        background: url('../images/hobart.jpg') no-repeat center center fixed;
        -webkit-background-size: cover;
        -moz-background-size: cover;
        -o-background-size: cover;
        background-size: cover;
        margin: 0;
        padding: 0;
        text-align: center;
        min-height: 100%;}

in this case the body will fill the window.