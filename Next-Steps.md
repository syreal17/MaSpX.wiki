# Technical Debt

This section is for items that do not increase the functionality of MaSpX but ensure that the code base remains maintainable and extensible.

* Handle all errors in masp.adb. Currently I handle them at the lowest level, which does have benefit. It's really just pros and cons. The pro of handling the errors in masp.adb is that the code is cleaner but it's really up to you.

* Develop automatic testing harness. This isn't technical debt per se, but it will save a lot of time in the long run to test the server with a single command line instruction instead of browsing a couple hosted websites. This is also discussed in the [Testing](https://github.com/syreal17/MaSpX/wiki/Testing) page.

* There's a couple functions, "Get_All_*_Tokens" that are copied and pasted from each other because they return different types. Really, these two functions should not return different types, but have different out parameters. This is just a better way to code.

# Server Features

These features don't relate to the http protocol but rather to server functionality. I don't list them all, but they are covered well in Wikipedia's [web server comparison page](https://en.wikipedia.org/wiki/Comparison_of_web_server_software).

* Configuration file. There may be some challenges with this one as SPARK needs to know the length of the web root string to verify properties of code but there may be a way around this.

# HTTP Features

These features relate to the server speaking http correctly and fully. A fuller list is found in the MaSpX Google folder in the document "Transition from 0.9 to 1.0" but I list the most critical features here with some explanation.

* Full parsing of a request. Right now, I just do Simple Request parsing per RFC 1945, which means I just parse the first line, which means I ignore all request headers. You'll probably have to create another "Get_All_*_Tokens" function and get tokens twice: once for each line and once again for each word in each line.

* POST method.

* If-Modified-Since header.