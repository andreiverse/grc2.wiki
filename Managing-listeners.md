To create a listener in NimC2 you use the `startlistener` (aliased `sl`) command. Only TCP listeners are currently supported. 

### TCP Listeners

A TCP listener can be started using the following command: `startlistener tcp (listener name)`. This command accepts multiple flags:
- `--ip`/`-i` (required): Supply the IP to listen on. This can be `127.0.0.1`, `0.0.0.0` or any other public IP address.
- `--port`/`-p` (required): Supply the port to listen on. This can be any integer from 0 to 65535.

Examples:
- `startlistener tcp tcp_main --ip:127.0.0.1 --port:1337`: start a TCP listener listening on `127.0.0.1:1337` called tcp_maine
- `startlistener tcp tcp_main -i:0.0.0.0 -p:1337`: start a TCP listener listening on any address, port `1337` called tcp_maine
- `startlistener tcp tcp_main -i:192.168.0.19 -p:1337`: start a TCP listener listening on `192.168.0.19:1337` called tcp_maine

### Managing listeners

You can view existing listeners using the `listeners`, you can supply `-c`/`--clients` to this command to view the clients connected to the listeners too.

![image](https://user-images.githubusercontent.com/35298550/179472025-08893ff9-1356-4f89-a5e0-0344dd9b066e.png)

