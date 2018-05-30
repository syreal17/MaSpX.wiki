Testing thus far has been manual. Running MaSp in a terminal and then mostly using "test-web-root" website and clicking the links with different browsers. Some things can't be tested with a browser, like a directory traversal attack:

`printf "GET /../README.md\r\n" | nc localhost 80`

For some reason, browsers automatically remove special file characters like ".." when making requests, so it must be done more manually with netcat. I recommend using cygwin to get programs like "printf" and "nc". For more complex requests, I would recommend [curl](https://curl.haxx.se/).

MaSpX is verified to work with Opera, Chrome and Edge (Explorer).