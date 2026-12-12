---
title: Custom Domain for Link Tracker
description: Set up your own branded domain for shortened, trackable links in template messages
icon: Link
order: 3
---

# Custom Domain for Link Tracker

By default, shortened links in your template messages use Heltar's domain (e.g. `https://api.heltar.com/aB3xY9`). With a custom domain, your links carry your own brand instead:

```
https://links.yourbrand.com/aB3xY9
```

Branded links look more trustworthy to your customers, which typically improves click-through rates.

You set this up yourself from the dashboard: register the domain, add one DNS record, and the domain goes live on its own a few minutes after the record is found. This guide walks through it, including the DNS mistakes to avoid so it works on the first try.

---

## How the Process Works

| Step | Where     | What happens                                                                 |
| ---- | --------- | ---------------------------------------------------------------------------- |
| 1    | Dashboard | Register your subdomain under **Settings → Template Link Tracker**           |
| 2    | Your DNS  | Add the CNAME record the dashboard shows                                     |
| 3    | Dashboard | The status moves to **Live** by itself and your links start using the domain |

Once the record is visible in DNS, the domain is live within a few minutes. The wait is mostly DNS propagation (minutes to a few hours).

---

## Before You Start

**1. Choose a subdomain — not your main domain.**

Pick a dedicated subdomain that isn't used for anything else, for example:

- `links.yourbrand.com`
- `go.yourbrand.com`
- `wa.yourbrand.com`

Why a subdomain?

- The setup points the **entire hostname** at Heltar. Your main domain (`yourbrand.com`) already serves your website, so it can't be used.
- Root domains technically can't have CNAME records (a DNS standard limitation), and this setup requires CNAMEs.
- A dedicated subdomain means **zero impact** on your website, email, or anything else on your domain.

**2. Make sure the domain exists and the subdomain is unused.**

The domain itself must be registered (bought) already. The subdomain must not already have any DNS records (A, AAAA, or CNAME). If it currently points somewhere, pick a different name.

**3. Know who manages your DNS.**

You'll add one DNS record. Make sure you (or your IT/dev team) can log in to wherever your domain's DNS is managed — GoDaddy, Cloudflare, Namecheap, Route 53, your hosting provider, etc.

---

## Step 1: Register the Domain

1. In the dashboard, go to **Settings → Template Link Tracker**
2. Make sure the link tracking toggle is **ON**
3. Enter your subdomain, e.g. `links.yourbrand.com`
4. Click **Register Domain**

The domain appears below the form with the status **Waiting for DNS** and the CNAME record to add, with a copy button for its **Name** and **Value**.

Nothing changes for your links yet: they keep going out as before until the domain is live.

> [!NOTE]
> Mistyped the domain? Click **Remove domain** and register the right one. A domain can be registered to one account only; if yours shows as registered to another account, contact [support@heltar.com](mailto:support@heltar.com).

---

## Step 2: Add the DNS Record

Add the record in your DNS provider's dashboard, exactly as shown. It points your domain to the link tracker and looks something like:

| Field     | Example value                                         |
| --------- | ----------------------------------------------------- |
| **Type**  | CNAME                                                 |
| **Name**  | `links.yourbrand.com` (often entered as just `links`) |
| **Value** | the address shown in the dashboard                    |

The TLS certificate (what makes your links load over `https://` with a valid padlock) is issued automatically once the record is found. There is no second record to add.

> [!IMPORTANT]
> **Do not delete the record after setup is complete.** Your links are served through it, and the certificate renews through it every year. If it's removed, your links stop working.

### Common Mistakes to Avoid

These cause almost all setup delays. Please double-check each one:

**1. Duplicating your domain in the Name field.**
Most DNS providers (GoDaddy, Namecheap, Hostinger, etc.) automatically append your domain to whatever you type in the Name field. If the dashboard shows the name `links.yourbrand.com`, you usually need to enter only:

```
links
```

If you paste the full name, the record becomes `links.yourbrand.com.yourbrand.com` — which fails silently. (Exception: some providers like AWS Route 53 do want the full name.) **After saving, check that the displayed record matches exactly the Name in the dashboard — no more, no less.**

**2. Cloudflare users: turn the proxy OFF for this record.**
If your DNS is on Cloudflare, the record must be **DNS only** (grey cloud ☁️), not **Proxied** (orange cloud 🟠). Click the cloud icon to toggle it. A proxied record hides the real value and blocks both the certificate and the link setup.

**3. Wrong record type.**
It must be a **CNAME** record — not TXT, not A. If your provider asks for an IP address, you've selected the wrong type.

**4. Using "forwarding" or "redirect" instead of a CNAME.**
Many registrars offer "Domain Forwarding" or "URL Redirect" — that is **not** the same as a CNAME record and will not work.

**5. Other records on the same subdomain.**
The subdomain should have exactly one record: this CNAME. Remove any other A/AAAA/CNAME records on it if your provider allowed you to create them.

**6. Copy-paste errors.**
Use the copy buttons. Watch out for trailing spaces or missing characters. If your DNS provider rejects the trailing dot (`.`) at the end of a Value, it's safe to remove just that final dot.

**7. Not waiting for propagation.**
DNS changes take anywhere from a few minutes to a few hours to become visible (rarely up to 24–48 hours, depending on your provider). You can check whether the record is live at [dnschecker.org](https://dnschecker.org) — select **CNAME**, enter the record Name, and verify the Value shows up.

---

## Step 3: Wait for "Live"

Keep the settings page open, or come back to it later: it checks your DNS every few seconds while it is open (**Check now** checks at once).

When the record is seen it shows **Found** and the status changes to **Setting up** while the certificate is issued. A few minutes later the status changes to **Live** and the business you registered the domain from starts using it for its links. Other businesses in the same account can move to it with **Use for this business**, shown on the domain's card under the domain field (**Switch to this domain** when they already send on another one). The domain a business sends on is marked **In use** and listed first.

If the setup makes no progress for 72 hours, most often because the record is not found, the status changes to **Failed**. Fix the record and click **Register Domain** again to retry; the record to add stays the same.

From now on, when you create a template with a URL button, the URL Type dropdown shows a **Custom domain URL link tracker** option. Select it and your shortened, trackable links use your branded domain.

See [Template Link Tracker](/docs/features/settings/communication#template-link-tracker) for how link tracking and click analytics work in general.

> [!NOTE]
> If your dashboard does not show a DNS record after you register a domain, your deployment sets domains up through support: send your subdomain to your Heltar point of contact or [support@heltar.com](mailto:support@heltar.com) and they will send you the records to add.

---

## Verify It Works

Send yourself a test template that uses the custom domain link tracker and check that:

- The link in the message starts with `https://links.yourbrand.com/`
- Tapping it opens the destination page with no certificate warning
- The click appears in your link analytics (**Integrations → Link Tracker**)

---

## Open Links in Your App

By default a tap on a link opens the phone's browser. If you have a mobile app, links on your custom domain can open **your app directly** instead (iOS universal links and Android app links). Two things have to agree: your domain names the app, and the app names your domain.

**1. Tell Heltar which apps (dashboard).**

In **Settings → Template Link Tracker**, under **Open links in your app**:

- Enter your main website and click **Copy from my website**. If your website already opens your app, its apps are listed with their store names; remove the ones these links should not open.
- Or click **Add manually** and enter the iOS App ID (`<Team ID>.<bundle ID>`, e.g. `ABCDE12345.com.yourbrand.app`) and the Android package name with the SHA-256 fingerprint of its signing certificate.
- Click **Save**.

Once Heltar support has confirmed the domain as yours (ask in the same thread as the domain setup), it serves the two files Apple and Google check:

```
https://links.yourbrand.com/.well-known/apple-app-site-association
https://links.yourbrand.com/.well-known/assetlinks.json
```

**2. Add the domain to your app (your app developers).**

iOS: in Xcode, open **Signing & Capabilities** and add this under **Associated Domains**:

```
applinks:links.yourbrand.com
```

Android: add this to the activity that opens links, in `AndroidManifest.xml`:

```xml
<intent-filter android:autoVerify="true">
  <action android:name="android.intent.action.VIEW" />
  <category android:name="android.intent.category.DEFAULT" />
  <category android:name="android.intent.category.BROWSABLE" />
  <data android:scheme="https" android:host="links.yourbrand.com" />
</intent-filter>
```

The change takes effect once an app version with it is released and installed.

> [!IMPORTANT]
> The app receives the short link (e.g. `https://links.yourbrand.com/aB3xY9`), not the final page. It must request that link and follow the redirect to find the page to show. That request is also what counts the click.

**Does a subdomain need its own entry?** Yes. Matching is by exact host: `links.yourbrand.com` has to be listed itself, even if the app already lists `yourbrand.com`. The exception is an app that lists a wildcard such as `*.yourbrand.com`: it already covers every subdomain, and Android then checks the `assetlinks.json` of the parent domain rather than of the link domain.

---

## FAQ

**Will this affect my website or email?**
No. Only the specific subdomain you chose points to Heltar. Everything else on your domain is untouched.

**Can I use my root domain (`yourbrand.com`)?**
No — it already serves your website, and root domains can't have CNAME records. Use a subdomain.

**Can I change the domain later?**
Yes — register the new subdomain the same way. An account can hold up to 5 link domains. To take a business off a domain, click **Stop using** on the domain's card; its links then go out on the default domain again.

**Can I remove a domain that is already live?**

Yes, with **Remove domain** on its card, once no business sends its links on it any more (the message names the businesses that still do; use **Stop using** in each of them first). Links you already sent on that domain stop opening when it is removed, so do this only for a domain you no longer need, and delete its DNS record afterwards. A domain that support set up for you has no **Remove domain** button; contact [support@heltar.com](mailto:support@heltar.com) for it.

**The domain is live — can I delete the DNS record now?**
No. Keep the CNAME record permanently. Your links are served through it and the certificate renews through it; deleting it breaks your links.

**How long until my links work?**
Typically a few minutes after the DNS record is visible. The pacing depends on how quickly the record is added correctly and propagates.
