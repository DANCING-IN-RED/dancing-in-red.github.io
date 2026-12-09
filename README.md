# dancing-in-red.github.io

The root of **dancinginred.com**: a holding page while the full site is being
built. Just the R logo and one link, "Links", into the link page
(`/linkinbio/`); tapping the R goes there too. It's plain HTML and CSS with no
build step.

```
index.html        the page
404.html          shown by GitHub Pages for any unknown address
assets/site.css   styles (same palette as /linkinbio)
assets/mark.png   pale R logo (transparent)
assets/grain.png  paper grain for the red ground (same as /linkinbio)
assets/icon.png   favicon (red R logo)
assets/apple-touch-icon.png
assets/fonts/     Instrument Sans (SIL Open Font License)
.nojekyll
```

**The blink.** In `index.html` the R logo is the untouched image. Its eye
(the almond-shaped opening) has two lids drawn in the logo's pale colour and
clipped to the eye's outline; at rest they sit outside it, so the logo looks
exactly as drawn. `site.css` closes them for a moment on a 9-second cycle
(one blink, then a double blink). Change the rhythm in the `lid-upper` and
`lid-lower` keyframes. Visitors who ask their device for reduced motion see
the R with its eye open.

To preview it, open `index.html` through any static server, e.g.
`python3 -m http.server` in this folder.

## How it fits with /linkinbio

Both repositories live in the GitHub organization **`DANCING-IN-RED`** (github.com/DANCING-IN-RED):

| Repository | Address now | Address after the domain switch |
|---|---|---|
| `dancing-in-red.github.io` (this one) | dancing-in-red.github.io | dancinginred.com |
| `linkinbio` | dancing-in-red.github.io/linkinbio | dancinginred.com/linkinbio |

GitHub serves an organization's project repositories under the organization
site's domain, so `linkinbio` moves to dancinginred.com automatically.

## Going live: do the steps in this order

**1. Publish on GitHub (dancinginred.com is untouched)**
1. Create the organization `DANCING-IN-RED` and the repositories `dancing-in-red.github.io` and `linkinbio` (empty, no README).
2. Push both. In each repository, go to Settings → Pages → *Deploy from a branch*:
   - this repository: `main` / `/ (root)`
   - `linkinbio`: `main` / `/docs`
3. Check https://dancing-in-red.github.io and https://dancing-in-red.github.io/linkinbio/.
   Put the second one in the Instagram bio if you want to switch from Komi now.

**2. Verify the domain (still nothing visible changes)**
1. In the organization, go to Settings → Pages → *Add a domain*, enter `dancinginred.com`, and GitHub shows a TXT record.
2. Add that TXT record at GoDaddy (DNS for dancinginred.com) and click *Verify*.
   This stops anyone else from claiming the domain on GitHub.

**3. Switch the domain (this replaces GoDaddy's "Launching soon" page)**
1. In this repository, go to Settings → Pages → Custom domain, enter `dancinginred.com` and save. GitHub commits a `CNAME` file.
   **Don't add the CNAME before this step.** As soon as it exists,
   dancing-in-red.github.io (and /linkinbio) redirect to dancinginred.com.
2. At GoDaddy, edit the DNS records:
   - `A` `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` (replacing the current GoDaddy A records)
   - `CNAME` `www` → `dancing-in-red.github.io`
   - **Leave the MX records (ImprovMX) and the SPF TXT record alone.** They handle email for confess@dancinginred.com.
   - GoDaddy may also need its Website Builder site disconnected from the domain, or domain forwarding turned off, before it accepts the new A records.
3. Wait for DNS to update (minutes to a few hours). Then tick *Enforce HTTPS* in Settings → Pages.
4. Update the Instagram bio to https://dancinginred.com/linkinbio.
