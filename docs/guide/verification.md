---
id: verification
title: Domain Verification (DKIM, SPF and DMARC)
sidebar_label: Verification
---

## Basic Verification

In order to send emails with us you must verify ownership of your chosen domain. This will also enable [DKIM signing](https://mailpace.com/blog/guides/whats-a-dkim-record) of your emails, which proves that your emails have come from a server with the authority to send emails on your behalf and that they have not been tampered with.

You will be guided through DKIM verification during the onboarding process. If you need to re-verify your domain (for example after changing DNS providers), you can complete the process again by accessing the Verification page under your Domain.

### Long DKIM records

New domains are issued 2048-bit DKIM keys. The public key in the TXT record is longer than the 255 character limit for a single DNS string, so some DNS providers require the value to be split into multiple quoted strings within one TXT record, for example:

```
"v=DKIM1; t=s; h=sha256; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8A..."
"iQ...rest of the key..."
```

If your DNS provider requires this, use the value in the "DNS provider limits TXT values to 255 characters?" section on the Verification page. Add it as multiple quoted strings within a single TXT record, not as multiple separate TXT records.

Domains created before this change keep their existing 1024-bit keys and do not need any DNS changes.

## Advanced Verification

To improve deliverability rates you can enable [DMARC validation](https://en.wikipedia.org/wiki/DMARC), which is an additional check used to tie SPF and DKIM together into a Domain policy. 

:::caution
Adjusting DMARC, CNAME and SPF policies for your domain can introduce side effects on other email services using the same domain. If you are unsure of the impacts, contact our support team and we'll be happy to guide you through the setup process
:::

When you complete the Advanced Verification steps (two additional DNS records) on your `Domain -> Verification` page, a Custom Return-Path will be enabled for your domain. This means your emails will have a Return-Path which looks like this:

```
bounces+<message-id>@mailer.<domain>
```

Where `message-id` is set by our email servers and `domain` is your full domain name. With this your `From` address and `Reply-To` addresses will have the same domain, which is required for DMARC validation to pass and is often used as an additional check by spam filters.

Additionally, Because you will also add a CNAME record to `mailer.ohmysmtp.com` as part of this process, any bounce reports will also be redirected to our servers for handling.

:::tip
If you're using CloudFlare, make sure your CNAME record is **not** Proxied (the Orange cloud should be off / grey)
:::