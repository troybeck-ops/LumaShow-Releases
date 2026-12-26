# Getting started with LumaShow Control Center 2.0

[Download 2.0.0-beta.7](README.md#download-200-beta7) · [Rehearse locally](#build-and-rehearse) · [Go live](#launch-and-operate) · [Phone dashboard](#experimental-phone-dashboard)

Screenshots use fictional shows and sample settings. Use your own controller details and domain.

## Install and protect your setup

1. If you already use LumaShow Beta, save a backup and quit the old app before upgrading. The new build can use your existing data.
2. On Mac, open the DMG and drag LumaShow Beta into Applications. On Windows, run the Setup EXE. Keep system protections enabled. If installation is blocked, report the exact warning and your OS version.
3. On first launch, choose an installation name and time zone, set your owner PIN and save your recovery key somewhere private. Choose **Local only** to try the app without a domain. Google sign-in is optional.
4. In **Admin → Backup & recovery**, create an encrypted backup or schedule regular backups. Check **Admin → General** for startup and wake settings.

## Check for updates

Starting with Beta 7, the desktop app checks GitHub once a day while you’re signed in, outside live sessions. Beta builds include public prereleases. Stable builds check for stable releases only. The check sends no show data, credentials or controller details.

When an update appears, select **View release on GitHub** or **Remind me tomorrow**. For an immediate check, open **Admin → Help & updates → Check for Updates**. If GitHub is unavailable, retry later. Download the installer for your computer, back up your setup and quit LumaShow before installing. Existing users on earlier builds must download Beta 7 manually.

## Build and rehearse

Choose **Create Experience**, enter a name, review the URL ID, category and starting template, then select **Create**. This opens setup for that experience.

![Creating a blank Garden Lights experience](images/create.png)

Customize the guest page. Under **Shows**, add a show title and its duration in seconds. Add artwork and a description if desired. Save your changes. You can leave the physical trigger for later.

Use **Preview guest page** to see what visitors will see and **Run 5-second queue test** to rehearse locally. For a published experience, **Go-Live → Simulation → Run simulation** runs a five-second test without opening the guest website or contacting IllumiBot.

Open **Edit Experience** to search, preview, duplicate, edit, publish, unpublish, archive or restore experiences. Choose **QR code** for the guest link. Verify the public page before printing signs.

![Experience library with a draft and a published two-show experience](images/catalog.png)

## Connect IllumiBot

Open **IllumiBot Configuration**. Enter a controller name, local IP address and HTTPS port matching your device. Save, test and compare the certificate fingerprint with the trusted device before approving. LumaShow remembers the approved identity across restarts. If reconnection fails, follow the connection prompt and verify the device before approving any change.

![Playback controller settings with a sample local address and HTTPS port](images/controllers.png)

In IllumiBot Point, open **Settings → Integrations → Webhook Triggers**. Create a **Run a show** trigger for the correct show, save it, enable it and copy its **Address to call**.

In **Edit Experience**, open the matching show under **Shows**. Choose the playback controller, open **Webhook** and enter the full HTTPS POST address. Save and repeat for each physical show. Keep addresses and replacement tokens private.

![Snowfall show editor with duration, playback controller, artwork and individual webhook controls](images/add-show.png)

## Set up the guest website

In **Website & Phone**, enter the domain you own. For example, entering `example.com` suggests `requests.example.com` for guests and `owner.example.com` for optional phone administration. Edit either hostname if needed and save. The same guest address serves every experience, one at a time.

![Permanent guest and owner addresses for a sample domain](images/website.png)

For a Cloudflare Tunnel, run the connector on the LumaShow computer. Add a published application route for your guest hostname. Leave the path and HTTP Host Header override blank. Choose **HTTP** and enter **127.0.0.1:8789**. Check that the connector is healthy. The guest service can be unreachable while offline. Go Live tests the public route during launch.

Keep the desktop administration service and IllumiBot private. Only route the owner hostname after [protecting it with Cloudflare Access](#experimental-phone-dashboard).

### Optional dedicated connector

If your tunnel already runs as a service, leave **Connect my websites** off. The app cannot detect every external connector. Never reuse a tunnel running elsewhere.

For a new, locally managed tunnel, install cloudflared in the standard Homebrew, /usr/local/bin or Windows Program Files/cloudflared directory. Expand **Set up a dedicated local tunnel** and follow the commands. Use the ID of the new tunnel with its local credentials file in your home .cloudflared folder. Use the generated DNS commands only for unused addresses. Do not share credentials. Configure phone protection before connecting the owner address.

LumaShow writes its own routing file. After changing guest addresses or phone access, turn the connector off, save, wait for it to stop, then turn it back on. Update DNS separately. The retry option restarts a stopped process up to five times. Registration alone does not verify a guest website.

## Review guest access

In experience setup, review guest options and availability. Check the time zone and request hours. Set a location boundary and radius in feet if visitors must be nearby. With location checks disabled, anyone with the guest link can request shows during open hours.

### Location from a computer

Choose **Use this device’s location**, then **Use my location** in the default browser. Review and confirm the result in LumaShow within the same session. The temporary local link expires after 90 seconds. If access was denied, check site permissions and system Location Services. Use address entry or a phone if the computer cannot locate you accurately.

## Launch and operate

**Physical playback still needs field testing.** Start with a supervised, non-looping test show of known duration. Keep a way to stop it on the controller. Never use this beta for safety-critical effects.

1. Save the experience and choose **Publish** in setup or the library. Resolve any flagged items. Publishing alone leaves playback unchanged.
2. Open **Go-Live**, select a published experience and review the checklist. Confirm that the queue is empty, the controller is approved, each show has the right trigger and the guest tunnel is running.
3. When ready for real requests, select **Go Live** once. LumaShow verifies the public route and controllers, then enables physical playback and scheduled guest requests. A failed check leaves the experience offline. Resolve the reported issue and retry.

![Go Live button below the experience selector and above the separate simulation controls](images/live-controls.png)

Check the guest link on mobile data before sharing it. **Outside hours** means the experience can be live while requests are closed. A show starts only when requested.

![Winter Lights live with the public website and controllers verified and Take Offline available](images/active.png)

Use **Pause requests** to temporarily close intake. **Lock** protects the dashboard while the show remains live. **Take Offline** prevents new requests and triggers. A show already playing will finish. Resolve waiting requests before switching experiences. After restarting the app, return to Go-Live to launch again.

## Owner security

### Optional Google owner access

On first sign-in, check **Link my Google account after sign-in** before entering
your PIN, or choose **Skip for now**. To link later, open **Admin → Security**.
Enter your current PIN under Google sign-in and select **Link Google account**.
Choose your account in the browser and confirm the email in LumaShow.
Select **Lock** at the top right to lock the dashboard from any section.
Next time, choose **Sign in with Google** or use your PIN offline.
Unlinking ends Google sessions. Resetting a forgotten PIN removes the link.
Keep your recovery key safe. Nothing changes for guests.

Google sign-in is experimental and may be limited to approved test accounts. Optional Google sign-in uses a LumaShow verification service on Cloudflare. It exchanges a temporary authorization code with Google and returns the verified email address and Google account identifier. The service does not store them. LumaShow saves a hash of the identifier locally. Your PIN, shows and controller settings stay on your computer during sign-in.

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
- **Location unavailable** — Allow precise location for the HTTPS site and try again outdoors. Choose **Take Offline** on the computer before changing the boundary.
- **To disconnect** — Turn off phone access in LumaShow and remove only the owner route from the tunnel. Leave the guest route alone.

Cloudflare references — [Protect the owner application](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/), [find your team name](https://developers.cloudflare.com/cloudflare-one/faq/getting-started-faq/), [find the application audience](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/authorization-cookie/validating-json/) and [configure a tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel/).
