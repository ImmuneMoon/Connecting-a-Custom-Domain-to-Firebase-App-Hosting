# Connecting a Custom Domain to Firebase App Hosting

![Firebase App Hosting](https://img.shields.io/badge/Firebase-App%20Hosting-FFCA28?logo=firebase&logoColor=white)
![Cloudflare DNS](https://img.shields.io/badge/DNS-Cloudflare-F38020?logo=cloudflare&logoColor=white)
![Squarespace registrar](https://img.shields.io/badge/Registrar-Squarespace-000000?logo=squarespace&logoColor=white)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey)](LICENSE)

**📄 [Download the PDF](Connecting-a-Custom-Domain-to-Firebase-App-Hosting.pdf)**

## 📖 Overview
**Connecting a Custom Domain to Firebase App Hosting** is a step-by-step guide to publishing a website on Firebase App Hosting under your own domain, written for someone doing it for the first time. It follows the whole process in order:
- a domain registered at Squarespace;
- its DNS moved to Cloudflare, with `www` redirected and HTTPS enforced;
- a Firebase project with sign-in and a database;
- the code published to GitHub;
- an App Hosting backend;
- the domain and a second address connected, with their certificates;
- a live site, tested end to end;
- releases from then on, by pushing to GitHub or from Google Antigravity IDE;
- a Cloudflare API token for your site's server, stored as an App Hosting secret, if your site calls Cloudflare's API.

Every step says where to click and what you should see. The snags that cost hours the first time are written in where they happen: the wrong Squarespace page, records Firebase sees late, the redirect warning that isn't one, the header that decides which address a visitor asked for, and the push that quietly replaces a release made from your computer. They're gathered again in a troubleshooting table.

A Sources section links to the official Squarespace, Cloudflare, Firebase, Google Antigravity and GitHub documentation behind each step.

## ⚠️ Important Notes
* **Turn DNSSEC off before switching nameservers.** If it's still on at Squarespace when Cloudflare takes over, the domain can stop working for a day or more. Section 2.3 covers it.
* **Keep every Firebase record "DNS only" (grey cloud).** An orange cloud on Firebase's records can break certificates, and with the Flexible encryption mode it causes a redirect loop.
* **On App Hosting, your domain arrives in `X-Forwarded-Host`, not `Host`.** Code that reads `Host` works on your own computer and then, live, can't tell your addresses apart. Section 9 covers it.
* **A push replaces a release made from your computer.** With automatic rollouts on, the next push to `main` rolls out what's on GitHub. After a deploy from Antigravity, commit and push the same change. Section 10.3 covers it.
* **The Firebase web config is public; service account keys are not.** Committing the config is normal. A service account key in a repository is a full-power credential, and App Hosting doesn't need one.
* **Private repositories have limited free Actions minutes,** and each run counts as at least a minute. A job every 15 minutes uses more than the free allowance. Section 11 shows the alternative.
* **The Blaze plan is pay-as-you-go.** Set a budget alert (Section 4.2). It emails you; it doesn't stop spending. A **spend cap** does stop it, by pausing the service, which can take your site offline, so set caps high enough (Section 4.2).

## 🚀 How to Use
Download the PDF above, or read on below. Read **Before You Start**, then work through Sections 2 to 8 in order. Most of the time goes on waiting for DNS and certificates, and each wait is a safe place to stop.
- Section 9 is only for a site with more than one address.
- Section 10.2 is only if you also want to release from Google Antigravity IDE.
- Section 11 is only if you use GitHub Actions in a private repository.
- Section 13 is only if your site's server calls Cloudflare's API.
- Section 14 is only if you want jobs run on a schedule by Google Cloud.
- Section 15 is only if you want a plain static page on its own subdomain.

For building the app itself (Firebase setup, emulators, security rules) and setting up Antigravity for Firebase, see the companion guide, [Building Firebase Apps in Google Antigravity IDE](https://github.com/ImmuneMoon/Building-Firebase-Apps-in-Google-Antigravity-IDE).

For sending your site's notices and reminders from your own domain, see [Sending Your App's Emails with Resend](https://github.com/ImmuneMoon/Sending-App-Email-with-Resend).

For letting your site store users' files, see [Private Cloud Storage for a Next.js Site on Firebase App Hosting](https://github.com/ImmuneMoon/Private-Cloud-Storage-for-Firebase-App-Hosting). It uses the same Blaze plan, `apphosting.yaml` and deploys as this guide.

Need a server that keeps connections open, such as a WebSocket server, on an address like `live.example.com`? See [Run a Small Server on Google Cloud Run with a Custom Domain](https://github.com/ImmuneMoon/Cloud-Run-Server-with-a-Custom-Domain). It runs in the same project, with its address in the same Cloudflare DNS.

Selling use of a relay for an app whose users connect to each other over WebRTC? [A Paid TURN Relay with Cloudflare Realtime](https://github.com/ImmuneMoon/TURN-Relay-with-Cloudflare-Realtime) builds on Sections 13 and 14 of this guide.

Putting a portfolio online? [Web Developer Careers, Portfolio and Freelancing](https://github.com/ImmuneMoon/Web-Developer-Careers-Portfolio-and-Freelancing#32-putting-it-online) covers what a portfolio site should show and where to host it.

---

<!-- guide:start -->

A step-by-step guide to publishing a website on **Firebase App Hosting** under your own domain. It starts from a domain registered at **Squarespace**, moves its DNS to **Cloudflare**, puts your code on **GitHub**, and ends with a live site on `https://example.com` (and, if you want one, a second address like `https://app.example.com`) with sign-in working.

It is written for someone who has never done this before. Every step says where to click, what you should see, and what to do when you don't see it. The snags that cost hours the first time are written in where they happen, and gathered again in [Troubleshooting](#16-troubleshooting).

> **Building the app itself?** This guide starts from a working app. For setting up a Firebase app, the emulators, security rules and the App Hosting basics, see the companion guide, [Building Firebase Apps in Google Antigravity IDE](https://github.com/ImmuneMoon/Building-Firebase-Apps-in-Google-Antigravity-IDE).

> **Storing users' files?** Once your site is live, [Private Cloud Storage for a Next.js Site on Firebase App Hosting](https://github.com/ImmuneMoon/Private-Cloud-Storage-for-Firebase-App-Hosting) adds a private bucket with signed upload and download links.

Throughout, replace:

| Placeholder | With |
|---|---|
| `example.com` | your domain |
| `app.example.com` | a second address on the same site, if you want one (skip those steps if not) |
| `your-project-id` | your Firebase project's ID |

## Contents

1. [How the Pieces Fit Together](#1-how-the-pieces-fit-together)
2. [Move Your DNS from Squarespace to Cloudflare](#2-move-your-dns-from-squarespace-to-cloudflare)
3. [Set Up Cloudflare: HTTPS, Encryption and the www Redirect](#3-set-up-cloudflare-https-encryption-and-the-www-redirect)
4. [Create and Prepare the Firebase Project](#4-create-and-prepare-the-firebase-project)
5. [Put Your Code on GitHub](#5-put-your-code-on-github)
6. [Create the App Hosting Backend](#6-create-the-app-hosting-backend)
7. [Connect Your Custom Domains](#7-connect-your-custom-domains)
8. [Test the Live Site](#8-test-the-live-site)
9. [Two Addresses, One Backend: X-Forwarded-Host](#9-two-addresses-one-backend-x-forwarded-host)
10. [Deploying Changes from Now On](#10-deploying-changes-from-now-on)
11. [GitHub Actions on a Private Repository](#11-github-actions-on-a-private-repository)
12. [Signing In the GitHub Command Line](#12-signing-in-the-github-command-line)
13. [Give Your Site a Cloudflare API Token](#13-give-your-site-a-cloudflare-api-token)
14. [Run a Scheduled Job with Cloud Scheduler](#14-run-a-scheduled-job-with-cloud-scheduler)
15. [A Static Site Beside Your App: Firebase Hosting](#15-a-static-site-beside-your-app-firebase-hosting)
16. [Troubleshooting](#16-troubleshooting)
17. [Sources](#17-sources)

---

## Before You Start

You'll need:

- **A domain** you've registered. This guide uses Squarespace (which took over Google Domains); other registrars work the same way, with their own menu names.
- **A website that builds.** A Next.js app in a folder on your computer that runs `npm run build` without errors, tracked with Git.
- **Accounts:** [Cloudflare](https://dash.cloudflare.com/sign-up) (the free plan is enough), a Google account for [Firebase](https://console.firebase.google.com), and [GitHub](https://github.com/signup).
- **[GitHub Desktop](https://desktop.github.com)** installed and signed in.
- **Optional: [Google Antigravity IDE](https://antigravity.google/download),** if you also want to release from your own computer, not only by pushing to GitHub (Section 10).
- **A payment card.** Firebase App Hosting needs Firebase's pay-as-you-go plan (Blaze). A small site usually costs little, and Section 4 sets a budget alert.
- **About two to three hours**, most of it waiting for DNS and certificates. You can stop at any of the waits and come back.

The order matters, so follow the sections in turn:

1. **DNS first**, because changing nameservers can take a while to settle, and it settles while you do the rest.
2. **Firebase next**, since App Hosting needs the Blaze plan before it will create anything.
3. **GitHub before App Hosting**, because App Hosting builds your site from a GitHub repository.
4. **Domains last**, because Firebase can only hand you the records once the backend exists.

---

## 1. How the Pieces Fit Together

If these words are already familiar, skip to [Section 2](#2-move-your-dns-from-squarespace-to-cloudflare).

| Piece | What it does | In this guide |
|---|---|---|
| **Registrar** | Where you rent the domain. Renewals happen here, and it says which nameservers answer for the domain. | Squarespace |
| **Nameservers / DNS host** | The servers that answer "where is example.com?". You manage your **DNS records** here. | Cloudflare |
| **Hosting** | The servers that run your site and answer the visitor's browser. | Firebase App Hosting |
| **Code host** | Where your code lives. App Hosting builds from it (or from your own folder; see Section 10). | GitHub |

When someone visits `https://example.com`:

```
Browser ──"where is example.com?"──▶ Cloudflare's nameservers ──"at this address"──▶ Browser
Browser ──────────────── visits that address ────────────────▶ Firebase App Hosting
```

**DNS records** are the lines in that answer:

| Type | Means | Example |
|---|---|---|
| **A** | "this name is at this IPv4 address" | `example.com → 203.0.113.10` |
| **AAAA** | the same, for an IPv6 address | `www → 100::` |
| **CNAME** | "this name is another name; ask about that one" | `_acme-challenge_abc → abc.authorize.certificatemanager.goog` |
| **TXT** | a line of text, often proof that you own the domain | `fah-claim=…`, `v=spf1 -all` |
| **MX** | where email for the domain goes | (none, if the domain has no email) |

In Cloudflare, each record also has a **proxy status**:

- **Orange cloud, "Proxied":** visitors reach Cloudflare, and Cloudflare passes the request on (or answers it itself, as with the `www` redirect in Section 3).
- **Grey cloud, "DNS only":** Cloudflare only gives out the address, and visitors go straight to your host. **Every Firebase record in this guide is grey.**

**Caching:** a DNS answer, including "there's no such record", is remembered by everyone who asked, for a while. Cloudflare's default for a "no such record" answer is **30 minutes**. That's why something you just added can look missing for a while (see Section 7.4).

---

## 2. Move Your DNS from Squarespace to Cloudflare

You keep the domain registered at Squarespace and keep paying for it there. Only the job of answering DNS questions moves to Cloudflare.

### 2.1 Add the domain to Cloudflare

1. Open your web browser, click in the address bar at the top, type `dash.cloudflare.com`, and press **Enter**. Sign in (unsure of the button's label). Then open **Domains**, and choose **Onboard a domain** (older dashboards say **Add a domain**).
2. Type your domain, `example.com`, with nothing before it: no `www`, no `https://`.
3. Leave the **quick scan for DNS records** on, and continue. Cloudflare says the scan may not find every record. If you know of one it missed (an email record, say), add it by hand before activating.
4. Choose the **Free** plan.
5. Cloudflare now shows the DNS records it found at Squarespace. **Don't press "Continue to activation" yet**: tidy them first (2.2).

### 2.2 Tidy the imported records

A Squarespace domain comes with records pointing at Squarespace's own website servers. Since your site will be on Firebase, remove those, and keep anything to do with email.

Still in Cloudflare, on that list of imported records, **delete** these (they usually have the orange cloud):

| Record | Why it's there |
|---|---|
| Four **A** records for `@` (`198.185.159.144`, `198.185.159.145`, `198.49.23.144`, `198.49.23.145`) | Squarespace's web servers |
| **CNAME `www` → `ext-sq.squarespace.com`** | the same, for `www` |
| **CNAME `_domainconnect`** | lets Squarespace set up other services by itself; not needed once Cloudflare holds your DNS |

**Keep** (these are grey, "DNS only"):

| Record | What it does |
|---|---|
| **TXT `v=spf1 -all`** on `@` | tells other mail servers that nothing sends email from your domain |
| **TXT `_dmarc`** (`v=DMARC1; p=reject; …`) | tells them to reject mail that claims to be from your domain |
| **TXT `_domainkey`** (`v=DKIM1; p=`) | the same idea, for signed mail |
| **MX** records, if any | where your domain's email goes. Keep them if you use email at this domain. |

Together, the three TXT records stop anyone sending fake email "from" your domain when it has no email of its own. If you later add real email, they need changing in the same go (see [Troubleshooting](#16-troubleshooting)).

> **Not sure what a record is?** Leave it, finish the guide, and come back to it. Deleting an email record you need breaks your email; leaving an unused one breaks nothing.

### 2.3 Turn off DNSSEC at Squarespace

DNSSEC signs your DNS answers. The signatures belong to Squarespace's nameservers, so if DNSSEC is still on when you switch to Cloudflare's, the internet sees answers whose signatures don't match, and your domain can **stop working entirely for a day or more**.

1. **Switch to Squarespace** (a separate website), and keep Cloudflare's tab open for 2.4. Press **Ctrl+T** for a new browser tab, go to Squarespace's website, and sign in (unsure of the exact address and the button's label). Go to your Squarespace **Domains** dashboard and open the domain: click its name, `example.com`, in the list.
2. Open **DNS**, then **DNSSEC**.
3. If **DNS Security Extensions** is on, switch it off and **Confirm**. If it was already off, carry on.

Squarespace says it turns DNSSEC off by itself when you switch to custom nameservers (2.4 shows the prompt), so this step is a safety check. Cloudflare's own setup page asks for it too ("Make sure DNSSEC is off"), and it costs nothing to check. You can turn DNSSEC back on later, through Cloudflare, once everything works.

### 2.4 Switch Squarespace to Cloudflare's nameservers

Back in Cloudflare (click its tab at the top of your browser), press **Continue to activation**. Cloudflare shows **two nameservers**, for example `ada.ns.cloudflare.com` and `bob.ns.cloudflare.com`. Yours will have different names; use the ones Cloudflare shows you.

Then **switch back to Squarespace** (click its tab), and keep Cloudflare's tab open to copy the nameservers from:

1. Open the domain, then **DNS**, then **Domain Nameservers**.
2. Choose **Use Custom Nameservers**. Squarespace asks for your password again (and your two-step code, if you use one), then shows a note about DNSSEC. Press **Continue** at each.
3. Enter Cloudflare's two nameservers as **Nameserver 1** and **Nameserver 2**. Remove Squarespace's own four (`nsb1` to `nsb4.squarespacedns.com`) if they're still listed.
4. **Save.** Squarespace shows "Nameservers updated", and says the change can take up to 48 hours. It also warns that Squarespace's own DNS records stop applying and some of its domain features stop working. That's expected: Cloudflare holds your records now.

> **Wrong place:** Squarespace also has a page called **Nameserver registration** with a **Create a host record** button. That's for running *your own* nameservers (like `ns1.example.com`, called glue records). You don't want it. Close it without saving.

### 2.5 Wait for "Active", and check it

The internet usually notices the change within an hour, sometimes much faster. Until Cloudflare does, the domain's status is **Pending Nameserver Update**. Cloudflare checks by itself every so often, and emails you when the domain is **Active**. The Overview page then says **"Your domain is now protected by Cloudflare"**. A free-plan domain that stays pending for 28 days is removed from Cloudflare, so don't leave this step half-done.

You can check from your own computer at any time. In PowerShell on your PC: press the **Windows key**, type `powershell`, and press **Enter**. Then type or paste these, pressing **Enter** after each:

```powershell
Resolve-DnsName example.com -Type NS -Server 1.1.1.1
Resolve-DnsName example.com -Type NS -Server 8.8.8.8
```

- `Resolve-DnsName example.com -Type NS` asks which nameservers answer for your domain (`NS` means nameserver records).
- `-Server 1.1.1.1` asks Cloudflare's public DNS service, and `-Server 8.8.8.8` asks Google's. Two services giving the same answer show the change has spread.

Both should list Cloudflare's two nameservers.

- **Went well:** each command shows rows whose `NameHost` is one of the two `….ns.cloudflare.com` names Cloudflare gave you.
- **Still shows `squarespacedns.com` names:** the change hasn't reached that DNS service yet. Wait half an hour and run it again.
- **An error saying the name doesn't exist:** check the domain is spelled right, with no `www` or `https://`.
- **The window** can be closed afterwards.

On macOS or Linux, in a terminal:

```bash
dig +short NS example.com @1.1.1.1
```

`+short NS` prints only the nameservers, and `@1.1.1.1` asks Cloudflare's DNS service. It should print the same two names.

> **No "Check nameservers now" button?** Some versions of the dashboard don't show one. Just wait for the email or the Overview page to change.

**From now on, every DNS change happens in Cloudflare.** Squarespace's DNS page is ignored while your nameservers point at Cloudflare. Records added there do nothing.

---

## 3. Set Up Cloudflare: HTTPS, Encryption and the www Redirect

### 3.1 Always Use HTTPS

1. Back in Cloudflare (click its tab, or type `dash.cloudflare.com` in your browser's address bar and press **Enter**), open your domain (click `example.com` in your list of domains), then **SSL/TLS**, then **Edge Certificates**.
2. Turn on **Always Use HTTPS**.

This sends `http://` visitors to `https://`. It only affects orange-cloud records; Firebase handles HTTPS itself for the grey ones. If you can't find the switch, the encryption mode (3.2) is set to Off, which hides it.

### 3.2 The encryption mode

When a record has the orange cloud, a visit makes two connections:

1. **Visitor to Cloudflare:** always HTTPS, using Cloudflare's free certificate.
2. **Cloudflare to your host:** the **encryption mode** decides how this second leg works.

| Mode | Cloudflare to your host | Use it? |
|---|---|---|
| Off / **Flexible** | plain HTTP, unencrypted | **No.** With a host that sends HTTP to HTTPS, like Firebase, this causes an endless "too many redirects" loop. It's a classic mistake. |
| **Full** | HTTPS, any certificate accepted | Fine |
| **Full (strict)** | HTTPS, and the certificate must be valid | Best, when your host's certificate is valid, as Firebase's is |
| **Automatic SSL/TLS** (Cloudflare's suggestion) | Cloudflare tests your host, picks the most secure mode that works, and only ever moves up | Fine |

There's also **Strict (SSL-Only Origin Pull)**, which is for paid plans and can be ignored.

To see or change it, in Cloudflare: **SSL/TLS**, then **Overview**. In the newer dashboard, the **Configure** button at the top right offers **Automatic SSL/TLS** or **Custom SSL/TLS**; under Custom you pick the mode. Some accounts haven't been moved to Automatic yet, and see only the list of modes. It is not on the Edge Certificates page.

In this guide **no orange-cloud record points at a real server** (`www` points nowhere; see 3.3), so the mode makes no difference today. Full, Full (strict) or Automatic are all good choices. Avoid Flexible.

### 3.3 Redirect www to your domain

Visitors often type `www.`. Cloudflare can send them on to `example.com` itself, so Firebase never needs to know about `www`.

**Part 1: a stand-in record.** Still in Cloudflare, open **DNS**, then **Records**, then **Add record**:

| Field | Value |
|---|---|
| Type | `AAAA` |
| Name | `www` |
| IPv6 address | `100::` |
| Proxy status | **Proxied** (orange cloud) |
| TTL | Auto |

`100::` is a special address that leads nowhere. Cloudflare answers for `www` itself, so it never needs a real server behind it. This is Cloudflare's own recommendation for a name with no server; an `A` record to `192.0.2.0`, proxied, does the same.

**Part 2: the redirect rule.**

1. Open **Rules**, then **Overview**, then **Create rule**, and choose **Redirect Rule**.
2. Pick the template **Redirect from WWW to Root**. It fills in:
   - **If incoming requests match:** Wildcard pattern, **Request URL** `https://www.*`
   - **Then:** **Target URL** `https://${1}`, status **301**
3. Tick **Preserve query string**, so a link like `www.example.com/sign-in?next=app` keeps the part after `?`.
4. Press **Deploy**.

If Cloudflare warns **"This rule may not apply to your traffic"**, check that the `www` record from Part 1 is there and orange. If it is, choose **Ignore and deploy rule anyway**: the warning can show while the domain is still pending.

**Test it** once the domain is Active. In PowerShell on your PC (press the **Windows key**, type `powershell`, and press **Enter**), use `curl.exe`, not `curl`, which in Windows PowerShell is a different command:

```powershell
curl.exe -sI "https://www.example.com/pricing?x=1"
curl.exe -sI "http://www.example.com/pricing"
```

`curl.exe` asks a web address for a page, as a browser would. `-s` hides its progress meter, and `-I` asks for the headers only (the status line and `Location:`), not the page itself.

The first should answer `301 Moved Permanently`, with `Location: https://example.com/pricing?x=1`. The second should give a 301 to `https://www.example.com/pricing`, and from there the rule takes over.

- **Went well:** each answer's first line has `301`, and its `Location:` line shows where it leads, as above.
- **Nothing at all:** curl couldn't reach the address (`-s` hides its error). The domain may not be Active yet, or `www` may be in its first half hour (see below). Wait, then run it again.
- **The window** can be closed afterwards.

> **Right after the domain turns Active,** `www` can show as "doesn't exist" for up to half an hour, even with the record correct. Cloudflare is still switching the newly active domain on. Wait, then test again.
>
> **`http://www…` gives error 522?** Always Use HTTPS (3.1) isn't on yet: the rule only matches `https://`.

---

## 4. Create and Prepare the Firebase Project

### 4.1 Create the project

1. **Switch to the Firebase console** (a separate website): press **Ctrl+T** for a new browser tab, type `console.firebase.google.com` in the address bar, and press **Enter**. Sign in with your Google account if it asks. Then choose **Create a project**.
2. **Name** it, accept the terms, and continue.
3. **The project ID** appears under the name. It's permanent, and visitors see it: Google's sign-in window says *"to continue to **your-project-id**.firebaseapp.com"*. Firebase may add characters to make it unique (like `mysite-1a2b3`). Edit it now if you want a cleaner one; you can't later.
4. Two optional steps follow: **Gemini in Firebase**, and **Set up Google Analytics**. Skip Analytics if you don't want analytics on your site. You can add it later, under **Project settings**, **Integrations**.
5. Press **Create project**.

### 4.2 Upgrade to the Blaze plan, and set a budget

App Hosting needs a project on the pay-as-you-go Blaze plan, and won't create anything on the free Spark plan. Blaze still includes no-cost allowances (for example, some bandwidth each month), so a small site with little traffic usually costs little.

1. In the Firebase console, choose **Upgrade** (near the plan name, "Spark", at the bottom of the left menu) and pick **Blaze**.
2. Create or choose a Google Cloud **billing account**, and add your card.
3. **Set a budget alert**, for example $10 a month. The upgrade offers one. To add one later: **Settings**, then **Usage and billing**, then **Details & settings**, then **Budget alerts**. Or, in the Google Cloud console (a separate website: press **Ctrl+T**, type `console.cloud.google.com` in the address bar, and press **Enter**), click the search box at the top of the page and search for **Budgets**. Either way you reach **Budgets & caps**, once called **Budgets & alerts**. Its first page asks which billing account, then offers **Go to budgets and alerts page**.

**Check for an existing budget before making one.** The upgrade may already have made a project-wide monthly budget, with alerts at several percentages. That budget covers every Google service the project uses, including ones you add later.

Budgets and spend caps behave differently:
- **A budget only emails you.** It never stops anything.
- **A spend cap pauses its service** when the cap is reached. Firebase may have made some for you, such as **Generated spend cap (Firebase Console)** rows for Cloud Run and other services. App Hosting runs your site on Cloud Run, so a Cloud Run cap that's reached **takes your site offline**.

**Set each cap high enough that normal growth never reaches it,** while a runaway bill is still stopped. One setup raised Firebase's generated $100 Cloud Run cap to $1,000:
1. On **Budgets & caps**, in the Google Cloud console, choose the **Generated spend cap (Firebase Console)** row for Cloud Run. The list may only show which service a row is for once you expand its project; the edit page says it.
2. Under **Amount**, change **Target amount**, and **Save**. Leave **Spend cap enforcement** on.

The row then shows the spend so far against the new cap, and **Configured**.

### 4.3 Turn on sign-in

If your site has accounts:

1. Back in the Firebase console, open **Security**, then **Authentication**, and press **Get started**.
2. **Sign-in method** tab:
   - **Email/Password:** enable it and **Save**. Inside it, **Email link (passwordless sign-in)** is a second switch: turn it on only if your site offers sign-in links by email.
   - **Google:** enable it. It asks for a **support email** to show in the sign-in window.
3. **Settings** tab, then **Authorized domains:** press **Add domain** and add `example.com`. Google sign-in, and links in sign-in emails, won't work on your domain without it.
   - **`localhost` isn't authorized by default** in projects created since April 2025. Add it too if you sign in while testing on your own computer.
   - You only need the addresses where people sign in. A second address that never shows a sign-in form doesn't need adding.

For Google sign-in on your own domain, a **pop-up** sign-in (`signInWithPopup` in Firebase's web SDK) works without extra setup. A **redirect** sign-in on a custom domain needs extra steps; see Firebase's redirect best-practices page in [Sources](#17-sources).

#### Sign-in links (no password)

A sign-in link lets someone type only their email. Firebase emails them a one-time link, and opening it signs them in. To offer it:

1. In the Firebase console, in **Security**, **Authentication**, **Sign-in method**, open **Email/Password**.
2. Make sure **Email/Password** itself is enabled: sign-in links need it.
3. Turn on **Email link (passwordless sign-in)** too, and **Save**.
4. Check that your domain is in **Authorized domains** (step 3 above). The link brings people back to a page on your site, and Firebase only sends them to an authorized domain.

In your code, with Firebase's web SDK, it has two halves:

```js
import { sendSignInLinkToEmail, isSignInWithEmailLink, signInWithEmailLink } from 'firebase/auth';

// 1. Send the link. The address it returns to must be on an authorized domain.
await sendSignInLinkToEmail(auth, email, {
  url: 'https://example.com/sign-in',
  handleCodeInApp: true, // must be true: the sign-in finishes on your page
});
localStorage.setItem('emailForSignIn', email); // so this browser needn't ask again

// 2. Back on /sign-in, when the visitor opens the link:
if (isSignInWithEmailLink(auth, window.location.href)) {
  let email = localStorage.getItem('emailForSignIn');
  if (!email) email = askTheVisitorForTheirEmail(); // opened on another device
  await signInWithEmailLink(auth, email, window.location.href);
  localStorage.removeItem('emailForSignIn');
}
```

Points from Firebase's page:
- **Never put the email in the link's address** to skip asking for it. Firebase warns that this can let someone else's session be slipped in. Keep it in the browser, as above, and ask when it isn't there.
- **A link sign-in confirms the email address,** like Google sign-in does.
- **Completing it tidies the account:** if the same email had an unconfirmed password, that password is removed, and older sessions on the account end.
- **Links expire and work once.** An old or used link gives an "invalid" or "expired" error; send a new one.
- **Web sites are unaffected by the Dynamic Links shutdown** (August 2025), which changed sign-in links for mobile apps only. Leave out the old `dynamicLinkDomain` setting. `linkDomain` is only needed if you've set up custom link domains on Firebase Hosting.

Firebase sends account emails (confirming an address, resetting a password) from `noreply@your-project-id.firebaseapp.com`. Tell people to check their spam folder the first time.

### 4.4 Create the database

If your site uses Cloud Firestore:

1. In the Firebase console, open **Databases & Storage**, then **Firestore**. Some consoles show it under **Product categories**, with a **NoSQL** step on the way.
2. **Create database.** If it asks for an edition, keep the default (Standard).
3. Choose **production mode**. It starts by refusing every read and write from browsers, which is the safe start. Your own rules open what you need.
4. **Choose a location near you and your visitors.** It can't be changed later.

Production mode's default rules stay until you deploy your own with the Firebase CLI (`firebase deploy --only firestore:rules`). App Hosting rollouts don't deploy rules; see the companion guide's rules sections.

### 4.5 Register a web app, and put its config in apphosting.yaml

1. In the Firebase console, open **Project settings** (the gear icon), then **General**, then **Your apps**, and choose the **Web** icon (`</>`).
2. Give it a nickname. **Don't** tick "Also set up Firebase Hosting": you're using App Hosting, which is a different product.
3. **Register app.** Firebase shows a `firebaseConfig` like this:

   ```js
   const firebaseConfig = {
     apiKey: "AIza…",
     authDomain: "your-project-id.firebaseapp.com",
     projectId: "your-project-id",
     storageBucket: "your-project-id.firebasestorage.app",
     messagingSenderId: "123456789012",
     appId: "1:123456789012:web:abcdef123456"
   };
   ```

**This config is not a secret.** Firebase's own words are that it "is considered public": it reaches every visitor's browser anyway. What protects your data is your security rules and your server code (and, if you add it, App Check), not hiding these values. It's normal to commit them. For extra care, Google Cloud lets you restrict the API key to Firebase's own APIs.

If the config includes a `measurementId`, that's Google Analytics. Leave it out if you don't want analytics.

A common way to give these to a Next.js app on App Hosting is the `env` section of **`apphosting.yaml`**, at the root of your repository. Edit it on your PC, in your project's folder: open the folder in your code editor, and open `apphosting.yaml` at the top level of the folder (if there isn't one, create a file with that name there).

```yaml
runConfig:
  maxInstances: 1

env:
  - variable: NEXT_PUBLIC_FIREBASE_API_KEY
    value: AIza…
  - variable: NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN
    value: your-project-id.firebaseapp.com
  - variable: NEXT_PUBLIC_FIREBASE_PROJECT_ID
    value: your-project-id
  - variable: NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET
    value: your-project-id.firebasestorage.app
  - variable: NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID
    value: "123456789012"
  - variable: NEXT_PUBLIC_FIREBASE_APP_ID
    value: 1:123456789012:web:abcdef123456
```

- The `NEXT_PUBLIC_` prefix tells Next.js to put a value into the browser's code at build time. Your code then reads it as `process.env.NEXT_PUBLIC_FIREBASE_API_KEY`, written out whole.
- Put the number in quotes, as shown, so YAML keeps it as text.
- **Real secrets never go in this file as values.** Keys for a payment provider or webhook secrets go in Cloud Secret Manager, and `apphosting.yaml` refers to them with `secret:` instead of `value:`.
- Each entry can also say when it's needed, with `availability:` `BUILD` and/or `RUNTIME`. Without it, both.
- **Another way:** App Hosting also gives your build the linked web app's config automatically, as `FIREBASE_WEBAPP_CONFIG`. Some setups read that instead. The explicit `NEXT_PUBLIC_` values above are the plainest to follow.

---

## 5. Put Your Code on GitHub

App Hosting builds your site from a GitHub repository, so your code needs to be on GitHub, on the branch App Hosting will watch: usually `main`.

### 5.1 Make sure nothing secret is in it

Before publishing, check that your `.gitignore` (in your project's folder on your PC) keeps out anything private. Open it in your code editor, from your project's folder, as in 4.5. For example:

```gitignore
# secrets and local settings: never committed
.env
.env.*
*.pem
*.key
service-account*.json
*-adminsdk-*.json

# dependencies and builds
node_modules/
.next/
```

A Firebase **service account key**, a JSON file with `"type": "service_account"` in it, is a full-power credential. It must never be in a repository. App Hosting doesn't need one: it runs as its own Google account.

### 5.2 Publish the folder you already have

> **Common mistake:** creating a *new, empty* repository in GitHub Desktop, in a different folder. Your code isn't in it. Publish the folder your code is already in.

1. Open GitHub Desktop, the app on your PC: press the **Windows key**, type `GitHub Desktop`, and press **Enter**. Then choose **File**, then **Add local repository**, and choose your project's folder.
   - If it says the folder isn't a Git repository, choose **create a repository** there instead.
2. **Is your work on `main`?** At the top, **Current branch** shows the branch.
   - If your work is on another branch, switch to **main**, then choose **Branch**, then **Merge into current branch**, pick your branch, and merge. If `main` has nothing of its own since, this is a simple **fast-forward**, with nothing to resolve.
3. The **Changes** tab may show *"no local changes"*. That's fine: publishing sends your **commits** (the History tab), not loose files.
4. Press **Publish repository** at the top. Give it a name, keep **Keep this code private** ticked if you want it private, and publish.

From now on, after each commit, the same button says **Push origin**.

---

## 6. Create the App Hosting Backend

A **backend** is App Hosting's name for one deployed site, built from one repository and branch.

Before you start, make sure your repository has a **lock file** (`package-lock.json` for npm) committed. App Hosting builds with `npm run build`, and the build fails without one.

1. Back in the Firebase console (console.firebase.google.com), open **Hosting & Serverless**, then **App Hosting**, and press **Get started**, or **Create backend**. If it asks you to upgrade first, that's the Blaze plan from 4.2.
2. **Choose a primary region:** one near your Firestore location.
3. **Connect to GitHub:**
   - A GitHub window opens; allow pop-ups for the Firebase console if nothing appears.
   - GitHub asks you to **install the Firebase GitHub app**. Choose **Only select repositories**, pick your repository, and press **Install**, or **Install & Authorize**.
   - Firebase may ask to give its connection service (Developer Connect) a Secret Manager role, to keep the GitHub connection's token. Allow it.
   - Back in Firebase, choose the repository from the list. If it isn't there, the link beside the list opens the GitHub app's settings, where you can add it.
4. **Deployment settings:**
   - **Root directory:** `/`, unless your app lives in a subfolder of the repository.
   - **Live branch:** `main`.
   - **Automatic rollouts:** on, as it is by default. Every push to `main` then deploys by itself. You can turn this off later, if you'd rather choose when to release (Section 10.3).
5. **Name your backend:** a short name, for example `my-site`. It becomes part of the backend's own address.
6. **Runtime environment:** the newest Node.js is chosen for you. Keep it, or pick the version you build with. Automatic base image updates let Google patch the system under your app by itself.
7. **Web app:** link the web app from 4.5, rather than creating a new one.
8. **Environment variables and secrets,** if the screen offers them: leave both empty if your `apphosting.yaml` already has the values (4.5). Two copies only drift apart.
9. Press **Finish and deploy**.

The console may show these steps in a slightly different order or wording; the choices are the same.

The first **rollout** builds and starts your site. It usually takes 5 to 10 minutes; watch it in the backend's **Rollouts** tab, until the newest rollout shows that it succeeded (unsure of the exact wording). App Hosting also reports each rollout on GitHub, as a check beside the commit.

**If the rollout succeeds,** the backend has its own address:

```
https://my-site--your-project-id.REGION.hosted.app
```

Copy it from the backend's page in the Firebase console (unsure where on the page it shows), paste it into your browser's address bar, and press **Enter**: that's your live site, before the custom domain. Test it now (Section 8's checks work on it too).

**If the rollout fails,** open it and follow its link to the **build log**. The error is near the end, in red. A build that fails on App Hosting usually fails the same way on your own computer: run `npm ci`, then `npm run build`, there first (in PowerShell, in your project's folder).

- **To open PowerShell there:** in File Explorer, open your project's folder, click in the address bar at the top, type `powershell`, and press **Enter**. A PowerShell window opens in that folder.
- `npm ci` installs exactly the package versions in `package-lock.json`, as App Hosting does. It empties and refills the `node_modules` folder.
- `npm run build` builds the site, as App Hosting does.
- **Went well:** both finish without an error, back at the prompt.
- **An error:** it's usually the same one as in the build log. Fix it, then commit and push (10.1) for a new rollout.
- **The window** can be closed once it's back at the prompt.

---

## 7. Connect Your Custom Domains

### 7.1 Add each domain in Firebase

1. In the Firebase console (console.firebase.google.com), open your backend: **Hosting & Serverless**, then **App Hosting**, then **View** on your backend (for example `my-site`). Open the **Settings** tab, then **Add custom domain**.
2. Type `example.com`.
3. If there's a box to **redirect** to another domain, leave it **unticked**. That's only for a domain that should forward somewhere else. You've already handled `www` in Cloudflare (3.3).
4. Continue, and keep **Connect a new domain** selected.
   - **Migrate a domain** is for a domain that's already serving a live site somewhere else. It moves it without downtime, in two steps (prepare the domain, then direct it to App Hosting).
   - A domain with nothing on it yet, like ours after Section 2, is a new domain.
5. Repeat for `app.example.com`, if you want a second address. Section 9 shows how your code tells the two apart.

Each domain now shows **Needs setup**, with a list of records.

### 7.2 The records, and how they go into Cloudflare

For each domain, Firebase usually gives three records:

| Firebase shows | What it's for |
|---|---|
| **A** `example.com` → an IP address | where Firebase's servers are |
| **TXT** `example.com` → `fah-claim=…` | proves you own the domain |
| **CNAME** `_acme-challenge_…example.com` → `….authorize.certificatemanager.goog` | lets Google issue the HTTPS certificate |

**Switch to Cloudflare** (a separate website): click its tab, or press **Ctrl+T**, type `dash.cloudflare.com` in the address bar, and press **Enter**. Keep Firebase's page open in its own tab to copy from. Open your domain (click `example.com` in your list of domains), and add each one under **DNS**, then **Records**, then **Add record**:

| Field | What to enter |
|---|---|
| **Type** | as Firebase says |
| **Name** | `@` for your bare domain; `app` for `app.example.com`; for the CNAME, everything **before** `.example.com` (for example `_acme-challenge_a1b2c3d4e5f6`) |
| **Content / Target / Value** | copied exactly from Firebase, **using its copy buttons**. One wrong character and it won't work. |
| **Proxy status** | **DNS only** (grey cloud), for every one |
| **TTL** | Auto |

**Why grey:** an orange-cloud record answers with Cloudflare's addresses instead of Firebase's. Firebase's check then sees the wrong address, and can't prove the domain or issue its certificate. (Firebase's own pages don't mention Cloudflare's proxy, but this is what happens.)

Some details:
- **Cloudflare adds `.example.com` to the Name itself.** If you paste the full name, it usually trims it. Check the list afterwards for a doubled name, like `app.example.com.example.com`.
- **The same CNAME for both domains?** Firebase may give your bare domain and your subdomain the **identical** `_acme-challenge` record, because one certificate can cover both. Add it **once**.
- **Several TXT records on one name are fine.** Your new `fah-claim` TXT sits beside your `v=spf1 -all` record. Keep both.
- **A trailing dot** on the CNAME's target (`….goog.`) is fine either way.
- **Leave the TXT and the `_acme-challenge` CNAME in place** after verification. Firebase checks the TXT again later, and needs the CNAME every time the certificate renews.
- **One address per name.** Firebase's docs say to remove any **AAAA** record, and any other A or CNAME record, on a name you connect. After Section 2 there should be none on `@`, but check.

Example, for both domains:

| Type | Name | Content | Proxy |
|---|---|---|---|
| A | `@` | the IP Firebase shows | DNS only |
| TXT | `@` | `fah-claim=…` (from the `example.com` screen) | DNS only |
| A | `app` | the IP Firebase shows | DNS only |
| TXT | `app` | `fah-claim=…` (from the `app.example.com` screen) | DNS only |
| CNAME | `_acme-challenge_…` | `….authorize.certificatemanager.goog` | DNS only |

If Firebase lists any records to **remove**, read them before removing anything. Never remove your email records (2.2) because of this step.

### 7.3 Verify

Back in Firebase (click its tab), press **Verify records** for each domain. Records Firebase has seen disappear from its list.

### 7.4 "DNS changes not yet detected"

Firebase often sees some records at once (typically the TXT) and others late (the A and the CNAME). The likely reason: Firebase looked those names up the moment you added the domain, before the records existed, and the "nothing here" answer is remembered for **30 minutes** (see the caching note in [Section 1](#1-how-the-pieces-fit-together)).

Check that your records are right, from your own computer, in PowerShell (press the **Windows key**, type `powershell`, and press **Enter**):

```powershell
Resolve-DnsName example.com -Type A -Server 1.1.1.1
Resolve-DnsName app.example.com -Type A -Server 8.8.8.8
Resolve-DnsName example.com -Type TXT -Server 1.1.1.1
Resolve-DnsName _acme-challenge_a1b2c3d4e5f6.example.com -Type CNAME -Server 1.1.1.1
```

- Each line asks one public DNS service (`1.1.1.1` is Cloudflare's, `8.8.8.8` is Google's) for one record: `-Type A` the address, `-Type TXT` the `fah-claim` line, and `-Type CNAME` the certificate record. Use your own `_acme-challenge_…` name, as Firebase shows it.
- **Went well:** each answer shows the value Firebase gave you: the IP address in the `IPAddress` column, the `fah-claim=…` text in `Strings`, and the `….authorize.certificatemanager.goog` name in `NameHost`.
- **An error saying the name doesn't exist, or a different value:** recheck that record in Cloudflare (7.2): its Name, its value, and the grey cloud. An orange cloud shows Cloudflare's addresses in place of Firebase's.
- **The window** can be closed afterwards.

If they answer with Firebase's values, **there's nothing to fix: wait.** Pressing Verify again won't speed it up. If a record is still missing in Firebase **an hour** after it answers correctly everywhere, remove the domain in Firebase and add it again, so it asks afresh.

### 7.5 The certificate

In the Firebase console, each domain moves through **Needs setup**, **Pending** and **Minting Certificate**, to **Connected**. Minting usually takes up to a few hours, and Firebase says it can take up to 24. Once it says **Connected**, `https://example.com` serves your site.

> **CAA records:** if your domain has any CAA records (they say which companies may issue certificates for it), they must allow both `letsencrypt.org` and `pki.goog`, or Firebase can't get a certificate. If you have none, any company may, and there's nothing to do.

---

## 8. Test the Live Site

### 8.1 From the command line

In PowerShell on your PC (press the **Windows key**, type `powershell`, and press **Enter**), again with `curl.exe`. As in 3.3, `-s` hides the progress meter and `-I` asks for the headers only:

```powershell
curl.exe -sI https://example.com/
curl.exe -sI http://example.com/
curl.exe -sI "https://www.example.com/about?x=1"
curl.exe -sI https://app.example.com/
```

| Request | Should answer |
|---|---|
| `https://example.com/` | `200` |
| `http://example.com/` | `301`, to `https://example.com/` (Firebase does this) |
| `https://www.example.com/about?x=1` | `301`, to `https://example.com/about?x=1` (Cloudflare does this) |
| `https://app.example.com/` | whatever your app serves there (see Section 9) |

- **Went well:** each answer's first line has the number in the table, and each `301` has a `Location:` line showing where it leads.
- **Nothing at all, for an address:** curl couldn't reach it (`-s` hides the error). Check the domain shows **Connected** in Firebase (7.5), then try again.
- **The window** can be closed afterwards.

A browser's **private window** (**Ctrl+Shift+N** in Chrome and Edge, **Ctrl+Shift+P** in Firefox) is a good second test: it has no cached pages or sign-ins.

### 8.2 Sign in for real

1. In your browser, click in the address bar, type `https://example.com`, and press **Enter**. Open wherever your sign-in page is, and **create an account**.
   - With email and password: open the confirmation email (from `noreply@your-project-id.firebaseapp.com`; check spam), click its link, then sign out and sign in again. A sign-in made *before* confirming still carries "not confirmed".
   - With Google: the email counts as confirmed straight away. If the Google window says the domain isn't authorized, add it in the Firebase console, under Authentication's **Authorized domains** (4.3).
2. Check that your site shows you as signed in.

**If your server code uses Firebase Admin** (for example to make session cookies, or read Firestore on the server), App Hosting runs it as its own Google account, without any key file. If signing in works in the browser but the server still treats you as signed out, look in the backend's logs for a **permission** error. The usual fix is giving App Hosting's account (`firebase-app-hosting-compute@your-project-id.iam.gserviceaccount.com`) the roles it's missing on the **IAM** page of the Google Cloud console (console.cloud.google.com: type `IAM` in the search box at the top), such as **Firebase Authentication Admin** or **Cloud Datastore User**. Give only what the error names.

---

## 9. Two Addresses, One Backend: X-Forwarded-Host

Skip this section if your site has only one address.

One backend can answer several domains, for example `example.com` for the site and `app.example.com` for a separate part of it. Your code has to tell them apart, and on App Hosting there's a catch:

> **On App Hosting, the `Host` header is App Hosting's own address, not your domain.** The domain the visitor typed arrives in **`X-Forwarded-Host`**. On your own computer, a dev server sends your domain in `Host`. So code that reads `Host` alone works locally and then, live, never recognises your second domain: every address gets the main site.

A Next.js example that sends `app.example.com` to its own part of the app. In Next.js 16 the file is `proxy.ts` in `src/` or the project root; before 16 it was `middleware.ts`, exporting `middleware`:

```ts
import { NextResponse, type NextRequest } from 'next/server';

// The address the visitor asked for: X-Forwarded-Host on App Hosting, Host on a dev server.
// If X-Forwarded-Host holds several entries, the LAST is the one App Hosting added;
// an earlier one could have been sent by the visitor.
function visitorHost(request: NextRequest): string {
  const forwarded = (request.headers.get('x-forwarded-host') ?? '')
    .split(',').map((h) => h.trim()).filter(Boolean);
  const host = forwarded.length ? forwarded[forwarded.length - 1] : (request.headers.get('host') ?? '');
  return host.toLowerCase().split(':')[0]; // without the port
}

export function proxy(request: NextRequest) {
  if (visitorHost(request) === 'app.example.com') {
    const url = request.nextUrl.clone();
    url.pathname = `/app-area${url.pathname}`; // an internal route that serves the second address
    return NextResponse.rewrite(url);
  }
  return NextResponse.next();
}

export const config = { matcher: ['/((?!_next/static|_next/image).*)'] };
```

**To test it on your own computer,** in PowerShell, add the names to the dev server's address. Browsers send `*.localhost` to your own machine:

```powershell
curl.exe -s -o NUL -w "%{http_code}`n" -H "Host: localhost:3000" -H "X-Forwarded-Host: app.example.com" http://127.0.0.1:3000/
```

This needs your site running on your computer, at `localhost:3000`, in another window (unsure of your project's start command; Next.js projects usually use `npm run dev`). Run the line above in a second PowerShell window (press the **Windows key**, type `powershell`, and press **Enter**).

- `-H "Host: localhost:3000"` and `-H "X-Forwarded-Host: app.example.com"` send the two headers App Hosting would send for your second address.
- `-o NUL` throws the page away, and `-w "%{http_code}`n"` prints only its status code, then a new line.
- **Went well:** `200`: the page answered.
- **`404`:** the route the proxy rewrites to (`/app-area` in the example) doesn't exist in your app yet.
- **`000`:** nothing answered at port 3000. Start your site, then run it again.
- **The window** can be closed afterwards. Keep your site's own window open while you test.

**And on the live site, check it can't be fooled.** A visitor-sent header shouldn't switch addresses:

```powershell
curl.exe -sI -H "X-Forwarded-Host: app.example.com" https://example.com/
```

That should still give your main site. `-H` adds a fake `X-Forwarded-Host` header, as any visitor could.

- **Went well:** the same status line and headers as for `curl.exe -sI https://example.com/` without the header (8.1).
- **A different answer:** the visitor's header may have switched addresses. Check your code reads the last `X-Forwarded-Host` entry, as `visitorHost` does.
- **The window** can be closed afterwards.

**Caching:** App Hosting's CDN keeps cached pages per address. Pages that differ by address should still never be cached for long. Next.js marks its prebuilt pages cacheable for a long time, so give anything the second address serves `Cache-Control: no-store` (or `no-cache`). If the second address ever served the wrong page and you fix it, check it in a private window after the next rollout.

**The visitor's IP address: X-Forwarded-For.** You need it for per-visitor rate limits, and for allowing only a payment provider's addresses to call your webhook. Like the domain, it arrives in a header, and where it sits in that header depends on the platform.

On Firebase App Hosting (a Google load balancer and CDN in front of Cloud Run), one site found the header arrives as:

`[anything the visitor sent,] VISITOR, <site front-end IP>, <Google IP>`

So **the visitor is the third entry from the end.** Google's load-balancer docs describe only one entry after the client, which was wrong here. **On Cloud Functions (2nd gen), the caller is the last entry:** another site proved that live, when every real webhook got through its allowlist on the first try and a request from a developer's computer was refused. Anything in front of the visitor's entry can be faked by the visitor, so never read from the front.

```ts
// lib/caller-ip.ts: the visitor's IP address, from the X-Forwarded-For header.
// On Firebase App Hosting the visitor was the THIRD entry from the end:
//   [anything the visitor sent,] VISITOR, <site front-end IP>, <Google IP>
// Other platforms differ (one on Cloud Functions found the visitor LAST), so prove
// the position on yours before relying on it.
const VISITOR_POSITION_FROM_END = 3;

// Returns null rather than guessing when the header is shorter than expected.
export function callerIp(forwardedFor: string | null): string | null {
  const entries = (forwardedFor ?? '')
    .split(',')
    .map((entry) => entry.trim())
    .filter(Boolean);
  if (entries.length < VISITOR_POSITION_FROM_END) return null;
  return entries[entries.length - VISITOR_POSITION_FROM_END];
}
```

**Get it wrong, and it fails quietly:** a webhook IP allowlist refuses every delivery with 403, and per-visitor rate limits become one bucket shared by everyone.

**Prove the position on your own site** before relying on it:
1. In your site's code, add a temporary route that logs only the header's **number of entries** and the **entry it chose**, never the whole header.
2. Find your own public IP address. In PowerShell: `Invoke-RestMethod https://api.ipify.org`. It asks a free service which address your connection comes from, and prints it (four numbers with dots, or a longer IPv6 address).
3. Call the route twice: once plainly, and once with a fake header, `curl.exe -s -H "X-Forwarded-For: 203.0.113.7" https://example.com/<your-test-route>`. `-H` adds the fake header, as an attacker could. Replace `<your-test-route>` with your route's path.
4. **Went well:** the chosen entry is your real IP both times, and never `203.0.113.7`. Then remove the route.
   - **Keep one log line for good:** whenever your site refuses a request by its address, log the address it picked. A wrong choice then shows up at once.
5. **The window** can be closed afterwards.

---

## 10. Deploying Changes from Now On

You can release a change in two ways. Use either one, or both:

| | **Push to GitHub** (10.1) | **Release from Antigravity** (10.2) |
|---|---|---|
| What gets built | the latest commit on `main`, on GitHub | the folder on your computer, as it is now |
| What starts it | a push, by itself | you, or Antigravity's agent, running `firebase deploy` |
| What you need | GitHub Desktop | Google Antigravity IDE and the Firebase CLI |

Either way, App Hosting builds your site in the cloud in the same way, and the newest rollout becomes the live site. Section 10.3 shows how the two ways fit together.

**Before each release,** run your build and tests locally. A broken build never replaces the live site: the rollout fails, and the previous one keeps serving.

### 10.1 Push to GitHub

With automatic rollouts on (Section 6), **every push to `main` deploys.**

1. Change your code, and commit in GitHub Desktop (press the **Windows key**, type `GitHub Desktop`, and press **Enter**): in the **Changes** tab, type a short description in the **Summary** box at the bottom left, and press **Commit to main**.
2. Press **Push origin**.
3. App Hosting starts a rollout within a minute or so. Watch the backend's **Rollouts** tab in the Firebase console, or the check beside the commit on GitHub (github.com, in your repository's list of commits).

If you work on a separate branch, it reaches the live site only when it's merged into `main` and pushed (5.2, step 2).

**Confirm the new version is live.** Have your site serve a small `version.json`, such as `{"version":"1.4.2"}`, with the version written in at build time. Then, in PowerShell on your PC (press the **Windows key**, type `powershell`, and press **Enter**), ask for it until it changes. Change `1.4.2` to the version you just pushed, and `https://example.com` to your site. Paste the whole block at once, and press **Enter** if it doesn't start by itself:

```powershell
$want = '1.4.2'
$site = 'https://example.com'
$deadline = (Get-Date).AddMinutes(10)
do {
    $url = "$site/version.json?t=$([DateTime]::UtcNow.Ticks)"
    try { $live = (Invoke-RestMethod $url).version }
    catch { $live = $null }
    if ($live -eq $want) { break }
    Start-Sleep -Seconds 15
} while ((Get-Date) -lt $deadline)
if ($live -eq $want) { "Live: $want" }
else { "Still $live after 10 minutes. Check the rollout." }
```

- `$want` is the version you're waiting for, and `$site` your site's address.
- The `do { … } while` loop asks for `version.json` every 15 seconds (`Start-Sleep -Seconds 15`), for up to 10 minutes (`$deadline`).
- `try { … } catch { … }` keeps it going if one request fails.
- The last two lines print whether it went live.

The `?t=` part makes each request new, so a cached answer can't fool it. On one site, a push showed up live about 150 to 210 seconds later.

- **Went well:** `Live: 1.4.2`.
- **`Still 1.4.1 after 10 minutes`:** the rollout hasn't finished or has failed. Check the backend's **Rollouts** tab in the Firebase console.
- **The window:** keep it open while it waits. Closing it, or pressing **Ctrl+C**, only stops the checking, not the rollout.

### 10.2 Release from Antigravity

[Google Antigravity IDE](https://antigravity.google/download) is Google's code editor with an AI agent built in. From it, you can send the folder on your computer straight to App Hosting with the Firebase CLI, or ask the agent to do it. It goes to the same backend, so your domains (Section 7) keep working.

#### Set up once

1. **Open your project's folder** in Antigravity: the same folder you published in Section 5. (Unsure of the menu name; in most code editors it's **File**, then **Open Folder**.)
2. **Open a terminal** in Antigravity: press `` Ctrl+` `` (`` Cmd+` `` on a Mac).
3. **Install the Firebase CLI**, and check its version. Firebase's steps for Antigravity ask for 15.10.0 or later:

   ```bash
   npm install -g firebase-tools
   firebase --version
   ```

   `npm install -g firebase-tools` installs the Firebase CLI for your whole computer (`-g` means global, not just this folder). `firebase --version` prints the version you now have.
   - **Went well:** a version number, `15.10.0` or higher.
   - **`firebase` is not recognized, or command not found:** open a new terminal and try `firebase --version` again (see [Troubleshooting](#16-troubleshooting)).
   - **The terminal:** keep it open. The next steps use it.

4. **Sign in.** Run `firebase login`, and sign in, in the browser that opens, with the Google account that owns your Firebase project. Then run `firebase projects:list`: your project should be in the list.
   - `firebase login` signs the CLI in to your Google account. It may first ask whether Firebase may collect usage and error reports (unsure of the exact wording): either answer works, and **No** sends nothing.
   - **Went well:** it says `Success! Logged in as`, then your email address.
   - `firebase projects:list` lists the Firebase projects that account can use, with their IDs.
5. **Link the folder to your backend:**

   ```bash
   firebase init apphosting
   ```

   `firebase init apphosting` sets up this folder to deploy to App Hosting. Answer its questions:
   - **"Are you ready to proceed?"** It may ask this first (unsure whether it always does). **Yes** goes on; **No** stops without changing anything.
   - **Project:** choose **Use an existing project**, and pick yours.
   - **Create or link:** choose **Link to an existing backend**, and pick the backend from Section 6 (for example `my-site`). Don't create a new one: your domains are on this one.
   - **Root directory:** `/`, the same as in Section 6.
   - **"File apphosting.yaml already exists. Overwrite?":** answer **No**, the default. Yes replaces your settings from 4.5 with a blank template.

   **Went well:** it ends with `Firebase initialization complete!`.

   This writes two small files: `firebase.json`, which says which backend to deploy to, and `.firebaserc`, which says which project. Neither holds a secret, so commit both.

The companion guide, [Building Firebase Apps in Google Antigravity IDE](https://github.com/ImmuneMoon/Building-Firebase-Apps-in-Google-Antigravity-IDE), covers this setup in more detail in its Sections 1 and 2. That includes install problems on Windows, and giving the agent Firebase's skills and tools.

#### Deploy from the terminal

In Antigravity's terminal, in your project's folder:

```bash
firebase deploy --only apphosting
```

- **The first time,** the CLI says your backend is linked to a repository on GitHub, and asks **"Are you sure you want to deploy your local source?"** Answer **Yes**. It saves your answer in `firebase.json` (`"alwaysDeployFromSource": true`), so it won't ask again.
- **Watch it** in the terminal, and in the Firebase console, in the backend's **Rollouts** tab, where the new rollout appears. A deploy from your folder takes about as long as one from GitHub.
- **`--only apphosting` sends just the site.** A plain `firebase deploy` also deploys everything else that `firebase.json` lists, such as Firestore rules.
- **Went well:** it finishes without an error and returns to the prompt, and the new rollout appears in the **Rollouts** tab.
- **`Skipping deployment of backend(s)`, or permission denied (403):** see [Troubleshooting](#16-troubleshooting).
- **The terminal:** keep it open until it's back at the prompt.

What gets sent:
- **Your folder as it is on your disk,** including changes you haven't committed or pushed.
- **Not the files your `.gitignore` lists.** The `.gitignore` from 5.1 keeps `.env` files and keys out of the upload, too.
- **Your `apphosting.yaml`,** so the build gets the same settings as a rollout from GitHub.

The first deploy from your computer, in a region, sets up a storage bucket for the uploads. That needs a project **Owner**. If you created the project, that's you. After that, Editors can deploy too.

#### Or ask the agent

Antigravity's agent can run the same deploy for you. It knows Firebase's steps best with Firebase's agent skills installed (see the companion guide's Section 2).

1. In Antigravity, open the **Agent** pane. If it's hidden, click the **Toggle Agent** icon at the top of the window.
2. Ask it to publish, and name your backend, so it doesn't make a new one:

   > *Publish my app to my existing App Hosting backend `my-site`. Don't create a new backend.*

3. The agent asks before it runs `firebase deploy`. Read the command it shows you, then choose **Yes**.
4. Check the result in the Firebase console, in the backend's **Rollouts** tab, not only in the chat.

Keep Antigravity set to ask you before it runs commands. A setting that runs every command without asking (**Turbo**, or **Always Proceed**) also lets the agent change your live site without asking.

#### Start a rollout from GitHub by hand

This builds a branch or a commit that's already on GitHub, without a new push. It's useful when automatic rollouts are off, or to rebuild the live site from the same commit.

- **In the Firebase console:** open **Hosting & Serverless**, then **App Hosting**, and press **View** on your backend. Choose **Create rollout**, pick the branch (`main`), then pick the latest commit, or an earlier one by its ID. Press **Create**.
- **From Antigravity's terminal:**

  ```bash
  firebase apphosting:rollouts:create my-site --git-branch main
  ```

  It builds the `main` branch of the backend `my-site`, from GitHub. For an earlier commit, use `--git-commit` and the commit's ID instead. With neither, it asks you which branch. **Went well:** `Successfully created a new rollout!`.

A rollout like this builds what's on GitHub, not what's in your folder. Push first.

### 10.3 How the two ways fit together

**The newest rollout is the live site,** whichever way it started. So:

- **A push replaces a deploy from your folder.** With automatic rollouts on, the next push to `main` rolls out what's on GitHub. Anything you deployed from your folder, but never pushed, disappears from the live site.
- **After a deploy from your folder, commit and push the same change.** Then GitHub matches the live site, and the next push keeps your change.
- **A deploy from your folder changes no settings.** Your backend stays linked to GitHub, and automatic rollouts stay as they were.

**Should automatic rollouts stay on?**

- **Yes, if pushing is how you mostly release.** It's the simplest: every push releases, and every live version is a commit on GitHub. Use Antigravity for the odd release you need before you push, then push the same change straight after.
- **No, if you want to choose when each release happens.** Pushes then only store your code on GitHub. You release with **Create rollout**, from GitHub, or with `firebase deploy --only apphosting`, from your folder.

To change it, in the Firebase console: open your backend, then **Settings**, then **Deployment**, and turn automatic rollouts off (or back on). The same page changes the live branch.

**Which to use when:**

| You want to | Use |
|---|---|
| Release every change, with nothing extra to do | A push to `main`, with automatic rollouts on (10.1) |
| Release from your computer, before you push or without pushing | `firebase deploy --only apphosting`, or the agent (10.2); then commit and push |
| Release at a time you choose | Automatic rollouts off, then **Create rollout** when you're ready |
| Rebuild the live site without a new commit | **Create rollout**, with the latest commit |
| Undo a bad release | A rollback (10.4) |

### 10.4 Undo a bad release

- **Fastest: roll back.** In the Firebase console, open the backend's **Rollouts** tab. Open the three-dot menu on an earlier rollout (the one for the last release that worked: find it by its commit message or its time), choose **Roll back to this build**, and confirm. It reuses that build as it was, without building again.
- **Or rebuild an older commit.** Choose **Create rollout**, then **Earlier commit**, and enter the commit's ID (in GitHub Desktop's **History** tab, right-click the commit and choose **Copy SHA**). This builds the old code again, with today's settings and secrets.

Then fix or revert the code on GitHub too. With automatic rollouts on, the next push to `main` rolls out again, on top of your rollback.

**A rollout can fail even when the build worked.** One push's rollout failed with code 13, "The service has encountered an internal error. Please try again later", although its build log ended with `DONE`. No new version went live, so the site kept serving the previous one and nothing broke.
- **How you notice:** `version.json` still shows the old version 10 minutes or more after a push (10.1), and the backend's **Rollouts** tab shows the newest rollout as failed.
- **Retrying that rollout doesn't work.** It's refused with `BUILD_FAILED`, because the failed rollout can't be reused.
- **The fix:** build and roll out the same commit afresh. In PowerShell on your PC (press the **Windows key**, type `powershell`, and press **Enter**), using the commit's full ID:

```powershell
firebase apphosting:rollouts:create <backend-id> --git-commit <full-commit-id> `
    --force --project <project-id>
```

- `<backend-id>` is your backend's name (for example `my-site`), and `<project-id>` your project's ID.
- `<full-commit-id>` is the commit's full ID: in GitHub Desktop's **History** tab, right-click the commit and choose **Copy SHA**.
- `--force` skips the command's confirmation question **(unsure)**.
- The backtick (`` ` ``) at the end of the first line carries the command on to the next line.
- **Went well:** `Successfully created a new rollout!`. The site was live a few minutes later; check with the loop in 10.1.
- **`Failed to authenticate, have you run firebase login?`:** run `firebase login` (10.2), then try again.
- **The window** can be closed once it's back at the prompt. The build carries on in the cloud.

### 10.5 Ship a feature switched off

You can release a feature before it's ready, switched off, and turn it on later. Put the switch in `apphosting.yaml`, in your project's folder, as a plain value:

```yaml
env:
  - variable: NEXT_PUBLIC_FEATURE_FRIENDS
    value: "off"
```

- **A switch the build reads is fixed when the site is built.** That includes every `NEXT_PUBLIC_` value, and anything a page built ahead of time reads. So turning it on means changing the value and rolling out again, not just editing a setting.
- **To try it on your own computer,** in PowerShell, build again with the switch set. Running the old build with a new value changes nothing:

```powershell
$env:NEXT_PUBLIC_FEATURE_FRIENDS = 'on'
npm run build
npm start
```

- **Run it in your site's project folder** (`cd` there first if you opened a new window). To open PowerShell there: in File Explorer, open your project's folder, click in the address bar at the top, type `powershell`, and press **Enter**. A PowerShell window opens in that folder.
- `$env:NEXT_PUBLIC_FEATURE_FRIENDS = 'on'` sets the switch for this window only, forgotten when it closes. `npm run build` builds the site with it, and `npm start` runs that build on your computer.
- **Went well:** the build ends without errors, and `npm start` says it's ready on a local address such as `http://localhost:3000`, where the feature shows.
- **The build fails:** the error is near the end of the output. Fix it before you push.
- **The window:** keep it open while you test, because closing it stops `npm start`. Close it when you're done: the switch stays set in that window, and the next build you run there would include the feature. To stop `npm start` without closing, press **Ctrl+C**.
---

## 11. GitHub Actions on a Private Repository

Skip this unless you run GitHub Actions workflows (automated jobs) in your site's repository.

### 11.1 Watch the minutes

On GitHub's free plan, **public** repositories' Actions are free. **Private** repositories get a monthly allowance of minutes, 2,000 at the time of writing, and **each run counts as at least a whole minute**.

A scheduled job that runs every 15 minutes is 96 runs a day, about **2,880 minutes a month**: over the free allowance, even if each run takes ten seconds.

| Schedule | Runs a month | Minutes used (at least) |
|---|---|---|
| every 15 minutes | ~2,880 | ~2,880 |
| every 30 minutes | ~1,440 | ~1,440 |
| hourly | ~720 | ~720 |
| daily | ~30 | ~30 |

**Better than a frequent schedule:** have the event itself start the job. If what you're waiting for happens in **another repository**, for example a release published in a public repository, that repository can tell yours the moment it happens.

### 11.2 Let one repository wake another (repository_dispatch)

A workflow is a `.yml` file in the repository's `.github/workflows` folder.

**In your private repository**, the receiving workflow listens for a named event, with a daily check as a safety net and a manual button:

```yaml
on:
  repository_dispatch:
    types: [upstream-release]
  schedule:
    - cron: '17 6 * * *'   # once a day, in case a ping is missed
  workflow_dispatch:        # a "Run workflow" button in the Actions tab
```

- `repository_dispatch` with `types: [upstream-release]` runs the job when the other repository sends a ping named `upstream-release`.
- `schedule` with `cron: '17 6 * * *'` runs it once a day, at 06:17 UTC.
- `workflow_dispatch` adds a **Run workflow** button in the **Actions** tab.

Treat the ping as a wake-up call only. Have the job read whatever it needs from the source itself, rather than trusting anything the ping carries.

**In the other repository**, a workflow sends the ping:

```yaml
name: Tell the site

on:
  release:
    types: [published]

permissions: {}

jobs:
  notify:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - name: Wake the site's workflow
        env:
          TOKEN: ${{ secrets.SITE_DISPATCH_TOKEN }}
        run: |
          curl -fsS -X POST \
            -H "Accept: application/vnd.github+json" \
            -H "Authorization: Bearer $TOKEN" \
            -H "X-GitHub-Api-Version: 2022-11-28" \
            https://api.github.com/repos/OWNER/SITE-REPO/dispatches \
            -d '{"event_type":"upstream-release"}'
```

The `curl` command asks GitHub's API to send the `upstream-release` ping to your site's repository, using the token from 11.3. `-fsS` makes the step fail, with an error message, if GitHub refuses. Replace `OWNER/SITE-REPO` with your account name and your site's repository name.

- **Trigger it only on events you control**, like `release`. Never `pull_request_target`, or anything else a stranger's fork could start: the token can write to your site's repository.
- `permissions: {}` gives the workflow's own built-in token nothing it doesn't need.
- A release published on GitHub's website, or with your own token, starts this workflow. One published by another workflow, using its built-in `GITHUB_TOKEN`, doesn't.

### 11.3 The token

1. On GitHub: open your web browser, click in the address bar at the top, type `github.com`, press **Enter**, and sign in if it asks. Click your picture, then **Settings**, then **Developer settings**, then **Personal access tokens**, then **Fine-grained tokens**, then **Generate new token**.
2. Fill it in:
   - **Name:** for example *Site release ping*.
   - **Expiration:** up to a year. Put a reminder in your calendar to renew it.
   - **Resource owner:** you.
   - **Repository access:** **Only select repositories**, then just your **site's** repository.
   - **Permissions:** under Repository permissions, **Contents: Read and write**. That's what GitHub requires to send a dispatch. "Metadata: Read" is added by itself; leave everything else alone.
3. **Generate token** and copy it. GitHub shows it **only once**. Leave that page open until step 5.
4. In a new tab (**Ctrl+T**), type `github.com` in the address bar, press **Enter**, and open the **other** repository (the one sending the ping) by its name. Open **Settings**, then **Secrets and variables**, then **Actions**, then **New repository secret**. Name it `SITE_DISPATCH_TOKEN` and paste the token into **Secret**, then press **Add secret**.
5. Close the tab that showed the token (step 3).

Keep the token **only** in that secret. Don't paste it into chats, notes or files.

### 11.4 If your workflow commits or opens issues

A workflow that pushes to the repository or opens issues needs permission, and new personal repositories start **read-only**. On GitHub (github.com), in your site's repository, open **Settings**, then **Actions**, then **General**, then **Workflow permissions**, choose **Read and write permissions**, and save. Then give each workflow only what it uses, with a `permissions:` block (for example `contents: write` and `issues: write`).

**Test it:** in the **Actions** tab, pick the workflow, then **Run workflow**. A green run means it works.

---

## 12. Signing In the GitHub Command Line

The GitHub CLI (`gh`) is handy for checking runs, settings and issues without screenshots. To sign it in, in PowerShell on your PC (press the **Windows key**, type `powershell`, and press **Enter**):

```powershell
gh auth login
```

`gh auth login` starts the sign-in. If PowerShell says `gh` is not recognized, the GitHub CLI isn't installed yet (see its manual in [Sources](#17-sources)). Answer its questions:

1. **Where do you use GitHub?** GitHub.com (the public GitHub, not a company's own GitHub server)
2. **Preferred protocol?** HTTPS (how Git talks to GitHub; it needs no SSH key)
3. **Authenticate Git with your GitHub credentials?** Yes (Git then uses this sign-in when you push, without asking for a password)
4. **How would you like to authenticate?** Login with a web browser (rather than pasting a token)

It shows a one-time code (like `ABCD-1234`) and opens GitHub in your browser; press **Enter** when it asks. Paste the code, sign in if asked, and press **Authorize**. Check it with `gh auth status`, which should say you're logged in to `github.com` with your account. The window can be closed afterwards: the sign-in is kept.

Useful afterwards:

```powershell
gh run list -R OWNER/SITE-REPO -L 5
gh api repos/OWNER/SITE-REPO/actions/permissions/workflow
```

- `gh run list -R OWNER/SITE-REPO -L 5` lists the five latest Actions runs in that repository (`-R` names the repository, `-L` the number).
- `gh api …/actions/permissions/workflow` shows its workflow permissions setting (11.4).
- Replace `OWNER/SITE-REPO` with your account name and repository name.

---

## 13. Give Your Site a Cloudflare API Token

Some sites call Cloudflare's API from their own server. For example, a site that sells use of a relay may read Cloudflare's account analytics to see how much each customer used, and stop at a monthly cap. That needs a Cloudflare API token that can do only what the site needs, stored as an App Hosting secret so it never sits in your code. [A Paid TURN Relay with Cloudflare Realtime](https://github.com/ImmuneMoon/TURN-Relay-with-Cloudflare-Realtime) builds that relay.

These steps make a read-only analytics token. The notes mark the places where the dashboard no longer matches older instructions.

### 13.1 Create the token

Cloudflare has two kinds of token:
- **A user token** acts on your behalf. These steps make one.
- **An account token** belongs to the account itself, so it keeps working if you leave the account. They're under **Manage account**, then **Account API tokens**. Not every Cloudflare product supports them yet; Cloudflare's account-token page lists which do.

1. Open the Cloudflare dashboard's home page: in your browser's address bar, type `dash.cloudflare.com`, press **Enter**, and sign in if it asks. Click the **person icon** at the top right, then **Settings**. That opens a **User settings** panel.

   > **Looking for My Profile, then API Tokens?** Older instructions still name that menu, but it's gone. This is the way in now.

2. Choose **API credentials**, then **API tokens**, then **Create token** at the top right.

   > **No Create Custom Token button?** Older instructions mention one. There's no such step any more: the form below is one page, with no list of templates first.

3. Fill in the form:
   - **Token name:** say what it's for, for example `relay-analytics`.
   - **Policies:** choose **Start from scratch**, then **Start with an Account policy**.
   - **Include:** this starts as **All accounts**. Narrow it to your one account.
   - **Search for permission groups:** type **Account Analytics**, and tick **Read**.
   - **Token expiration:** this starts as **No expiration**. See "Which expiry?" below.
   - **Client IP address filtering:** leave it empty. The site calls Cloudflare from its host's servers, not from one fixed address of yours.
4. Choose **Continue to summary**, then create the token.

Cloudflare shows the token **only once**. Leave that page open for now (13.5 says when to close it), and don't paste the token into chats, notes or files. You copy it from this page in 13.3. Do the next steps in a **new browser tab** (**Ctrl+T**) and in PowerShell, so the token's page stays open.

**Which expiry?** Both choices are reasonable; pick on purpose:
- **No expiration** is what this setup used. The site uses this read-only token to enforce a monthly usage cap, and an expired token would stop the cap **without any warning**. A token that can only read analytics does little harm if it leaks, and you can still delete it at any time.
- **An end date,** such as **1 year**, suits a token that can change things. Put a reminder in your calendar to replace it before it runs out (13.6).

### 13.2 Find your account ID

Many of Cloudflare's API addresses include your account ID. In a new browser tab (**Ctrl+T**), type `dash.cloudflare.com` in the address bar and press **Enter**, so the token's page stays open. Click the **person icon** at the top right, then **Copy account ID**. You can also press **Ctrl+K** and search for *Copy account ID*, or find it in R2's **Account Details** box.

### 13.3 Store them as App Hosting secrets

Save the token, and the account ID too, as App Hosting secrets. In PowerShell on your PC, in your site's project folder, run this once for each. To open PowerShell there: in File Explorer, open your project's folder, click in the address bar at the top, type `powershell`, and press **Enter**. A PowerShell window opens in that folder. Run each line on its own, and answer its questions before the next:

```powershell
firebase apphosting:secrets:set cloudflare-api-token --project <project-id>
firebase apphosting:secrets:set cloudflare-account-id --project <project-id>
```

`firebase apphosting:secrets:set` makes a secret in your project's Secret Manager, under the name you give it (`cloudflare-api-token`), and asks for its value. `--project` says which Firebase project. For the first command, copy the token from Cloudflare's token tab (13.1); for the second, copy the account ID again (13.2).

It asks for the value first, then, when it creates the secret, three questions, in this order (Firebase CLI 15.29):

1. **The value.** The prompt hides what you type.

   > **Ctrl+V often pastes nothing here.** The command then fails with HTTP 400, **"Secret Payload cannot be empty".**

   Paste with a **single right-click** instead, then press **Enter**. The empty try still created the secret, so if it failed, run the same command again, paste with a right-click, and accept adding a **new version**.
2. **"Is this secret for production or only local testing?"**
   - **Production** (the default): for your live site. It goes on to the next two questions.
   - **Local testing only:** for running the site on your own PC with the emulators. It asks instead for the email addresses of the people who may read the secret, and offers to add it to `apphosting.emulator.yaml`. Your live site can't read it. Chose it by mistake? Run `firebase apphosting:secrets:grantaccess cloudflare-api-token --backend <backend-id>`.
3. **"To use this secret, your backend's service account must be granted access. Would you like to grant access now?"**
   - **Yes:** your site can read the secret. With one backend, it doesn't ask which: it grants that one.
   - **No:** your site can't read it until you run `grantaccess` as above. A build that uses it fails until then.
   - **With several backends,** it asks instead whether to grant access to all of them, or which of their service accounts to choose (**Space** to tick, **Enter** to confirm).
4. **"Would you like to add this secret to apphosting.yaml?"**
   - **Yes:** your site uses the secret from its next deploy. It edits the `apphosting.yaml` of the project in the folder you're in. If there's none, it asks where to keep one, then which environment variable name to use.
   - **No:** your repository already names the secret, or a later commit will add it on purpose. Until then the secret is saved, but unused.
   - **It skips this question** if that `apphosting.yaml` already names the secret.


Then it prints how to give more people or backends access later, with `firebase apphosting:secrets:grantaccess cloudflare-api-token`. Its hint says `--email`, but the command's own option is `--emails` **(unsure whether both work)**; `--backend <backend-id>` is the same in both.

- **Went well:** it ends with `Successfully set IAM bindings on secret cloudflare-api-token` (or the account ID's name), and returns to the prompt.
- **`HTTP Error: 400, Secret Payload cannot be empty`:** nothing was pasted. Run it again and paste with a right-click (step 1).
- **The window** can be closed once it's back at the prompt. The value went straight to Secret Manager; nothing is left in the window.

**Check the backend can read the secret, after every `secrets:set`.** If the first try failed at the empty paste, it stopped before granting access, and the second run only added a version. **The command asks its questions only when it creates the secret.** If the secret already exists, from an earlier try or made some other way, it only adds the new value, and grants nothing. That's the likely reason one `secrets:set` once skipped every question with no failure at all **(unsure)**, so check after every `secrets:set`. In one setup, that showed up much later: the next build failed with code 9, "Error resolving secret version ... Please ensure the secret exists ... and that your App Hosting backend has access". Check now:

```powershell
gcloud secrets get-iam-policy cloudflare-api-token --project <project-id>
```

It lists who may read the secret, without showing the secret.

- **Went well:** the list includes the App Hosting service accounts (their addresses include `firebase-app-hosting` or `firebaseapphosting`).
- **They're missing:** grant access, then roll out again:

```powershell
firebase apphosting:secrets:grantaccess cloudflare-api-token --backend <backend-id> `
    --project <project-id>
```

- It lets your backend (`<backend-id>`, its name, for example `my-site`) read the secret. The backtick at the end of the first line carries the command on to the next line.
- **Went well:** `Successfully set IAM bindings`.
- **The window** can be closed afterwards.

If your repository doesn't name them yet, add them to `apphosting.yaml` yourself:

```yaml
env:
  - variable: CLOUDFLARE_API_TOKEN
    secret: cloudflare-api-token
  - variable: CLOUDFLARE_ACCOUNT_ID
    secret: cloudflare-account-id
```

The account ID names your account rather than unlocking it, so it could also be a plain `value:`. Keeping both as secrets keeps them together.

- **Read them only in server code,** as `process.env.CLOUDFLARE_API_TOKEN`. Never give the token a `NEXT_PUBLIC_` name, which would send it to every visitor's browser.
- **The next rollout picks them up.** Push to `main`, or deploy (Section 10).
- **Made a secret some other way,** such as in the Google Cloud console? Give the backend access with `firebase apphosting:secrets:grantaccess cloudflare-api-token --backend <backend-id>`.

**A secret your site makes up itself,** such as a key for signing its own tokens, never needs pasting or showing. Generate it into a temporary file, store it with `--data-file`, and delete the file. Run it in PowerShell, from your home folder rather than your project's, so nothing can edit your `apphosting.yaml` (press the **Windows key**, type `powershell`, and press **Enter**; a new window starts in your home folder):

```powershell
Set-Location ~
$file = Join-Path $env:TEMP ([guid]::NewGuid().ToString() + '.txt')
$bytes = [byte[]]::new(32)
[System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
[IO.File]::WriteAllText($file, [Convert]::ToBase64String($bytes))
try {
    firebase apphosting:secrets:set my-signing-key --project <project-id> `
        --data-file $file
}
finally {
    Remove-Item $file
}
```

- `Set-Location ~` moves to your home folder.
- `$file = …` makes a random file name in your temporary folder.
- The next two lines fill 32 bytes with random values from Windows' secure generator.
- `WriteAllText` saves them to the file as text (Base64).
- `--data-file $file` reads the value from that file, so you never see or paste it. Replace `my-signing-key` with your secret's name, and `<project-id>` with your project's ID.
- `finally { Remove-Item $file }` deletes the file even if the command fails. `Remove-Item` deletes it outright; it doesn't go to the Recycle Bin.
- **It asks the same questions as above:** **Production**, **Yes** to granting access, and **No** to adding it to `apphosting.yaml` if your repository already names it, or will in a separate commit.
- **Went well:** `Created new secret ...`, `Created new secret version .../versions/1`, and `Successfully set IAM bindings`.
- **Check it:** `gcloud secrets versions list my-signing-key --project <project-id>` shows version `1` as `enabled`.
- **Running `firebase apphosting:secrets:grantaccess` afterwards is harmless** if access was already granted. It prints the same `Successfully set IAM bindings`.
- **The window** can be closed afterwards. The value was never shown, and the file is already deleted.

### 13.4 Check each value was saved

In PowerShell, this shows the secret's versions without showing the value:

```powershell
firebase apphosting:secrets:describe cloudflare-api-token --project <project-id>
```

It lists the secret's versions and their states.

- **Went well:** the newest version's state is **ENABLED**.
- **Says the secret isn't found:** check the name and `--project` match the ones you used in 13.3.
- **The window** can be closed afterwards.

### 13.5 Test the stored token, then close Cloudflare's page

Test with the value read back from the secret store, not a fresh paste. A pass then proves the saved value itself is right. In PowerShell on your PC, this uses the Google Cloud CLI (the [Cloud Run guide](https://github.com/ImmuneMoon/Cloud-Run-Server-with-a-Custom-Domain) installs it); run `gcloud auth login` first if it asks you to sign in.

```powershell
$token = gcloud secrets versions access latest `
    --secret cloudflare-api-token --project <project-id>
$headers = @{ Authorization = "Bearer $token" }
try {
    Invoke-RestMethod 'https://api.cloudflare.com/client/v4/user/tokens/verify' `
        -Headers $headers | Select-Object -ExpandProperty result
}
finally { Remove-Variable token, headers }
```

- `gcloud secrets versions access latest` reads the newest saved value into `$token`, without printing it.
- `$headers` puts it in the `Authorization` header, as Cloudflare's API expects.
- `Invoke-RestMethod` asks Cloudflare's token-check address about it, and `Select-Object -ExpandProperty result` shows just the answer.
- `finally { Remove-Variable token, headers }` clears the token from the window, even if the check fails.
- **Went well:** a `status` of **active**.
- **An error such as `(400) Bad Request` or `(401) Unauthorized`:** Cloudflare refused the stored token, so it was saved wrong or in part. Save it again (13.3) and test again.
- **`Reauthentication failed. cannot prompt during non-interactive execution`:** run `gcloud auth login` in a normal PowerShell window, then test again. Closing that window later doesn't sign you out.
- **The window** can be closed afterwards: `Remove-Variable` has already cleared the token from it.

For an account token, use `https://api.cloudflare.com/client/v4/accounts/<account-id>/tokens/verify` instead, because the address above only checks user tokens.

**When to close Cloudflare's token page:** only after this test passes. Nothing else needs it, and Cloudflare never shows that token again.

**Last step: once the test passes, close the tab that showed the token.**

**Closed it too early, and the test fails?** Nothing is lost:
1. In Cloudflare's **API tokens** list, delete the token.
2. Create a new one the same way (13.1).
3. Back in PowerShell, save it again with `firebase apphosting:secrets:set cloudflare-api-token`, pasting with a right-click, and test again.

### 13.6 Replace the token later

When a token expires or leaks: make a new one in Cloudflare (13.1), run `firebase apphosting:secrets:set cloudflare-api-token` again in PowerShell and accept a new version, roll out, test (13.5), and only then delete the old token in Cloudflare.

---

## 14. Run a Scheduled Job with Cloud Scheduler

Section 11 runs scheduled jobs with GitHub Actions. **Cloud Scheduler**, in the same Google project as your site, is the other way: it calls an address on your site on a schedule, such as every 15 minutes, and signs each call so your site knows it's really the scheduler.

These steps set up one job with the Google Cloud CLI (`gcloud`); the [Cloud Run guide](https://github.com/ImmuneMoon/Cloud-Run-Server-with-a-Custom-Domain) installs it. None of them needs a particular folder.

**Why the terminal rather than the console:** the commands are exact, and their output shows every setting, so you can check the job afterwards. The Cloud console's **Cloud Scheduler** page works too.

**In PowerShell on your PC (press the **Windows key**, type `powershell`, and press **Enter**), sign in first, if `gcloud` asks you to:**

```powershell
gcloud auth login
```

`gcloud auth login` signs the Google Cloud CLI in to your Google account.

- **Went well:** your browser opens; sign in with the project owner's Google account. The window then shows `You are now logged in as [...]` and `Your current project is [...]`.
- **Closing the window doesn't sign you out.** The sign-in is kept for later windows.
- **If a later command says `Reauthentication failed. cannot prompt during non-interactive execution`,** run `gcloud auth login` again in a normal PowerShell window.

### 14.1 Make a service account for the job

The job signs each call with an **OIDC token** belonging to a service account. The account needs **no roles**: it only signs.

```powershell
gcloud iam service-accounts create watch-job-caller `
    --display-name "Signs the watch job's calls" --project <project-id>
```

It makes a service account (a Google account for a program) named `watch-job-caller`, with a readable name (`--display-name`), in your project. The backtick at the end of the first line carries the command on to the next line.

- **Went well:** `Created service account [watch-job-caller].`, with its email address.
- **Says it already exists:** you made it before. Carry on.
- **`PERMISSION_DENIED`:** you're signed in as an account that can't manage the project. Sign in as its Owner (`gcloud auth login`).
- **The window** can be closed afterwards.

**Give each job its own service account and audience.** A job that reuses another job's caller can end up tied to that other job's feature switch, and turning one on would force the other on too.

### 14.2 Turn on Cloud Scheduler

```powershell
gcloud services enable cloudscheduler.googleapis.com --project <project-id>
```

It switches on the Cloud Scheduler service for your project.

- **Went well:** after a few seconds it says the operation finished successfully, or returns to the prompt with no error if it was already on.
- **The window** can be closed afterwards.

### 14.3 Create the job, then pause it straight away

```powershell
gcloud scheduler jobs create http watch-job --location us-east4 `
    --schedule "*/15 * * * *" --time-zone UTC `
    --uri https://example.com/api/jobs/watch --http-method POST `
    --oidc-service-account-email watch-job-caller@<project-id>.iam.gserviceaccount.com `
    --oidc-token-audience https://example.com/api/jobs/watch `
    --attempt-deadline 120s --max-retry-attempts 1 --project <project-id>
gcloud scheduler jobs pause watch-job --location us-east4 --project <project-id>
```

- `jobs create http watch-job` makes a job named `watch-job` that calls a web address. `--location us-east4` is the Google region it lives in.
- `--schedule` and `--time-zone` say when it runs.
- `--uri` and `--http-method POST` say which address it calls, and how.
- `--oidc-service-account-email` and `--oidc-token-audience` say which account signs each call, and for which address.
- `--attempt-deadline 120s` gives each call two minutes, and `--max-retry-attempts 1` retries a failed call once.
- `jobs pause` pauses the job.
- Replace `https://example.com/api/jobs/watch` with your job's address, and `<project-id>` with your project's ID.
- **A new job starts enabled.** Its first run can be only minutes away. If your site's address isn't ready yet, for example because the feature is still switched off (**Section 10.5**), pause the job straight away, as above.
- **The schedule** is the usual five-field cron format. `*/15 * * * *` means every 15 minutes.
- **The audience** is the address the token is made for. Set it to the job's address, and have your site check it (14.4).
- **Went well:** the create prints the job's settings, ending with `state: ENABLED`. Check that `oidcToken` shows your audience and service account. Then the pause prints `Job has been paused.`
- **Denied `iam.serviceAccounts.actAs`:** your own account needs **Service Account User** on the job's service account. A project's Owner already has it.
- **The window** can be closed once both commands are back at the prompt. Nothing secret is shown, so the output is safe to share with someone helping you.

**Check it:**

```powershell
gcloud scheduler jobs describe watch-job --location us-east4 --project <project-id> `
    --format "value(state,schedule,httpTarget.oidcToken.audience)"
```

`--format "value(…)"` prints just those settings, on one line.

- **Went well:** one line, `PAUSED  */15 * * * *  https://example.com/api/jobs/watch`.
- **`ENABLED`** instead of `PAUSED`: the pause didn't run. Run the pause command again.
- **`NOT_FOUND`:** the name or `--location` doesn't match the create command.
- **The audience and service account must match your site's settings exactly** (14.4). To read both back, use `--format "value(httpTarget.oidcToken.audience,httpTarget.oidcToken.serviceAccountEmail)"`.

**When your site is ready,** turn the job on, and try it once without waiting for the schedule:

```powershell
gcloud scheduler jobs resume watch-job --location us-east4 --project <project-id>
gcloud scheduler jobs run watch-job --location us-east4 --project <project-id>
```

`resume` switches the job on, and `run` runs it once now.

- **Went well:** the resume prints `Job has been resumed.` The run prints **nothing** at all, which is normal for a run that was started.
- **Did the run work?** Ask the job:

```powershell
gcloud scheduler jobs describe watch-job --location us-east4 --project <project-id> `
    --format "value(state,lastAttemptTime,status.code)"
```

- **Went well:** `ENABLED`, a recent attempt time, and **nothing** for the status code. An empty status code means the last run succeeded. Your site's own logs (Cloud Logging) also show the job's work within seconds.
- **A status code is shown:** the last run failed. Your site's logs show why: a **401** means the token check refused it (14.4), and a **404** means the site's switch is still off.
- **The window** can be closed afterwards.

### 14.4 Check the token in your site

Your site is public, so anyone could call the job's address. Google checks these tokens itself only for its own guarded services, such as Cloud Run with sign-in required. An App Hosting site's route must check the token itself.

This check uses only Node's built-in `crypto`, with no library. It:
- reads `Authorization: Bearer <token>`, and refuses anything that isn't a token's shape;
- fetches Google's public keys and keeps them for an hour. When a token names a key it hasn't seen, it fetches them again, because Google replaces its keys from time to time;
- checks the RS256 signature with that key;
- accepts the token only when:
  - it was issued by Google (`iss`);
  - its audience (`aud`) is exactly this job's;
  - its `email` is this job's service account, and `email_verified` is `true`;
  - it hasn't expired (`exp`) and wasn't issued in the future (`iat`), allowing five minutes either way for clock differences.

```javascript
// Checks the OIDC token Cloud Scheduler sends with each call. Node's own crypto only.
import { createPublicKey, verify } from "node:crypto";

const GOOGLE_KEYS_URL = "https://www.googleapis.com/oauth2/v3/certs";
const GOOGLE_ISSUERS = ["https://accounts.google.com", "accounts.google.com"];
const KEYS_KEPT_MS = 60 * 60 * 1000; // keep Google's keys for an hour
const CLOCK_ALLOWANCE_SECONDS = 300;
const MAX_TOKEN_LENGTH = 4096;
const TOKEN_SHAPE = /^[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+$/;

let googleKeys = { fetchedAt: 0, byKeyId: new Map() };

async function fetchGoogleKeys() {
  const response = await fetch(GOOGLE_KEYS_URL);
  if (!response.ok) throw new Error(`Google's keys answered ${response.status}`);
  const { keys } = await response.json();
  googleKeys = { fetchedAt: Date.now(), byKeyId: new Map(keys.map((k) => [k.kid, k])) };
}

// Google rotates its keys, so fetch again for a key id not seen yet.
async function googleKey(keyId) {
  const old = Date.now() - googleKeys.fetchedAt > KEYS_KEPT_MS;
  if (old || !googleKeys.byKeyId.has(keyId)) await fetchGoogleKeys();
  return googleKeys.byKeyId.get(keyId);
}

function readPart(part) {
  return JSON.parse(Buffer.from(part, "base64url").toString("utf8"));
}

function claimsAreForThisJob(claims, caller, nowSeconds) {
  return (
    GOOGLE_ISSUERS.includes(claims.iss) &&
    claims.aud === caller.audience &&
    String(claims.email).toLowerCase() === caller.serviceAccountEmail.toLowerCase() &&
    claims.email_verified === true &&
    claims.exp + CLOCK_ALLOWANCE_SECONDS > nowSeconds &&
    claims.iat - CLOCK_ALLOWANCE_SECONDS <= nowSeconds
  );
}

// caller: { audience, serviceAccountEmail }, this one job's own.
// Resolves true only for a Google-signed token made for this job.
export async function isSchedulerCall(authorization, caller) {
  try {
    const token = authorization?.startsWith("Bearer ") ? authorization.slice(7) : "";
    if (token.length > MAX_TOKEN_LENGTH || !TOKEN_SHAPE.test(token)) return false;
    const [headerPart, payloadPart, signaturePart] = token.split(".");
    const header = readPart(headerPart);
    if (header.alg !== "RS256" || typeof header.kid !== "string") return false;
    const jwk = await googleKey(header.kid);
    if (!jwk) return false;
    const key = createPublicKey({ key: jwk, format: "jwk" });
    const signed = Buffer.from(`${headerPart}.${payloadPart}`);
    const signature = Buffer.from(signaturePart, "base64url");
    if (!verify("RSA-SHA256", signed, key, signature)) return false;
    const nowSeconds = Math.floor(Date.now() / 1000);
    return claimsAreForThisJob(readPart(payloadPart), caller, nowSeconds);
  } catch (error) {
    // A failure anywhere is a refusal, never a crash. Log why, never the token.
    console.warn(`Scheduler token refused: ${error.message}`);
    return false;
  }
}
```

The job's address uses it like this. Each job names its own caller with two plain settings in `apphosting.yaml`, so one job's token can't run another job:

```javascript
// app/api/jobs/watch/route.js, with scheduler-token.mjs beside it: the job's address.
import { isSchedulerCall } from "./scheduler-token.mjs";

export async function POST(request) {
  // While the feature is off, the address doesn't exist.
  if (process.env.WATCH_JOB_SWITCH !== "on") return new Response(null, { status: 404 });

  // This job's own caller, from two plain settings in apphosting.yaml.
  const caller = {
    audience: process.env.WATCH_JOB_AUDIENCE,
    serviceAccountEmail: process.env.WATCH_JOB_CALLER,
  };
  if (!caller.audience || !caller.serviceAccountEmail) {
    return new Response(null, { status: 503 }); // not set up
  }
  if (!(await isSchedulerCall(request.headers.get("authorization"), caller))) {
    return new Response(null, { status: 401 });
  }

  const report = await runWatchJob(); // your job's own work
  return Response.json(report);
}

async function runWatchJob() {
  return { checked: 0 };
}
```

| The route answers | When |
|---|---|
| **404** | The feature's switch is off. It's checked before anything else |
| **503** | The job's caller settings aren't set |
| **401** | The token failed any check |
| **200** | The job ran, with a small JSON report |

**Cost:** Cloud Scheduler is free for up to three jobs per account. Check Google's pricing page before you add more.

---

## 15. A Static Site Beside Your App: Firebase Hosting

Sometimes you want a small, plain page on its own subdomain, such as `pay.example.com`, next to your App Hosting site. **Firebase Hosting** (the older, static hosting) serves plain files from the same Firebase project, and its custom domains are simpler than App Hosting's.

### 15.1 Create a second Hosting site

In PowerShell on your PC, in your project's folder (in File Explorer, open your project's folder, click in the address bar at the top, type `powershell`, and press **Enter**. A PowerShell window opens in that folder):

```powershell
firebase hosting:sites:create my-pay-page --project <project-id>
```

It makes a second Firebase Hosting site, `my-pay-page`, in your project. Replace `my-pay-page` with a name of your own.

- **Went well:** it reports the new site, served at `my-pay-page.web.app`.
- **The name is taken:** site IDs are shared by everyone using Firebase. Try another.
- **The window** can be closed afterwards.

### 15.2 Add it to firebase.json, beside App Hosting

On your PC, in your project's folder, put the static site's files in their own folder, such as `pay-site`, and in `firebase.json` (open it in your code editor; it's in your project's folder, from 10.2) add a `hosting` block next to your existing `apphosting` block:

```json
{
  "apphosting": {
    "backendId": "my-site",
    "ignore": ["node_modules", ".git", "firebase-debug.log", "pay-site"]
  },
  "hosting": {
    "site": "my-pay-page",
    "public": "pay-site",
    "cleanUrls": true,
    "headers": [
      {
        "source": "**",
        "headers": [{ "key": "X-Content-Type-Options", "value": "nosniff" }]
      }
    ]
  }
}
```

- **Add the static folder to `apphosting`'s `ignore` list,** so App Hosting doesn't upload it with your app. Keep any entries the list already has.
- **Header rules match the request's path.** With `cleanUrls` on, a rule for `/index.html` doesn't cover `/`, so use `**` for headers every page needs.

### 15.3 Deploy it

Back in PowerShell, in your project's folder:

```powershell
firebase deploy --only hosting:my-pay-page
```

It uploads the `pay-site` folder to the `my-pay-page` site.

- **Went well:** it ends with `Deploy complete!` and the site's `Hosting URL`.
- **`--only hosting:my-pay-page` deploys just the static site.** `--only apphosting` still deploys just your app, so the two never ship together by accident.
- **The window:** keep it open until it's back at the prompt. If you open a new one, `cd` into your project's folder first.

### 15.4 Connect its subdomain

Hosting asks for less than App Hosting (**Section 7**):

1. In the Firebase console (console.firebase.google.com), open **Hosting**, and use the **site picker** to choose the new site, not your project's default one.
2. Choose **Add custom domain**, and enter the subdomain, such as `pay.example.com`.
3. Leave **Redirect … to an existing website** unticked, and choose **Continue**.
4. **Quick setup** shows **one** record: a **CNAME** from `pay` to `my-pay-page.web.app`. There's no A, TXT or `_acme-challenge` record, unlike App Hosting. (An **Advanced** setup mode also exists.) **Verify** and **Close for now** are both there; you can close the dialog while you add the record.
5. **Switch to Cloudflare** (a separate website, at dash.cloudflare.com), open your domain, then **DNS**, then **Records**, then **Add record**, and add the CNAME as **DNS only** (grey cloud), as in **Section 7.2**.

**How long it took here:**
- The new record showed in Cloudflare's dashboard at once, but **Cloudflare's own nameservers took about 8½ minutes to serve it.** Other records in the domain answered normally meanwhile, so nothing was wrong.
- Firebase's **Verify** then said **Needs setup** at first. That's the same "remembered nothing here" delay as **Section 7.4**.
- It moved on to **Minting certificate**, and HTTPS worked, with a valid certificate, **about 26 minutes** after the record was added.
- **Before then, HTTPS fails with a certificate name mismatch,** while plain `http://` already redirects (301). That's expected while the certificate is being made.

To check the record is public yet, in PowerShell:

```powershell
Resolve-DnsName pay.example.com -Type CNAME -Server 1.1.1.1
```

It asks Cloudflare's public DNS service for the `pay` CNAME record.

- **Went well:** a row whose `NameHost` is `my-pay-page.web.app`.
- **Only an `SOA` row, with no `CNAME` row:** it isn't public yet. Wait a few minutes and try again.
- **The window** can be closed afterwards.

---

## 16. Troubleshooting

| What you see | Why | What to do |
|---|---|---|
| Squarespace's **Create a host record** dialog | That's **Nameserver registration**, for running your own nameservers | Close it. Use **DNS**, then **Domain nameservers**, then **Use custom nameservers** (2.4) |
| Domain stops working after the nameserver switch | DNSSEC was still on at Squarespace | Turn DNSSEC off at Squarespace (2.3); it can take up to a day to recover |
| Cloudflare stuck on **Pending** | Cloudflare hasn't run its next check | Check the nameservers yourself (2.5). If the internet already shows Cloudflare's, wait for Cloudflare's email |
| Redirect rule warns **"may not apply to your traffic"** | The domain is still pending, or there's no orange `www` record yet | Add the `AAAA www 100::` proxied record (3.3); then deploy anyway |
| `www` "doesn't exist" right after activation | Cloudflare is still switching the new domain on | Wait up to half an hour |
| `http://www…` gives **522** | The redirect rule only matches `https://` | Turn on **Always Use HTTPS** (3.1) |
| **"Too many redirects"** | The encryption mode is **Flexible**, with an orange-cloud record pointing at your host | Use **Full** or **Full (strict)**, and keep Firebase's records grey (3.2) |
| Firebase: **"DNS changes not yet detected"** for some records | Firebase cached "nothing here" from before you added them, for about 30 minutes | Check the records answer correctly (7.4), then wait. After an hour, remove and re-add the domain in Firebase |
| A record's name ends in `.example.com.example.com` | The full name was typed into Cloudflare's **Name** | Edit the Name to just the part before your domain |
| Certificate never finishes **minting** (give it up to 24 hours) | The `_acme-challenge` CNAME is wrong or orange, a stray AAAA record is on the name, or a CAA record blocks the issuers | Recheck the CNAME (grey, exact target); remove other A/AAAA/CNAME records on the name; allow `letsencrypt.org` and `pki.goog` in any CAA record (7.2, 7.5) |
| The second address shows the **main site** | The code reads `Host`, but App Hosting puts the domain in `X-Forwarded-Host` | Read `X-Forwarded-Host`'s last entry, falling back to `Host` (Section 9) |
| GitHub Desktop says **no local changes** to publish | Publishing sends commits, not files | Press **Publish repository** (or **Push origin**); check the **History** tab |
| A **new, empty** repository was published | It was created in a new folder instead of adding your project's | Publish your project's own folder (5.2); the empty one can be removed |
| The rollout **fails** | The build broke | Open the rollout's build log; reproduce with `npm ci` and `npm run build` locally (Section 6) |
| The rollout fails with code 13, **"internal error"**, though the build log ends `DONE` | A failure on App Hosting's side | Build and roll out the same commit afresh with `firebase apphosting:rollouts:create --git-commit` (10.4) |
| A build fails with code 9, **"Error resolving secret version"** | The backend was never given access to the secret | Run `firebase apphosting:secrets:grantaccess`, then roll out again (13.3) |
| `firebase` isn't found in Antigravity's terminal | The terminal was open before you installed the CLI. On macOS or Linux, your shell setup may be in `~/.bashrc`, which Antigravity's terminal doesn't load | Open a new terminal, or restart Antigravity. On macOS or Linux, load `~/.bashrc` from `~/.bash_profile`; Firebase's Studio migration page shows the lines |
| `firebase init apphosting` asks to **overwrite `apphosting.yaml`** | It offers a blank template in place of your file | Answer **No**. If you said Yes, get your file back: in GitHub Desktop's **Changes** tab, select it and choose **Discard changes** |
| `firebase deploy` says **Skipping deployment of backend(s)** | You once answered No to deploying your local source, and `firebase.json` saved `"alwaysDeployFromSource": false` | Change it to `true`, or delete that line to be asked again (10.2) |
| `firebase deploy` also changed your **Firestore rules** | A plain `firebase deploy` deploys everything `firebase.json` lists | Use `firebase deploy --only apphosting` (10.2) |
| The first deploy from your computer fails with **permission denied** (403) | The first deploy from source in a region sets up a storage bucket, which needs a project Owner | Run it once while signed in (`firebase login`) as an Owner. After that, Editors can deploy too |
| The agent created a **second backend** | It didn't find yours | Name your backend in the prompt (10.2). Run `firebase apphosting:backends:list`, and delete only the new one, with `firebase apphosting:backends:delete`. Your domains stay on the old one |
| A change you deployed from Antigravity is **gone** from the live site | A push to `main` rolled out what's on GitHub, which doesn't have the change | Commit and push the change too (10.3) |
| `apphosting:rollouts:create` doesn't take `--git_branch` | Firebase's CLI reference table spells it with an underscore; the command's option is `--git-branch` | Use `--git-branch` (or `--git-commit`), with hyphens (10.2) |
| Google sign-in: **domain not authorized** | Your domain isn't in Authentication's authorized domains | Add `example.com` (4.3) |
| Sign-in fails only on your own computer | Since April 2025, new projects don't authorize `localhost` by default | Add `localhost` to the authorized domains (4.3) |
| Google sign-in or a sign-in link fails with a vague error, or `auth/operation-not-allowed` | That sign-in method isn't turned on, or Authentication's **Get started** was never pressed | Turn on the provider in **Sign-in method**; for links, **Email/Password** and **Email link** both (4.3) |
| A sign-in link fails with `auth/unauthorized-continue-uri` | The page the link returns to is on a domain that isn't authorized | Add the domain to **Authorized domains** (4.3) |
| A sign-in link says it's **invalid** or **expired** | Links work once and expire | Send a new link |
| The server treats a signed-in visitor as signed out | App Hosting's account lacks a role your server code needs | Read the backend's logs for the permission error, and grant that role (8.2) |
| A private repository's Actions run out of minutes | A frequent schedule, with each run billed as a whole minute | Run less often, or wake the job with `repository_dispatch` (Section 11) |
| `curl` in PowerShell asks for parameters or errors oddly | In Windows PowerShell, `curl` is a different command | Use `curl.exe` |
| You want email at your domain later | The domain says "no email" (`v=spf1 -all`, DMARC reject) | **Sending only**, through a service that signs with your domain: the records can stay, because DMARC passes on its DKIM signature. [Sending Your App's Emails with Resend](https://github.com/ImmuneMoon/Sending-App-Email-with-Resend) walks through one. **Receiving** email (for example Cloudflare Email Routing): replace them in the same go, as your email provider says |
| No **My Profile**, then **API Tokens** menu in Cloudflare | Cloudflare moved it | Person icon at the top right, then **Settings**, **API credentials**, **API tokens** (13.1) |
| `firebase apphosting:secrets:set` fails with HTTP 400, **"Secret Payload cannot be empty"** | **Ctrl+V** pasted nothing into the hidden prompt | Run it again, paste with a single right-click, and accept a new version (13.3) |
| The site's server gets **undefined** for a secret | The backend can't read it, or there's been no rollout since it was added | Check `apphosting.yaml` names it, run `firebase apphosting:secrets:grantaccess`, then roll out (13.3) |
| The console says **"The project does not exist or you do not have permission to list apps in the project"** | Your browser's active Google account isn't the project's owner | Switch accounts with the account switcher (the owner's account may open under `/u/1/`). Or add the other account under **Project settings** > **Users and permissions** > **Add member**, role **Owner**; it shows **Invited to Owner** until that account accepts the email |
| Cloudflare's **Add record** saved the wrong type (CAA instead of CNAME, or TLSA instead of TXT) | The type menu is a searchable list, and a click can land on its neighbour | Type the record type into the open list, then check it before saving |
| A new subdomain's HTTPS gives a **certificate name mismatch**, while `http://` already redirects | Its certificate isn't made yet | Wait. One took about 26 minutes from adding the record (**Section 15.4**) |
---

## 17. Sources

Menus move from time to time; if one looks different, the page will show its current name.

**Squarespace**
- [Review, change, or reset your domain's nameservers](https://support.squarespace.com/hc/en-us/articles/4404183898125-Review-change-or-reset-your-domain-s-nameservers)
- [Nameserver registration (glue records)](https://support.squarespace.com/hc/en-us/articles/31043523769101-Nameserver-registration-glue-records)
- [DNSSEC for Squarespace domains](https://support.squarespace.com/hc/en-us/articles/31094668921229-DNSSEC-for-Squarespace-domains)

**Cloudflare**
- [Full setup: add a domain and change nameservers](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/)
- [Domain statuses (Pending, Active)](https://developers.cloudflare.com/dns/zone-setups/reference/domain-status/)
- [Proxy status (Proxied and DNS only)](https://developers.cloudflare.com/dns/proxy-status/)
- [Create DNS records (including originless setups, `100::`)](https://developers.cloudflare.com/dns/manage-dns-records/how-to/create-dns-records/)
- [Redirect www to root](https://developers.cloudflare.com/rules/url-forwarding/examples/redirect-www-to-root/)
- [Create a redirect rule in the dashboard](https://developers.cloudflare.com/rules/url-forwarding/single-redirects/create-dashboard/)
- [Page Rules migration (template names)](https://developers.cloudflare.com/rules/reference/page-rules-migration/)
- [Redirecting a domain](https://developers.cloudflare.com/fundamentals/manage-domains/redirect-domain/)
- [Always Use HTTPS](https://developers.cloudflare.com/ssl/edge-certificates/additional-options/always-use-https/)
- [Encryption modes](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/)
- [Create an API token (and verify it)](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/)
- [Account API tokens](https://developers.cloudflare.com/fundamentals/api/get-started/account-owned-tokens/)
- [Find your account and zone IDs](https://developers.cloudflare.com/fundamentals/account/find-account-and-zone-ids/)
- [GraphQL Analytics API: token permissions](https://developers.cloudflare.com/analytics/graphql-api/getting-started/authentication/api-token-auth/)

**Firebase**
- [Add Firebase to your web app (create a project, register an app)](https://firebase.google.com/docs/web/setup)
- [Learn more about Firebase projects (the config is public)](https://firebase.google.com/docs/projects/learn-more)
- [Firebase API keys](https://firebase.google.com/docs/projects/api-keys)
- [App Hosting costs (Blaze plan)](https://firebase.google.com/docs/app-hosting/costs)
- [Budget alerts](https://firebase.google.com/docs/projects/billing/budget-alerts)
- [Avoid surprise bills](https://firebase.google.com/docs/projects/billing/avoid-surprise-bills)
- [Spend caps](https://firebase.google.com/docs/projects/billing/spend-caps)
- [Password authentication](https://firebase.google.com/docs/auth/web/password-auth)
- [Google sign-in](https://firebase.google.com/docs/auth/web/google-signin)
- [Email link sign-in (and authorized domains)](https://firebase.google.com/docs/auth/web/email-link-auth)
- [Redirect sign-in best practices](https://firebase.google.com/docs/auth/web/redirect-best-practices)
- [Configure App Hosting (secrets in apphosting.yaml)](https://firebase.google.com/docs/app-hosting/configure)

**Google Cloud Scheduler**
- [Use authentication with HTTP targets (OIDC tokens)](https://cloud.google.com/scheduler/docs/http-target-auth)
- [gcloud scheduler jobs create http](https://cloud.google.com/sdk/gcloud/reference/scheduler/jobs/create/http)
- [Cloud Scheduler pricing](https://cloud.google.com/scheduler/pricing)
- [Cloud Firestore quickstart](https://firebase.google.com/docs/firestore/quickstart)
- [Firestore locations](https://firebase.google.com/docs/firestore/locations)
- [Get started with App Hosting](https://firebase.google.com/docs/app-hosting/get-started)
- [Configure App Hosting (`apphosting.yaml`)](https://firebase.google.com/docs/app-hosting/configure)
- [App Hosting frameworks and tooling (the build)](https://firebase.google.com/docs/app-hosting/frameworks-tooling)
- [About App Hosting (the GitHub connection)](https://firebase.google.com/docs/app-hosting/about-app-hosting)
- [Connect a custom domain to App Hosting](https://firebase.google.com/docs/app-hosting/custom-domain)
- [App Hosting troubleshooting](https://firebase.google.com/docs/app-hosting/troubleshooting)
- [Manage rollouts and releases (automatic rollouts, Create rollout, rollbacks)](https://firebase.google.com/docs/app-hosting/rollouts)
- [Alternative ways to deploy to App Hosting (deploying from your folder)](https://firebase.google.com/docs/app-hosting/alt-deploy)
- [Firebase CLI reference (install, `firebase login`, `firebase.json`, App Hosting commands)](https://firebase.google.com/docs/cli)
- [Firebase agent skills](https://firebase.google.com/docs/ai-assistance/agent-skills)
- [Firebase Studio sunset and project migration (publishing from Antigravity, the Antigravity terminal)](https://firebase.google.com/docs/studio/migrating-project)
- Firebase CLI source, for its exact prompts: [`firebase init apphosting`](https://github.com/firebase/firebase-tools/blob/master/src/init/features/apphosting.ts), [deploying your local source (`alwaysDeployFromSource`)](https://github.com/firebase/firebase-tools/blob/master/src/deploy/apphosting/prepare.ts), [`apphosting:rollouts:create`](https://github.com/firebase/firebase-tools/blob/master/src/commands/apphosting-rollouts-create.ts)
- [App Hosting updates, July 2024 (wildcard domains and `X-Forwarded-Host`)](https://firebase.blog/posts/2024/07/app-hosting-updates)
- [Google Cloud Certificate Manager: DNS authorizations (the `_acme-challenge` record)](https://docs.cloud.google.com/certificate-manager/docs/dns-authorizations)

**Google Antigravity**
- [Download (Antigravity IDE)](https://antigravity.google/download)
- [Firebase Studio migration (publishing with the agent)](https://antigravity.google/docs/firebase-studio-migration)
- [Agent side panel](https://antigravity.google/docs/ide/agent-side-panel)
- [Agent skills](https://antigravity.google/docs/skills)
- [Agent settings (when the agent asks before running commands)](https://antigravity.google/docs/agent-settings)
- [Terminal sandbox](https://antigravity.google/docs/sandbox)

**GitHub**
- [Add a repository from your computer to GitHub Desktop](https://docs.github.com/en/desktop/adding-and-cloning-repositories/adding-a-repository-from-your-local-computer-to-github-desktop)
- [Add an existing project to GitHub using GitHub Desktop](https://docs.github.com/en/desktop/adding-and-cloning-repositories/adding-an-existing-project-to-github-using-github-desktop)
- [Committing and reviewing changes in GitHub Desktop (discarding changes)](https://docs.github.com/en/desktop/making-changes-in-a-branch/committing-and-reviewing-changes-to-your-project-in-github-desktop)
- [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- [Actions runner pricing (rounding to whole minutes)](https://docs.github.com/en/billing/reference/actions-runner-pricing)
- [Managing personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)
- [Create a repository dispatch event](https://docs.github.com/en/rest/repos/repos#create-a-repository-dispatch-event)
- [Permissions required for fine-grained personal access tokens](https://docs.github.com/en/rest/authentication/permissions-required-for-fine-grained-personal-access-tokens)
- [Using secrets in GitHub Actions](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)
- [Managing GitHub Actions settings for a repository (workflow permissions)](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository)
- [`gh auth login`](https://cli.github.com/manual/gh_auth_login)
- [GitHub CLI quickstart](https://docs.github.com/en/github-cli/github-cli/quickstart)

<!-- guide:end -->

## ☕ Support the Project

If you find this project helpful and want to support further development by Fulllion Creative Works, consider leaving a tip!

* [Donate via PayPal](https://www.paypal.com/donate/?hosted_button_id=LCDZX75HR4CLC)
* [Support on Ko-fi](https://ko-fi.com/fulllion)

---
© 2026 Fulllion Creative Works. All rights reserved.
