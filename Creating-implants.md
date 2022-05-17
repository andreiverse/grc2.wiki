Implant creation is done via the `generateimplant` (aliased `gi`) command. And it takes a few flags:
- `--listener`/`-l` (required): the way to connect to your server/the listener you want to connect the implant to. This can be 2 things:
  - A listener identifier. A listener identifier has 2 parts: the listener type and the listener ID separated by `:`. For example: `tcp:0` will connect the implant to the tcp listener with ID `0`. This will basically auto-complete the `--ip` and `--port` arguments with the IP and port properties of the listener.
  - A listener type (for example `tcp`). If you only specify the listener type, you will have to specify the IP and port number to connect to using `--ip` and `--port`
- `--ip`/`-i`: the IP to connect to
- `--port`/`-p`: the port to connect to
- `--platform`/`-P` (default: windows): the platform to compile on, this can be `windows` or `linux`
- `--showwindow`/`-s` (default: no): if the cmd.exe window of the implant should be hidden or not. This will basically set the app type to GUI
- `--autoconnect`/`-t` (default: 5000): time to wait before connecting back to the server after disconnecting

Examples:
- `generateimplant -l:tcp -i:127.0.0.1 -p:1337 -P:windows`: generate an implant for windows, connecting to `127.0.0.1:1337`
- `generateimplant -l:tcp -i:127.0.0.1 -p:1337 -P:linux`: generate an implant for linux, connecting to `127.0.0.1:1337`
- `generateimplant -l:tcp:0 -P:linux`: generate an implant for linux, connecting to the `tcp:0` listener
- `generateimplant -l:tcp:0 -P:windows`: generate an implant for windows, connecting to the `tcp:0` listener

![image](https://user-images.githubusercontent.com/35298550/167257534-03b10616-2702-49c7-883e-25fd4bc967e4.png)
