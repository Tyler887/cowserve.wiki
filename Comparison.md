# Cowserve vs Simple HTTP Server
SimpleHTTPServer is a Python module, while Cowserve is a proxy to the module, but acts slightly different.

Instead of "Error response" popups which reduce the ability of production use (due to debugging info, which Cowserve only displays in the server log), the following text appears when the server returns an error:
```
Error XXX: <message>. Contact the admin for more info.
```
Cowserve is invoked as simply `cowserve` (not a subcommand of other commands) instead of having to declare that it's a Python module (e.g. `python3 -m simplehttpserver`).
# Cowserve vs Apache(2)
See: [Cowserve vs Apache](https://github.com/Tyler887/cowserve/wiki/Comparison:-Cowserve-v.s.-Apache)
# Cowserve vs NginX
Cowserve does not require additional configuration at all, while NginX does.