# Debugging Requests

A useful trick for understanding what the simple_bridge request looks like.

```
index('GET', []) ->
	{output, Req:dump()}.
```