<p align="center"><img src="images/icon.png" width="96" alt="LumaShow"></p>

# LumaShow Control Center 2.0

**Your Show. Your Choice.** Give visitors a QR code, let them pick a light show from their phones, and run requests one at a time through IllumiBot. Guests need no account. You can build and rehearse your first experience entirely on your computer.

## Download 2.0.0-beta.11

| Computer | Installer |
| --- | --- |
| Mac with Apple silicon | [Download Apple silicon DMG](https://github.com/troybeck-ops/LumaShow-Releases/releases/download/v2.0.0-beta.11/LumaShow-2.0.0-beta.11-Mac-Apple-Silicon.dmg) |
| Mac with Intel processor | [Download Intel DMG](https://github.com/troybeck-ops/LumaShow-Releases/releases/download/v2.0.0-beta.11/LumaShow-2.0.0-beta.11-Mac-Intel.dmg) |
| Windows x64 or ARM64 | [Download Windows Setup](https://github.com/troybeck-ops/LumaShow-Releases/releases/download/v2.0.0-beta.11/LumaShow-2.0.0-beta.11-Windows-Setup.exe) |

On a Mac, open **Apple menu → About This Mac** and check the chip or processor. Upgrading? Back up your existing setup before opening this prerelease. The Mac apps are ad hoc signed and lack Apple notarization. Windows Setup is unsigned. Keep operating system protections enabled.

[Setup guide](START-HERE.md) · [Release notes and SHA-256 checksums](https://github.com/troybeck-ops/LumaShow-Releases/releases/tag/v2.0.0-beta.11) · [Report a problem](https://github.com/troybeck-ops/LumaShow-Releases/issues/new/choose)

GitHub’s automatic “Source code” archives contain this public documentation. Use the installers above to get LumaShow.

### New in Beta 11 · Guided setup and outage preview

Use the six-step wizard under **Website & Phone → Welcome Page → Cloudflare Backup Page**. Choose **Test Internet Outage** to verify the saved page and see a snapshot in your browser while your tunnel stays online. Existing Beta 10 backups work with this test.

### Cloudflare Backup Page

Publish a backup welcome page directly from **Website & Phone → Welcome Page**. Guests can see it even when the show computer loses internet access. You can sync edits, check status and preview an outage. [Set up the backup page](START-HERE.md#optional-cloudflare-fallback).

### Open Local Guest Website

Select **Website & Phone → Open Local Guest Website** to see your saved welcome page in your default browser. No domain, Cloudflare connection or Terminal command is required.

When an experience is live, the same button opens a read-only copy of the guest catalog. Local visitors cannot submit requests or trigger shows. Keep using your public guest link and QR code for visitors on other devices.

### A welcome between shows

Your guest QR code can stay on the sign year-round. While LumaShow runs, the guest address displays a customizable welcome page whenever an experience is offline. Go Live switches to the show catalog. Only live experiences can accept requests.

Use **Website & Phone → Welcome Page** for branding, a preview and an optional [Cloudflare fallback](START-HERE.md#optional-cloudflare-fallback) for when the show computer is off. The fallback requires separate setup and has been tested in simulation. Choose how the tunnel starts under **Admin → General → Startup & System**.

## See your show at a glance

Check the controller connection, website, live experience, request hours, queue and playback mode from one dashboard. The screenshots use sample data from a local simulation.

![Control Center showing Winter Lights live outside request hours and all six navigation tiles](images/dashboard.png)

## From a draft to a live show

1. **Create Experience** opens a new draft in setup after you choose a name and template. Add shows, artwork and a webhook for each physical show. Return through **Edit Experience** to make changes or get the guest QR code.
2. **IllumiBot Configuration** connects your controllers. **Website & Phone** saves one guest address that follows whichever experience is live.
3. **Publish** makes the experience available for selection. For a five-second rehearsal without hardware, open **Go-Live → Simulation → Run simulation**.
4. **Go Live** checks the website and controllers, then enables physical playback and scheduled guest requests together. The first show waits for a request. **Take Offline** closes requests and prevents new triggers.

![Go-Live with a published experience selected, one Go Live button and a separate Simulation section](images/live-controls.png)

## Owner tools and support

Use **Admin** for security, backups, diagnostics and updates. Learn about [optional Google sign-in](START-HERE.md#optional-google-owner-access) and the [experimental phone dashboard](START-HERE.md#experimental-phone-dashboard).

Issues are public. Include your operating system, LumaShow version and steps to reproduce the problem. Remove credentials, recovery keys, home addresses and webhook URLs. Never attach backups.

Free for personal, noncommercial use. Commercial use requires prior written permission. Share the official download link. [Read the license](LICENSE).
