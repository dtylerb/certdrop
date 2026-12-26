# CertDrop

**Let's Encrypt certificates, the easy way.**

A free graphical tool for Windows and Linux that gets a free Let's Encrypt SSL certificate, keeps it renewed and puts it where your software needs it.

### [⬇ Download the latest release](https://github.com/dtylerb/certdrop/releases/latest)

| Your computer | File to download |
| --- | --- |
| Windows 10, Windows 11, Windows Server 2016 or later (64-bit) | `CertDrop-Setup-<version>.exe` |
| Linux Mint, Ubuntu, Debian and similar (64-bit Intel or AMD, with systemd) | `certdrop_<version>_amd64.deb` |

## Features

- **Simple graphical interface**, with no command line needed
- **Setup wizard** that walks you through each step and checks your answers
- **Quick add** for advanced users
- **Automatic renewal**
- **Copies certificates** to a folder of your choice, and can restart the software that uses them
- **IIS support** on Windows
- **210 DNS providers** supported
- **Free software, free certificates**, built on the open-source [lego](https://github.com/go-acme/lego) client

## Getting started

1. **Install.**
   - *Windows:* run the installer. It isn't code-signed, so if SmartScreen warns you, choose **More info**, then **Run anyway**.
   - *Linux:* double-click the `.deb` and choose **Install**.
2. **Open CertDrop** and choose **Setup wizard**.
3. **Follow the steps.** The wizard does a test run before requesting your real certificate.

## Proving you own your domain

Let's Encrypt needs proof before it issues a certificate. CertDrop can use any of these:

| Method | What you need |
| --- | --- |
| DNS provider API | An API token from your DNS provider. No open ports, and the only way to get wildcard certificates. |
| Temporary web server | Port 80 reachable from the internet and not in use. |
| Web server folder | A web server already running on port 80. |

## Support

If CertDrop saves you some time, you can [support it on Ko-fi](https://ko-fi.com/tyler_bitwise).
