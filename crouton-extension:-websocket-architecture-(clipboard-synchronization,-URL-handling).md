crouton's clipboard synchronization architecture consists of the following components:
 - extension: A Chromium extension that connects to a localhost websocket server (port 30001).
   - If the server does not respond, it retries every 5 seconds.
   - Once connected, it checks the server version, then listens for incoming commands.
 - crouton-websocket: A websocket server (one process only, no matter how many instances of crouton are running).
   - Accepts connections from extension. It technically supports multiple connection, but only the last connected client gets data.
   - Reads data from a FIFO input pipe (`/tmp/crouton-websocket-in`), and forwards requests to the extension. Sends back data on a FIFO output pipe (`/tmp/crouton-websocket-out`).
 - croutonclip (again, one process only): A script that monitors for VT change (x11), or active window change (xephyr), and copies around the clipboard data using either `xclip` or crouton-websocket FIFOs. Its design must be guaranteed to be safe, so that rapid X server rotations are processed in sequence.

### Websocket protocol
 - Version check: Extension sends `V`, crouton-websocket replies with `V0`.
 - Write (or paste to Chromium): crouton-websocket sends `W<payload>`, extension replies with `WOK`.
 - Read (or copy from Chromium): crouton-websocket sends `R`, extension replies with `R<payload>`

The websocket protocol is frame-based, so the payload is guaranteed to be transmitted atomically: no incomplete reads/writes. There is no maximum frame length (up to 2**63 bytes...).

### FIFO protocol
 - Write (or paste to Chromium): croutonclip writes `W<payload>` to FIFO input. crouton-websocket replies with `WOK` on FIFO output.
 - Read (or copy from Chromium): croutonclip writes `R` to FIFO input, crouton-websocket replies with `R<payload>` on FIFO output.
 - crouton-websocket replies `E<error message>` in case of error (extension not connected, etc.).

FIFOs are a bit trickier to handle, as atomicity is only guaranteed for packets up to 4096 bytes (`PIPE_BUF` value on Linux, see `man 7 pipe`), and multiple writes may still appear as a single command (e.g. if croutonclip write `Wa` then `Wb`, and the server is busy at the time the first command arrives, it may erroneously read `WaWb`). One could include the packet size after the `W`, but that would increase croutonclip's complexity (remember: it's shell...).

To circumvent this problem, croutonclip must behave as follows:
 - Write data to the FIFO input pipe
 - Read ack/data from the FIFO output pipe.

We also need to make sure that only one process communicates with the server at a time: this can be done by `flock`ing a lock, but it is currently unnecessary as there is only one instance of croutonclip.

On the server side, the FIFO input pipe is in blocking mode: `read` only returns 0 upon EOF (croutonclip is done writing). Ack/data is then written to the output pipe. To prevent from blocking forever if croutonclip does not read the pipe, the server only tries to write the data for 3 seconds. croutonclip should also probably timeout.

### Other notes
 - We could use TCP sockets instead of FIFOs to communicate between the server and croutonclip, but sockets are less shell-friendly, and netcat is inconsistent (there are 2 versions that behave significantly differently).
 - crouton-websocket could synchronize Chromium's clipboard with the X clipboard running on Chromium OS X server (display :0), and then let `croutonclip` consider `:0` as a normal display. However the code to do so is not simple (have a look at [`xclip` source code](http://sourceforge.net/p/xclip/code/84/tree/trunk/xclib.c)): better to rely on `xclip`. Also, having a pipe allows for other commands such as opening a new tab in Chromium OS, etc.
 - There is no "pollution" of crouton with GPL'ed code. libwebsockets (LGPL to start with) explicitely allows for static linking of the library, even with proprietary software.
 - We do not rely on `ratpoison` event handler: I do not think it guarantees that we do not miss any display during fast switching (and we need another way for `METHOD=x11` anyway).

### TODO
 - Implement URL handling.
 - Do not override buffer if data is the same (to preserve formatting if rich text is being pasted)
 - crouton-vtmonitor should be able to use `VT_WAITEVENT` to avoid spawning 63 threads...
 - First clipboard is lost (we need to wait for the extension to connect)
 - Push notifications to get the extension to connect more quickly, without polling? Would that even work?!?