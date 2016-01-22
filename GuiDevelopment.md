Gui Development
===============

The qaul.net GUI is a HTML GUI, that runs in a `WebView`. The GUI uses the 
[jQuery Mobile](http://jquerymobile.com/) framework. 

All GUI files are located in the directory 
[www](https://github.com/WachterJud/qaul.net/blob/qaul-ng/www). 
The whole GUI is all in a single web page: 
[www/qaul.html](https://github.com/WachterJud/qaul.net/blob/qaul-ng/www/qaul.html).
To test and develop the GUI it is good practice to copy all files from the www directory
to your local web directory. To populate it one should copy the test files from 
[testing/www_GUI-test_static](https://github.com/WachterJud/qaul.net_legacy/tree/master/testing/www_GUI-test_static) 
into the same directory.

    cp GUI/www /PathToYourLocalWebDirectory
    cp GUI/www_GUI-test_static /PathToYourLocalWebDirectory

Now invoke the page `qaul.html` in your web browser. 
