Testing thus far has been manual. Running MaSp in a terminal and then mostly using "test-web-root" website and clicking the links with different browsers. Some things can't be tested with a browser, like a directory traversal attack:

`printf "GET /../README.md\r\n" | nc localhost 80`

For some reason, browsers automatically remove special file characters like ".." when making requests, so it must be done more manually with netcat. I recommend using cygwin to get programs like "printf" and "nc". For more complex requests, I would recommend [curl](https://curl.haxx.se/).

MaSpX is verified to work with Opera, Chrome and Edge (Explorer).

One of the things I didn't get to was making an automated test harness for MaSpX, basically the idea was for a shell script that automatically gets every page in "test-web-root" and checks it against the file found using the file system to make sure they are the same. Any errors in the web servers will ensure that the web get and file system query are different, throwing an error. It'd be nice to test the functionality of MaSpX by running a single script, instead of manually navigating to every link on a test website.