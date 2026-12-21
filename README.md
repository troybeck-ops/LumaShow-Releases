<p align="center"><img src="images/icon.png" width="96" alt="LumaShow"></p>

# LumaShow
**Your Show. Your Choice.**

**Live controller beta testers welcome.** Build a guest page for your home lights and try a real IllumiBot show. No hardware? You can still test templates, previews, PIN recovery and the simulated queue.

[Download Beta.12 for Mac and Windows](https://github.com/troybeck-ops/LumaShow-Releases/releases/tag/v0.9.0-beta.12) · [First run guide](START-HERE.md) · [Report an issue](https://github.com/troybeck-ops/LumaShow-Releases/issues/new/choose)

**New in Beta.12** · Walk through setup, schedule encrypted backups and choose a guide for Cloudflare or another provider. Test website checks the guest page and active experience session. The new features and phone access are experimental. If Cloudflare runs as a service, leave the built-in connector off. [Read the setup guide](START-HERE.md).

## Choose your installer

| Computer | Look for this filename ending |
| --- | --- |
| Mac with an Apple chip | Mac-Apple-Silicon.dmg |
| Mac with an Intel processor | Mac-Intel.dmg |
| Windows x64 or ARM64 | Windows-Setup.exe |

On Mac, check **Apple menu → About This Mac**. On GitHub, open the beta release and expand **Assets**. Choose the installer for your computer. The automatic source archives contain only the downloads page and guides.

**The 0.9.0 live controller betas support physical playback.** The older 0.8.0 beta supports simulation only. Beta.12 Mac apps are ad hoc signed without notarization. Windows Setup is unsigned. The live prerelease starts in simulation and can trigger physical hardware after owner approval. If your operating system blocks installation, leave its protections enabled and report the message. Back up your work before upgrading.

![Beta.8 Overview with playback status, controller setup and recent activity](images/dashboard.png)

## Try your first show

1. Sign in and store your PIN and recovery key separately. **Overview** shows the current status and suggests a next step.
2. In **Controllers**, save the device address and port. Choose **Test connection**. Check the device fingerprint and approve the controller on the computer. Testing does not start a show. Skip this step for simulation.
3. In **Experiences**, create a new experience or choose a saved one.
4. In **Shows**, select **Add Show**. Enter a title and duration. Choose a controller, paste your trigger token and select artwork. The expandable guide explains how to create an IllumiBot trigger. Choose **Save Show**. Each saved show has its own Edit and Delete buttons.
5. In **Playback**, preview the guest page or run a queue test. To use real equipment, choose **Enable live playback**. Choose **Owner only** for private testing. Controller approval lasts until you quit LumaShow or change devices.
6. To take requests from visitors, follow **Website & Phone**. Set a boundary and publish before enabling guest playback. Use **Security & Recovery** to protect your work.

![Beta.8 Add Show screen with controller, trigger help and artwork selection](images/add-show.png)

## Set a guest boundary by address

In **Location → Enter an address**, choose your country and enter the building address. **Find address** sends it to [Photon](https://photon.komoot.io/) for lookup using [OpenStreetMap data](https://www.openstreetmap.org/copyright). You can use your device location instead. Check the match before confirming. The new center applies to all experiences and keeps the existing radius.

For **owner-only playback**, choose **Owner only**. For guest requests, set the boundary before enabling live playback. [Follow the boundary guide](START-HERE.md#set-the-guest-boundary).

## Experimental phone dashboard

On the computer, open **Website & Phone → Manage from your phone**. Protect a separate owner address with Cloudflare Access before adding its route. The phone service is off by default. Keep LumaShow open and the computer awake.

On your phone, open your private owner address, complete Cloudflare sign-in and enter your LumaShow PIN. Set the boundary outdoors before live playback. Check status, pause or resume requests, and remove waiting requests. The public guest site stays separate.

Local tests used a simulated identity and location. A real Cloudflare sign-in and phone GPS still need verification. [Follow the phone tunnel guide](START-HERE.md#experimental-phone-dashboard).

## Owner access

**Lock now** stays in the upper-right corner of the owner dashboard. First-time owners can optionally link Google after entering their PIN or choose **Skip for now**. Existing owners can link under **Security**. Google sign-in is experimental and may be limited to approved test accounts. Keep your PIN for offline access. Guests do not need an account.

Optional Google sign-in uses a LumaShow verification service on Cloudflare. It exchanges a temporary authorization code with Google and returns the verified email address and Google account identifier. The service does not store them. LumaShow saves a hash of the identifier locally. Your PIN, shows and controller settings stay on your computer during sign-in.

## Privacy and terms

Issues are public. Never include credentials, recovery keys, home addresses, webhook URLs or backup files.

Free for personal, noncommercial use. Commercial use requires prior written permission. Share the official download link rather than redistributing files. [Read the license](LICENSE).
