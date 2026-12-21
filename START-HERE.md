# LumaShow 0.9.0-beta.7 · Live Controller Prerelease
Free for personal, noncommercial use. Commercial use requires prior written permission. See [the license](LICENSE).

## Public beta quick start

This preview lets you build a guest page and simulate a request on one
computer. You do not need Node.js, a controller, a domain or webhook tokens.
It starts in simulation. Opting into live playback can start real shows.

### Install

- **Mac** — Open Apple menu → About This Mac. Choose the Apple Silicon
  DMG for an Apple chip or the Intel DMG for an Intel processor. Open the
  image, drag **LumaShow Beta** into Applications, eject the image and
  launch the app from Applications.
- **Windows** — Open the combined setup EXE for x64 or ARM64. Follow
  the installer, then open **LumaShow Beta** from Start.

Mac apps are ad hoc signed without notarization. Windows Setup is unsigned. If your operating system blocks the app,
leave protections in place and report the exact message. If upgrading,
quit the old beta first. Back up existing work. Older betas share the beta
profile so you may see previously saved content.

### First session

1. Save the initial eight-digit PIN. Store the recovery key separately in
   a password manager or secure location. On an older profile, use
   **Security → Generate new recovery key** if prompted.
2. Confirm the installation name and time zone. Finish setup and sign in.
3. Open **Controllers** and enter the device address and port. Save and test the connection. For simulation you can skip this step.
4. In **Experiences**, choose an experience or create one with a starting template. Under **Shows**, select **Add Show**, enter a title and duration and save the experience. You can preview before publishing.
5. In **Overview**, select **Run 5-second queue test**. Look for the
   completion message. The timer exercises the queue without playing
   media. Your saved runtime stays unchanged.
6. Go to **Experiences**. Edit the guest message, wait for **Recovery draft
   saved**, then lock the dashboard under **Security**. Sign in, check
   your edit and select **Save experience**.
7. Quit and reopen the app. Verify your saved show and message remain.

Already have shows? Use **Experiences → Create an experience → Starting
template → Christmas** to try the design in a new draft with an empty catalog.

### Live controller test · starts physical equipment

This prerelease was exercised against a local HTTPS simulator. Physical
IllumiBot playback still needs tester confirmation. Use a supervised test
show with a known duration. Keep a way to stop it on the controller.
Do not use this beta for safety-critical effects.

1. In IllumiBot Point, choose the device and open Settings → Integrations
   → Webhook Triggers. Create an enabled Run a show trigger for one
   non-looping show. Copy its private POST address. Do not share it.
2. In Experiences → Show catalog, select the controller for this show.
   Give the webhook a label such as 12pains. Enter the private token after
   /triggers/ or paste the full HTTPS POST address. Save the experience.
   Only the masked endpoint is displayed. Leave the token blank to keep
   a saved credential. Changing devices requires a new token.
3. Use Controllers → Test connection for each device. This checks HTTPS
   without starting a show. You can use different controllers for shows
   in the same experience. Approve each mapped device when connecting.
4. In Overview, select the show. Leave guest requests unchecked.
   Choose Connect to IllumiBot. Verify the IP, port and SHA-256 certificate
   fingerprint against the trusted device before approving. Cancel if
   unsure. Connecting alone sends no show trigger.
5. When the area is ready, choose Play selected show now and confirm.
   Check the correct show starts once. A successful POST is not proof
   the device played it. If there is an error, check the device before
   retrying. The queue uses the saved duration plus a buffer.
6. End live session to block future triggers. It cannot stop a show
   already sent. Locking the dashboard leaves live mode active.
   Restarting LumaShow returns to simulation.

### Optional guest testing

Only after owner playback works, save the guest hostname, set the location
boundary and opening hours, check readiness and publish the experience.
Reconnect with guest requests checked. Only that experience can receive
requests. Follow Cloudflare setup in the dashboard. Use only the guest
service at 127.0.0.1:8789, never the owner port or controller. Anyone
able to submit an accepted request can start physical playback. Keep
the computer awake and supervise the session. No tunnel is needed for
owner-only testing.

### Report an issue

Report at https://github.com/troybeck-ops/LumaShow-Releases/issues with your operating system, processor,
app version, step number, expected result and what happened. Include
the exact error if safe. Never send your PIN, recovery key, backups,
addresses, tokens or dashboard screenshots containing private information.

### Optional Google owner access

On first sign-in, check **Link my Google account after sign-in** before entering
your PIN, or choose **Skip for now**. To link later, open **Security**.
Enter your current PIN under Google sign-in and select **Link Google account**.
Choose your account in the browser and confirm the email in LumaShow.
Select **Lock now** at the top right to lock the dashboard from any section.
Next time, choose **Sign in with Google** or use your PIN offline.
Unlinking ends Google sessions. Resetting a forgotten PIN removes the link.
Keep your recovery key safe. Nothing changes for guests.

### Experimental phone dashboard

On the computer, open Cloudflare setup → Manage from your phone. Protect the entire separate owner hostname in Cloudflare Access with an owner-only policy before routing it to the phone service. Keep the guest route separate. The phone service is disabled by default. Keep the computer awake and LumaShow open.

On the phone, open the protected HTTPS owner address, complete Access sign-in and use the LumaShow PIN. Set the location outdoors before enabling live playback. Pause or resume requests, remove waiting requests or clear the waiting list. Lock when finished. Controller approval, credential management and backups stay on the computer. Disable phone access on the desktop to disconnect phone sessions.
