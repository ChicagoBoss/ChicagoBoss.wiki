The `Req` object is based on a slightly modified version of [SimpleBridge](https://github.com/nitrogen/simple_bridge). You can see an overview of all the available functions there.

To illustrate a few example functions:

```erlang
Path = Req:path(),
SessionId = Req:cookie("_boss_session"),
Ip = Req:peer_ip().
```