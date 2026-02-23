# Proxy

Intercept, modify, and replay HTTP/HTTPS traffic for testing.

## Tools

- **[[mitmproxy]]** → interactive TLS-capable intercepting proxy (top open-source choice)
- **[[proxify]]** → portable proxy for capturing + replaying traffic
- **[[FoxyProxy]]** → browser extension for proxy management
- **[[OWASP ZAP]]** → manipulator-in-the-middle proxy + scanner (in [[Vulnerability Scanners]])

## Workflow

1. Set up [[mitmproxy]] or Burp Suite as intercepting proxy
2. Use [[FoxyProxy]] to easily switch between proxy configs in browser
3. Capture → analyze → modify → replay requests
