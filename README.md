# HTTP server in C

A small web server written in C, with no extra libraries. It accepts HTTP
requests and sends files from the `www` folder. I built it as a hobby project
to learn how the web works under the hood.

## Features

- sends HTML, CSS, PNG and JPG files with the correct `Content-Type`
- serves `www/index.html` for `/`
- returns `404` if the file does not exist
- rejects paths that contain `..`

## Running it

You need Linux and `gcc`.

```bash
gcc -Wall -Wextra -o server server.c && ./server
```

Then open `http://localhost:8080`.

## What I learned

**The path of a request.** `accept` accepts the client, `read` reads the
request, and `sscanf` extracts the method and path from it. `snprintf` builds
the file name, `stat` checks that it exists, and `open` opens it. `write` sends
the headers, then the content, and finally `close` closes the file and the
connection to the client.

**IP address and port.** An IP address is like a building, and a port is like
an apartment number: it says which program on the computer the data is for.

**TCP and HTTP.** TCP is the courier that delivers data in order. HTTP is the
language the browser and server speak. An empty line marks the end of the
headers.

**Two sockets.** `server` only waits for new clients and stays open. For each
client, `accept` creates a new socket, which carries the conversation.

**File descriptors.** These are numbers, like locker numbers, that a program
uses to access files and network connections. Numbers 0, 1 and 2 are stdin,
stdout and stderr. Without `close`, the numbers stay taken and eventually run
out.

**Strings and buffers.** A string ends with `'\0'`, so `"POST"` takes up 5
bytes. A buffer has a fixed size, and writing past it is a buffer overflow.

**Errors and security.** If a file does not exist, the server returns `404` and
keeps running. Without the check for `..`, someone could climb up through the
folders and read files outside `www`.

## What I changed from the tutorial

- added a check for `..` in the path
- fixed the `Content-Type` for images

## Limitations

- handles one client at a time
- no HTTPS
- does not check whether `write` sent all the data
- made for learning, not for real-world use

## Source

This project is based on the tutorial
[The Funeral of Express.js | HTTP Server in C](https://www.youtube.com/watch?v=RwSv24LpRJ0)
by tony. I learned and corrected the concepts with the help of an AI assistant
(Claude).
