# web-fusee-launcher
Fusee Launcher, in a browser!

# Description
This is a port of [fusee-launcher](https://github.com/reswitched/fusee-launcher) to JavaScript using WebUSB. This has been mildly tested and appears to work on Linux, Android (unrooted), OSX and ChromeOS. Today, this only works on Chrome because only Chrome implements WebUSB. It also does NOT work on Windows because the WebUSB Windows implementation does not allow sending the required USB packet.

# Try it out
Either use a web server to host the files (must be on https!) or you can try the [demo](https://atlas44.s3-us-west-2.amazonaws.com/web-fusee-launcher/index.html).

# Updating heketa.bin
When updating to a new hekate.bin version, place the `hekate.bin` (with this exact name) in the same folder as the `bin-to-js.js` file and then run the following command:
```bash
node bin-to-js.js
```

# Building and publishing
Locally, then open http://localhost:8080:
```bash
podman build -t web-fusee-launcher:dev .
podman run --rm -p 8080:80 web-fusee-launcher:dev
```
A push to `main` publishes `ghcr.io/marck/web-fusee-launcher` with the version in `VERSION`, a push to `dev` publishes `:dev`. An image with a critical vulnerability that has a fix is not pushed ([shared actions](https://github.com/Marck/actions)). A weekly check scans the published image for high and critical vulnerabilities that have a fix: it starts a rebuild without the build cache for system packages, and fails for anything else.
