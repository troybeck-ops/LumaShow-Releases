<p align="center"><img src="images/icon.png" width="96" alt="LumaShow"></p>

# LumaShow
**Your Show. Your Choice.**

**Live controller beta testers welcome.** Build a guest page for your home lights and try a real IllumiBot show. No hardware? You can still test templates, previews, PIN recovery and the simulated queue.

[Download Beta.6 for Mac and Windows](https://github.com/troybeck-ops/LumaShow-Releases/releases/tag/v0.9.0-beta.6) · [First run guide](START-HERE.md) · [Report an issue](https://github.com/troybeck-ops/LumaShow-Releases/issues/new/choose)

## Choose your installer

| Computer | Look for this filename ending |
| --- | --- |
| Mac with an Apple chip | Mac-Apple-Silicon.dmg |
| Mac with an Intel processor | Mac-Intel.dmg |
| Windows x64 or ARM64 | Windows-Setup.exe |

On Mac, check **Apple menu → About This Mac**. On GitHub, open the beta release and expand **Assets**. Choose the installer for your computer. The automatic source archives contain only the downloads page and guides.

**The 0.9.0 live controller betas support physical playback.** The older 0.8.0 beta supports simulation only. Beta.6 Mac apps are ad hoc signed without notarization. Windows Setup is unsigned. The live prerelease starts in simulation and can trigger physical hardware after owner approval. If your operating system blocks installation, leave its protections enabled and report the message. Back up your work before upgrading.

![Owner dashboard with the fictional Winter Lights show and a five-second queue test](images/dashboard.png)

## Owner access in Beta.6

**Lock now** stays in the upper-right corner of the owner dashboard. First-time owners can optionally link Google after entering their PIN or choose **Skip for now**. Existing owners can link under **Security**. Google sign-in is experimental and may be limited to approved test accounts. Keep your PIN for offline access. Guests do not need an account.

Optional Google sign-in uses a LumaShow verification service on Cloudflare. It exchanges a temporary authorization code with Google and returns the verified email address and Google account identifier. The service does not store them. LumaShow saves a hash of the identifier locally. Your PIN, shows and controller settings stay on your computer during sign-in.

## Try your first show

1. Store the owner PIN and recovery key separately. Sign in to the dashboard.
2. In Overview, name your guest page, choose a template and add a title and duration.
3. Save your first show, preview the page and run the five-second queue test.

## Test an IllumiBot

Use a supervised, non-looping show. In **Experiences**, select a controller for each show, then paste its private trigger token or full POST address and save. Follow the [tester guide](START-HERE.md) to verify the device and start playback. Leave guest access off for the first test. No public domain or tunnel is required for owner playback.

The screenshots below show the earlier Beta.2 layout.

![Beta.2 show editor with a private POST address field](images/catalog.png)

Under **Controllers**, select **Test connection** to check HTTPS without triggering a show. Open **Edit controller** only to change the saved device. The example below uses a fictional test device.

![Beta.2 controller summary and connection test](images/controllers.png)

We tested the trigger flow with a local HTTPS simulator. [Tell us how your controller performed](https://github.com/troybeck-ops/LumaShow-Releases/issues/new/choose), including successful tests.

## Privacy and terms

Issues are public. Never include credentials, recovery keys, home addresses, webhook URLs or backup files.

Free for personal, noncommercial use. Commercial use requires prior written permission. Share the official download link rather than redistributing files. [Read the license](LICENSE).
