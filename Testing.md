# Overview

Testing thus far has been manual. Running MaSpX in a terminal and then mostly using "test-web-root" website and clicking the links with different browsers. Some things can't be tested with a browser, like a directory traversal attack:

`printf "GET /../README.md\r\n" | nc localhost 80`

For some reason, browsers automatically remove special file characters like ".." when making requests, so it must be done more manually with netcat. I recommend using cygwin to get programs like "printf" and "nc". For more complex requests, I would recommend [curl](https://curl.haxx.se/).

MaSpX is verified to work with Opera, Chrome and Edge (Explorer).

One of the things I didn't get to was making an automated test harness for MaSpX, basically the idea was for a shell script that automatically gets every page in "test-web-root" and checks it against the file found using the file system to make sure they are the same. Any errors in the web servers will ensure that the web get and file system query are different, throwing an error. It'd be nice to test the functionality of MaSpX by running a single script, instead of manually navigating to every link on a test website.

# Running MaSpX

Running MaSpX is as simple as invoking the program in a terminal window with no options (MaSpX currently supports no options). I typically use PowerShell since it's easy to call up in Windows Explorer. Here's what it should look like when you start MaSpX from commit [a8aae817](https://github.com/syreal17/MaSpX/commit/a8aae817f35a7eea7f2673e6549728ee23e6824d)

![scrn](https://embracingeternity.files.wordpress.com/2018/05/startingmaspx.png "Starting Up MaSpX")

The typical messages for a client accessing the default page of the "test-web-root" website is as follows:

![scrn](https://embracingeternity.files.wordpress.com/2018/05/typicalmsgsforcxn.png "Typical Messages")

The server first echos the raw request and any carriage return and line feeds character. The second echo does not include these special characters. The "Filename:" line shows internally what the server has interpreted the target of the request to be. The only other line is "Not Standard,Printable" which indicates when the file reading operation of the server has encountered a byte in the requested file that falls outside of standard ASCII ranging, indicating a binary file. This is important for determining what the type of the file is sans use of the extension for binary data (though if it is a text-based file, then the extension is used to determine the type).