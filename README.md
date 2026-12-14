# TinyBench.Tools for Unraid

Unraid Community Apps template for [TinyBench.Tools](https://github.com/techeretic/TinyBench.Tools).
The MIT licence in this repo covers these template files only. TinyBench itself is under FSL-1.1-ALv2.

**Try it before you install:** [tinybench.tools](https://tinybench.tools) is the same site this container serves, so you can see every tool first.

<p align="center">
  <img src="https://raw.githubusercontent.com/techeretic/TinyBench.Tools/main/public/screenshots/wide.png" alt="TinyBench.Tools home page" width="100%">
</p>

## What you get

A toolbox of 100+ small tools that run in your browser, served from your own Unraid server:

- **PDF:** merge, split, compress, sign & fill, redact, protect, OCR and more
- **Images:** editor, converter, compressor, resizer, HEIC & RAW, background remover, EXIF remover and more
- **Media:** compress, trim and convert video, extract audio, video to GIF
- **Developer:** JSON, Base64, JWT, regex, diff, YAML, SQL, cron, subnet calculator and more
- **AI that runs on your device:** transcription, translation, OCR, summarizing, text to speech
- **Text, design, security and everyday utilities:** word counter, colour tools, password and hash generators, QR codes, unit converter and more

The [full list](https://github.com/techeretic/TinyBench.Tools#-whats-inside) is in the main project.

**Privacy:** files never leave your browser and there's no account. The container has no visit counter and makes no requests to other sites on its own. Three tools (API Tester, MCP Server Tester and AI Chat) send requests only because that's their job, and say so on screen.

## Install

1. In Unraid, open the **Apps** tab and search for **TinyBench**.
2. Click **Install**. The only setting is the **WebUI port** (default `8080`).
3. Open the WebUI from the Docker tab, or go to `http://<your-server-ip>:8080`.

The image is about 190 MB to download (it includes the on-device AI models), for amd64 and arm64. It runs read-only with `no-new-privileges`. It doesn't need any appdata paths.

## Use HTTPS for the AI tools and offline use

Browsers allow the AI tools (they save models on the device) and offline use only on `https://` or `localhost`. At a plain address like `http://192.168.1.20:8080`, the other tools work but the AI tools won't run. Put TinyBench behind your HTTPS reverse proxy (SWAG, Nginx Proxy Manager, Caddy, Traefik) to use everything.

## Updates

The template uses `ghcr.io/techeretic/tinybench:latest`, so Unraid shows an update when a new release is published. To stay on one version, change the repository to a release tag, like `ghcr.io/techeretic/tinybench:1.1.0`. [Releases](https://github.com/techeretic/TinyBench.Tools/releases) lists them.

## Support

Report bugs and ask questions in the [TinyBench.Tools issues](https://github.com/techeretic/TinyBench.Tools/issues). More self-hosting details are in the [main README](https://github.com/techeretic/TinyBench.Tools#-self-host) and on [tinybench.tools/self-host](https://tinybench.tools/self-host/).
