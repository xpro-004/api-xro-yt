# Vercel Sandbox networking notes

## What was verified

A Vercel Sandbox session had IPv4 egress but no direct global IPv6 address or
IPv6 default route. Direct IPv6 connections therefore failed with
`Network is unreachable`.

The same session successfully ran `usque` v4.2.1 in HTTP/2 mode and exposed a
local SOCKS5 proxy. Through that proxy:

- Cloudflare's trace endpoint reported `warp=on` and an IPv6 egress address.
- The YouTube InnerTube VISIONOS player request returned a playable response.
- `googlevideo` returned valid HTTP 206 responses for 512 KiB and 4 MiB byte
  ranges, with matching `Content-Range` and body lengths.
- Node.js `socks-proxy-agent` 8.0.5 worked with `socks5h://127.0.0.1:40000`.

These checks validate the WARP network path, not a complete deployment of this
repository. The full application test suite still needs to be run after the
repository dependencies are installed.

## Recommended proxy configuration

Use `socks5h://` rather than `socks5://` with Node's `socks-proxy-agent` when
WARP should resolve YouTube and `googlevideo` hostnames from inside the tunnel.
The `h` mode sends hostnames to the SOCKS proxy instead of resolving them in the
Sandbox first.

The Docker image and Compose configuration default to `WARP_TRANSPORT=http2`
because TCP+TLS works in managed environments where UDP/QUIC may be blocked.
Set `WARP_TRANSPORT=auto` to try HTTP/3 first and fall back to HTTP/2.

## Deployment limitation

This repository starts a long-running `usque` process alongside the Node API.
That process model is suitable for a persistent Docker host or a running
Sandbox session. It is not a standard Vercel Function deployment: a Function
cannot be relied on to keep a background WARP/SOCKS daemon alive between
requests. For production on Vercel, run the WARP gateway on a persistent
external host and point `PROXY` at its reachable SOCKS endpoint, or host the
whole Docker service on a platform that supports persistent containers.
