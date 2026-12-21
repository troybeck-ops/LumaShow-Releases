# LumaShow 0.9.0-beta.13 · Live Controller Prerelease
Free for personal, noncommercial use. Commercial use requires prior written permission. See LICENSE.txt.

## Publish an experience in Beta.13

Open **Experiences** and find your saved experience. Choose **Publish Experience** on its card. Follow any links to complete missing setup, then return to the card and try again. Review any warnings. A green **Published** label confirms the change. Choose **Unpublish** to return to a draft.

Publishing does not start playback or enable guest requests. Set up the guest website under **Website & Phone**, set a boundary under **Location**, then choose **Guest requests** in **Playback** when ready.

## Guided setup

Playback links to instructions for Cloudflare and other tunnels or reverse proxies. Test website checks the guest page and selected experience against the current session. Try the link on mobile data before sharing. External routing and phone access remain experimental.

On a fresh installation, choose **Let’s get started** or **Open dashboard** after signing in. Return to the guide from **Overview → Walk through setup**. Queue and Lock now stay within reach. Each section opens on its own screen.

1. **Controllers** — Use the suggested name and enter the IP address. Save and test, then check and approve the controller. Skip for simulation.
2. **Website & Phone** — Choose online sharing, protected phone access or local use. The optional free Cloudflare plan still needs a domain for this setup.
3. **Experiences** — Choose a template. Review the suggested name and website, then create the draft.
4. **Shows** — Add a title and duration. The webhook label follows the title unless you customize it. For physical playback choose the controller and provide the trigger.
5. **Location** — Set a guest boundary if you want guest requests. The local distance diagram shows the radius. It does not show roads or buildings.
6. **Playback** — Choose Preview & simulate, Owner only or Guest requests. Follow the links for any required items. Publishing and enabling guest requests are separate actions.
7. **Security & Recovery** — Save a recovery key and export a backup. Optional daily or weekly encrypted backups start when enabled and retry while the app is running outside live playback. Keep the password and an off-device copy. Local copies accumulate until you move or delete them.

The protected phone dashboard now offers a private sign-in QR code under Website & Phone. It includes only the owner address. Keep it separate from the guest QR code.

## System and website options

Startup, website checks, browser location and phone access are experimental. Back up before updating.

### Startup and system

After initial setup, choose whether to keep this computer awake. Its display can turn off. Keep laptops open and plugged in. On Mac, quit the app to release the sleep blocker. Remembered choices apply at launch, even before sign-in. Physical playback always starts off.

Change these options under **Startup & System**. Opening at computer login is optional. **Local only** skips the built-in connector for this session. It leaves separately installed services running.

### Website and phone access

1. Save your domain once in **Website & Phone**. Skip this for local use.
2. Name a new experience and review its suggested guest address. You can edit or clear it. For an existing experience choose **Edit website** or **Add website**. Saving the address generates the QR code.
3. Use the matching guest route shown on screen. Keep the owner address separate and protect it with Cloudflare Access before configuring its route.
4. Publish, set the location boundary, enable live guest requests and choose **Test website**. A successful check matches the returned guest page ID from this computer. Try the QR code on mobile data before sharing it.
5. To switch experiences, end current playback, choose the next experience and review playback settings. Only one guest experience runs at a time.

### Optional dedicated connector

If your tunnel already runs as a service, leave **Connect my websites** off. The app cannot detect every external connector. Never reuse a tunnel running elsewhere.

For a new, locally managed tunnel, install cloudflared in the standard Homebrew, /usr/local/bin or Windows Program Files/cloudflared directory. Expand **Set up a dedicated local tunnel** and follow the commands. Use the ID of the new tunnel with its local credentials file in your home .cloudflared folder. Use the generated DNS commands only for unused addresses. Do not share credentials. Configure phone protection before connecting the owner address.

LumaShow writes its own routing file. After changing guest addresses or phone access, turn the connector off, save, wait for it to stop, then turn it back on. Update DNS separately. The retry option restarts a stopped process up to five times. Registration alone does not verify a guest website.

### Location from a computer

Choose **Use this device’s location**, then **Use my location** in the default browser. Review and confirm the result in LumaShow within the same session. The temporary local link expires after 90 seconds. If access was denied, check site permissions and system Location Services. Use address entry or a phone if the computer cannot locate you accurately.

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

Mac builds are ad hoc signed without notarization. Windows Setup is unsigned. If your operating system blocks the app,
leave protections in place and report the exact message. If upgrading,
quit the old beta first. Back up existing work. Older betas share the beta
profile so you may see previously saved content.

### First session

1. Save the initial eight-digit PIN. Store the recovery key separately in
   a password manager or secure location. On an older profile, use
   **Security & Recovery → Generate new recovery key** if prompted.
2. Confirm the installation name and time zone. Finish setup and sign in.
3. Open **Controllers** and enter the device address and port. Save and test the connection. Check the device fingerprint before you approve it. For simulation you can skip this step.
4. In **Experiences**, choose an experience or create one with a starting template. Under **Shows**, select **Add Show**, enter a title and duration, choose artwork if desired and select **Save Show**. Use **Edit** or **Delete** beside a saved show to manage it. You can preview before publishing.
5. In **Playback**, select **Run 5-second queue test**. Look for the
   completion message. The timer exercises the queue without playing
   media. Your saved runtime stays unchanged.
6. Go to **Experiences**. Edit the guest message, wait for **Recovery draft
   saved**, then choose **Lock now**. Sign in, check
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
2. In Shows → Add Show or Edit, select the controller for this show.
   Keep the suggested webhook label or customize it under Advanced. Enter the private token after
   /triggers/ or paste the full HTTPS POST address. Open **How do I create a trigger in IllumiBot?** for help. Choose **Save Show**.
   Only the masked endpoint is displayed. Leave the token blank to keep
   a saved credential. Changing devices requires a new token.
3. Use Controllers → Test connection for each device. This checks HTTPS
   without starting a show. You can use different controllers for shows
   in the same experience. Approve each device after testing it. Approval ends when you quit LumaShow or change devices.
4. In Playback, select the show. Choose **Owner only → Enable owner-only playback** and confirm. This verifies each approved device again without starting a show. If the device identity changes, check it before repeating Test connection.
5. When the area is ready, choose Play selected show now and confirm.
   Check the correct show starts once. A successful POST is not proof
   the device played it. If there is an error, check the device before
   retrying. The queue uses the saved duration plus a buffer.
6. End live session to block future triggers. It cannot stop a show
   already sent. Locking the dashboard leaves live mode active.
   Restarting LumaShow returns to simulation.

### Set the guest boundary

For private playback, choose **Owner only**. No boundary is needed. To allow guest requests, set the boundary before enabling live playback. End live playback before changing it.

1. In **Location**, choose **Enter an address** or use device location while standing where guests gather. The protected phone dashboard offers both options too.
2. Choose the country first. Fill in the street address including the building number. Include city and postal code where available. Omit names and apartment numbers.
3. **Find address** sends the address to [Photon](https://photon.komoot.io/) for a one-time search using [OpenStreetMap data](https://www.openstreetmap.org/copyright). Device location avoids sending an address. Check the returned building and town carefully. Coverage varies. If there is no accurate match, use device location instead.
4. Choose **Use this address** and confirm. LumaShow saves the center coordinates on your computer and keeps the current radius for all experiences. Adjust and save the distance separately if needed. A building center may differ from the guest viewing spot.
5. Return to **Playback** and enable guest requests for your published experience. Visitors still need location permission and must be inside the boundary.

### Optional guest testing

Only after owner playback works, save the guest hostname, set the location
boundary and opening hours, check readiness and publish the experience.
Choose **Guest requests → Go live with guest requests** and confirm. Only that experience can receive
requests. Follow Website & Phone in the dashboard. Use only the guest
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

## Experimental phone dashboard

Keep LumaShow open and the computer awake. You need a domain managed by Cloudflare. Phone access is optional and does not require publishing a show.

### 1. Protect a separate owner address

Choose an unused address such as **owner.example.com**. Replace example.com with your domain. Keep your public guest address separate.

In Cloudflare, open **Zero Trust → Access controls → Applications** and create a self-hosted application. Add the owner address as its public hostname. Leave the path blank so the whole hostname is protected. Make an **Allow** policy with **Include → Emails** and your own email address. Choose a sign-in method you can use and save. Do not use Bypass, Everyone or a public path exception.

### 2. Enable phone access on the computer

In LumaShow, open **Website & Phone → Manage from your phone**.

- **Private owner address** — Enter the same hostname without https:// or a path.
- **Team domain** — Find it in Cloudflare under **Zero Trust → Settings**. It ends in .cloudflareaccess.com.
- **Application audience (AUD)** — In Access applications, edit the owner application. Under **Additional settings**, copy its Application Audience (AUD) Tag.
- **Confirm owner PIN** — Use the LumaShow PIN only in LumaShow. Choose **Enable phone access**. Keep your tunnel installation command private.

### 3. Connect the tunnel

Open **Networking → Tunnels** in Cloudflare. Reuse a healthy dashboard-managed tunnel if its connector runs on the LumaShow computer. Otherwise create a tunnel, select the operating system and run the Cloudflare installation command on that computer. Wait for Healthy.

On that tunnel, open **Routes → Add route → Published application**. Add a new route and keep the guest route unchanged.

- Subdomain — owner (or your chosen owner name)
- Domain — your domain
- Path — leave blank
- Service type — HTTP
- URL — 127.0.0.1:8790

Leave the HTTP Host Header override blank. Save the route. Port 8790 is for the protected phone view. Port 8789 is for guests. Never route to the desktop administration service or IllumiBot.

### 4. Try it on your phone

Turn off Wi-Fi and open **https://owner.example.com** with your own domain in a private browser tab. Complete Cloudflare sign-in, then enter the LumaShow PIN. Verify that an unauthorized account cannot open the dashboard. Only share your guest link with visitors.

Before starting live playback, stand where guests gather. Tap **Use my phone’s location**, allow precise location, then choose the distance in feet and save. During a live session, you can check status, pause or resume requests and remove waiting requests. Lock the phone view when finished.

### If the page doesn’t open

- **502 or unreachable** — Check that the computer is awake, LumaShow is running, phone access is enabled and the connector is healthy on that same computer. Verify HTTP and port 8790.
- **Access denied** — Check the allowed email, exact owner address, team domain and owner application AUD. Keep Access enabled.
- **Location unavailable** — Allow precise location for the HTTPS site and try again outdoors. End live playback on the computer before changing the boundary.
- **To disconnect** — Turn off phone access in LumaShow and remove only the owner route from the tunnel. Leave the guest route alone.

Cloudflare references — [Protect the owner application](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/), [find your team name](https://developers.cloudflare.com/cloudflare-one/faq/getting-started-faq/), [find the application audience](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/authorization-cookie/validating-json/) and [configure a tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel/).
