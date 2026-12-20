# LumaShow 0.8.0-beta.1
Free for personal, noncommercial use. Commercial use requires prior written permission. See [the license](LICENSE).

## Public beta quick start

This preview lets you build a guest page and simulate a request on one
computer. You do not need Node.js, a controller, a domain or webhook tokens.
Keep the beta separate from your live installation. Use fictional content.

### Install

- **Mac** — Open Apple menu → About This Mac. Choose the Apple Silicon
  DMG for an Apple chip or the Intel DMG for an Intel processor. Open the
  image, drag **LumaShow Beta** into Applications, eject the image and
  launch the app from Applications.
- **Windows** — Open the combined setup EXE for x64 or ARM64. Follow
  the installer, then open **LumaShow Beta** from Start.

These are unsigned beta builds. If your operating system blocks the app,
leave protections in place and report the exact message. If upgrading,
quit the old beta first. Back up existing work. Older betas share the beta
profile so you may see previously saved content.

### First session

1. Save the initial eight-digit PIN. Store the recovery key separately in
   a password manager or secure location. On an older profile, use
   **Security → Generate new recovery key** if prompted.
2. Confirm the installation name and time zone. Finish setup and sign in.
3. In **Overview**, enter your guest page name, a show title and its length
   in seconds. Choose **Christmas** under **Guest page template** to try the
   holiday design, or keep the current design. Select **Save first show**.
   Nothing is published.
4. Select **Preview guest page**. Verify your title and use **Back to
   editor** to return. Preview is read-only.
5. In **Overview**, select **Run 5-second queue test**. Look for the
   completion message. The timer exercises the queue without playing
   media. Your saved runtime stays unchanged.
6. Go to **Experiences**. Edit the guest message, wait for **Recovery draft
   saved**, then lock the dashboard under **Security**. Sign in, check
   your edit and select **Save experience**.
7. Quit and reopen the app. Verify your saved show and message remain.

Already have shows? Use **Experiences → Create an experience → Starting
template → Christmas** to try the design in a new draft with an empty catalog.

### What to skip

**Cloudflare setup** explains Cloudflare for a separate server. **Webhooks**
explains how to configure IllumiBot. Neither is required here. Do not
connect a tunnel to this beta, enter real credentials or submit requests
to a live site. A QR code may lead to a real website.

### Report an issue

Report at https://github.com/troybeck-ops/LumaShow-Releases/issues with your operating system, processor,
app version, step number, expected result and what happened. Include
the exact error if safe. Never send your PIN, recovery key, backups,
addresses, tokens or dashboard screenshots containing private information.
