# SMART COMP landing page: setup and launch

The page is one file, `index.html`. It needs no build step and no framework. It goes live once four things are in place: a domain, a GitHub Pages site, the demo video on YouTube and the Google Form. Then you fill in four settings at the bottom of `index.html`.

Allow about 2–3 hours in total. DNS can take up to a day to reach everyone, so start with the domain.

---

## 1. Domain

Buy a short domain from any registrar (Cloudflare, Namecheap, Porkbun and others). A `.com` or `.io` reads best to foreign buyers. Check availability yourself; ideas include `smartcomp` plus a word such as `decisions`, `app` or `tool`.

Keep the registrar account under your personal name and email, with two-factor sign-in on.

## 2. GitHub Pages

1. On GitHub, create a **new public repository** for the site only, for example `smartcomp-site`. Keep it separate from the `smart-comp` product repository, which should stay as it is.
2. Upload `index.html`, `og-image.png` (see step 5) and this README.
3. **Settings → Pages:** Source "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
4. **Settings → Pages → Custom domain:** enter `www.yourdomain.com` and save. GitHub adds a `CNAME` file to the repository.
5. At your registrar, add these DNS records:

   | Type | Name | Value |
   |---|---|---|
   | CNAME | `www` | `vturovets.github.io` |
   | A | `@` | `185.199.108.153` |
   | A | `@` | `185.199.109.153` |
   | A | `@` | `185.199.110.153` |
   | A | `@` | `185.199.111.153` |

6. When GitHub shows the DNS check as passed, tick **Enforce HTTPS**.
7. Recommended: **GitHub profile → Settings → Pages → Add a domain** to verify the domain. This stops anyone else from pointing a GitHub site at it.

GitHub's current instructions: docs.github.com, search "Managing a custom domain for your GitHub Pages site". Check the A-record addresses there if anything fails.

## 3. Demo video on YouTube

1. Upload the 2:20 MP4 to YouTube.
2. Visibility: **Unlisted**. Audience: "No, it's not made for kids". Leave "Allow embedding" on (it's on by default).
3. Copy the video ID: the part after `youtu.be/` in the share link, for example `youtu.be/AbC123xYz_0` → `AbC123xYz_0`.

The page plays the video in YouTube's privacy-enhanced mode and only after the visitor presses play, so the site itself sets no cookies.

For LinkedIn posts, keep uploading the video natively, as your video script says. YouTube is only for the page.

## 4. Google Form for demo requests

Create a form titled **"Book a SMART COMP demo"**. Questions, in this order:

| # | Question | Type | Required | Screening check it serves |
|---|---|---|---|---|
| 1 | Your name | Short answer | Yes | |
| 2 | Your role | Short answer | Yes | |
| 3 | Work email | Short answer, validation "Text → Email" | Yes | |
| 4 | Company name | Short answer | Yes | 1 (legal entity), 2, 4, 7 |
| 5 | Company website | Short answer | Yes | 2, 3, 4, 7 |
| 6 | Country where the company is registered | Short answer | Yes | 1, 4 (and which agreement applies) |
| 7 | How would you use SMART COMP? | Multiple choice: Internal release decisions · Reports for our clients · Integration into our own product via API · Other | Yes | 6 (not resale) |
| 8 | Does your company have its own engineers to install and run it? | Multiple choice: Yes · No · Not sure | Yes | 5 |
| 9 | What would you like to see in the demo? | Paragraph | No | |
| 10 | How did you find SMART COMP? | Multiple choice: LinkedIn post · LinkedIn profile · Recommendation · Search · Other | No | |
| 11 | Reference (filled in automatically) | Short answer | No | Tracks which link brought them |
| 12 | I agree that my details are used to reply to this request and to check whether a licence is possible, as described in the privacy note on the SMART COMP website. | Checkbox | Yes | |

Settings:

- **Responses → Link to Sheets.** All requests land in one sheet you can screen from.
- **Responses → ⋮ → Get email notifications for new responses.** You hear about a request the same day.
- **Settings → Responses:** leave "Limit to 1 response" **off**. It forces visitors to sign in to Google, and many won't.
- Confirmation message: "Thank you. I'll reply within a few business days to agree a time for the demo."

Two values for the page:

- **Form ID:** Send → link icon → copy the long link (not the shortened `forms.gle` one). It looks like `https://docs.google.com/forms/d/e/1FAIpQL.../viewform`. The form ID is the part between `/e/` and `/viewform`.
- **Reference entry:** ⋮ → **Get pre-filled link** → type `test` in question 11 → Get link → copy. The link contains `entry.123456789=test`. You need `entry.123456789`.

Ask for the company's registration number later, before you send the agreement. It's too much for a first contact.

## 5. Fill in the page

1. Open `index.html` and find `const CONFIG` near the end:

   ```js
   const CONFIG = {
     youtubeId: "AbC123xYz_0",
     formId: "1FAIpQL...",
     sourceEntry: "entry.123456789",
     email: ""                     // optional, e.g. a dedicated SMART COMP mailbox
   };
   ```

2. In the `<head>`, replace `https://www.example.com` (it appears four times) with your real address, for example `https://www.yourdomain.com`.
3. Add your **logo card (1200×627)** to the repository as `og-image.png`. LinkedIn shows it when someone shares the page.
4. If you add an email, use a dedicated address for SMART COMP rather than your personal or work one.

## 6. Test before you share it

- [ ] Open the site on a phone and a laptop. Press play: the video starts.
- [ ] Submit a test request. It appears in the sheet and you get the email notification. Delete the test row.
- [ ] Open `https://www.yourdomain.com/?src=test` and submit again. Question 11 shows `test`.
- [ ] Paste the address into LinkedIn's Post Inspector (linkedin.com/post-inspector) to check the preview card.
- [ ] OPSEC review of the finished page and the video, as for every public piece.
- [ ] Ask your lawyer to glance at the Licensing section and FAQ. They summarise agreement v6 and show the price publicly; confirm that the wording can't be read as a public offer and that "Ukrainian companies pay the equivalent in UAH" matches clauses 6.1–6.2.

## 7. Tracking links

Add `?src=` to every link you share, so question 11 shows where each request came from:

| Where | Link |
|---|---|
| LinkedIn Featured section | `https://www.yourdomain.com/?src=featured` |
| LinkedIn About / SMART COMP project entry | `?src=profile` |
| Promo post 8 | `?src=post-08` |
| Promo post 12 | `?src=post-12` |
| Outreach template B / C | `?src=msg-b`, `?src=msg-c` |

In each 7-day review, count requests by reference in the responses sheet.

## 8. Changing the page later

Edit `index.html` on GitHub (pencil icon) and commit. The site updates within a minute or two. Text that matches the licence agreement (price, terms, FAQ) should change only when the agreement does.
