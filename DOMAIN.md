# Domain, website and email: how it is set up

This file is public. It holds only what anyone can look up in DNS. **Never add** passwords, device passwords, backup or transfer codes, the private Gmail address, customer numbers or invoices. Keep those in a password manager.

Checked against the providers' documentation on 29 December 2026.

## Overview

| Part | Where |
|---|---|
| Domain | `salvadorsinitsyn.at`, bought at Infomaniak in the owner's name |
| DNS | Infomaniak, not in this repository |
| Website | GitHub Pages, from this repository in the account `salvadorsinitsyn`; the file `CNAME` holds the domain |
| Email | `mail@salvadorsinitsyn.at`, the free Infomaniak address included with the domain |
| Incoming mail | Infomaniak forwards it to the owner's private Gmail and keeps a copy |
| Replies | Written in Gmail, sent through Infomaniak as `mail@salvadorsinitsyn.at` |

Changing files here does not change DNS or email. Those are changed by the owner in the [Infomaniak Manager](https://manager.infomaniak.com).

## Page addresses

- German: `https://salvadorsinitsyn.at/`, English: `https://salvadorsinitsyn.at/en.html`, Russian: `https://salvadorsinitsyn.at/ru.html`. No folder name in between.
- The bare address shows `index.html` by itself. Always link to it as `/`, never `/index.html`.
- The domain is connected to this one repository, so the repository name never appears in the address and can be anything. Exception: if it is called `salvadorsinitsyn.github.io`, other GitHub Pages sites in the account also appear under this domain as `/repository-name/`.

## DNS entries

| Type | Name | Value | For |
|---|---|---|---|
| A | (empty or `@`) | `185.199.108.153` | Website |
| A | (empty or `@`) | `185.199.109.153` | Website |
| A | (empty or `@`) | `185.199.110.153` | Website |
| A | (empty or `@`) | `185.199.111.153` | Website |
| AAAA | (empty or `@`) | `2606:50c0:8000::153` | Website |
| AAAA | (empty or `@`) | `2606:50c0:8001::153` | Website |
| AAAA | (empty or `@`) | `2606:50c0:8002::153` | Website |
| AAAA | (empty or `@`) | `2606:50c0:8003::153` | Website |
| CNAME | `www` | `salvadorsinitsyn.github.io` (always without the repository name) | Website |
| TXT | `_github-pages-challenge-salvadorsinitsyn` | Shown by GitHub | Proves ownership, keep it for good |
| MX | (empty or `@`) | `mta-gw.infomaniak.ch`, priority 5 | Email |
| TXT | (empty or `@`) | `v=spf1 include:spf.infomaniak.ch -all` | Email: allowed senders (SPF) |
| TXT or CNAME | Shown by Infomaniak | Shown by Infomaniak | Email: signature (DKIM) |
| TXT | `_dmarc` | `v=DMARC1; p=quarantine` | Email: protects against forged senders |

- Only one SPF entry may exist. Another sending service goes into the same entry.
- No other A, AAAA or CNAME entries for the bare domain or `www`: they can block HTTPS.
- Never a wildcard entry (`*`): strangers could publish under the domain.

## Setting it up, in this order

### 1. Accounts and domain

- [ ] Create the Infomaniak account with the private Gmail address, not with an address of this domain. Otherwise a problem with the domain also locks the account.
- [ ] Turn on two-factor login at Infomaniak (https://manager.infomaniak.com/2fa), GitHub and Google. Store the backup codes safely.
- [ ] Buy the domain in the owner's name, turn on automatic renewal and keep the payment method current. Whoever buys an expired domain also receives its email.

### 2. Website

- [ ] GitHub, account settings (not the repository): **Settings → Pages → Add a domain**. Add the TXT entry it shows at Infomaniak: **Manager → domain → DNS zone**. Then click **Verify** in GitHub. Do this first, it stops others from using the domain on GitHub.
- [ ] Upload the website, including `CNAME`.
- [ ] Repository: **Settings → Pages → Custom domain** must show `salvadorsinitsyn.at`. If not, enter it and save.
- [ ] Infomaniak DNS zone: delete existing A, AAAA, `www` and `*` entries, then add the website entries from the table ([GitHub's instructions for the bare domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site#configuring-an-apex-domain); compare the values there first). Leave MX and the email TXT entries alone.
- [ ] Wait up to 24 hours (Infomaniak: up to 48), then tick **Enforce HTTPS** in the same Pages settings.

### 3. Email

- [ ] Infomaniak Manager, Mail Service: create `mail@salvadorsinitsyn.at`, the free address included with the domain.
- [ ] Open the address → **Forwarding → Add a redirection** → enter the private Gmail address, and choose to **keep a copy**. The free address allows one forwarding destination.
- [ ] Mail Service → **Global security**: SPF, DKIM and DMARC should all be valid. Correct them there if not.
- [ ] Create a device password for the address (Mail Service → the address → devices). It is only for Gmail, and is not the Infomaniak login.
- [ ] Gmail on a computer: **Settings → See all settings → Accounts and import → Send mail as → Add another email address**. Server `mail.infomaniak.com`, port `587`, TLS, username `mail@salvadorsinitsyn.at`, password: the device password. Confirm with the link Gmail sends.
- [ ] In the same place choose **Reply from the same address the message was sent to**, so that replies do not show the private Gmail address.

### 4. Test

- [ ] `https://salvadorsinitsyn.at/` and `https://www.salvadorsinitsyn.at/` open the website with a lock symbol.
- [ ] A mail to `mail@salvadorsinitsyn.at` arrives in Gmail. Send it from a different address: Gmail may hide a mail sent from the same Gmail account.
- [ ] A reply arrives, is not in spam, and shows only `mail@salvadorsinitsyn.at`.

## Good to know

- **Infomaniak does not forward spam to Gmail.** Check the spam folder at https://mail.infomaniak.com now and then, because a real enquiry can land there.
- The kept copies fill the Infomaniak mailbox slowly. Delete old ones there.
- If the website ever leaves GitHub Pages, delete the website DNS entries first.
- If the device password may have leaked, delete it at Infomaniak and create a new one.

## If something does not work

| Problem | Check |
|---|---|
| Website does not open | A, AAAA and `www` entries, **Custom domain** in GitHub, file `CNAME` |
| No HTTPS | Extra A, AAAA or `www` entries; remove and re-enter the domain in GitHub Pages |
| No mail arrives | Infomaniak spam folder, forwarding, MX entry |
| Replies land in spam | SPF, DKIM, DMARC under **Global security**; the reply must go through `mail.infomaniak.com` |
| Everything stopped at once | Domain expired? |

Anyone can check the public entries, for example at https://dns.google.

## Sources

- GitHub: [custom domains](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site), [verifying](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages), [HTTPS](https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https)
- Infomaniak: [forwarding](https://www.infomaniak.com/en/support/faq/2614/forward-an-existing-email-address-to-one-or-more-other-addresses), [MX](https://www.infomaniak.com/en/support/faq/2110/manage-mx-records), [SPF](https://www.infomaniak.com/en/support/faq/2199/spf-record), [SMTP settings](https://www.infomaniak.com/en/support/faq/2427/sync-your-emails-across-all-your-devices), [prices for .at](https://www.infomaniak.com/en/domains/prices/at)
- Google: [Send mail as](https://support.google.com/mail/answer/22370)
