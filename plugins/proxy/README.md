# proxy

FlClash's desktop system-proxy integration (`lib/` and platform directories).

The public `Proxy` API validates the port, applies HTTP, HTTPS, and SOCKS settings to `127.0.0.1`, and returns `false` when the active platform backend is unavailable or fails.
