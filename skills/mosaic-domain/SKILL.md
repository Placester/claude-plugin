---
name: mosaic-domain
description: Connect an agent's own domain name to their Placester Mosaic website, give them the exact DNS records to add, and follow the status until HTTPS works. Also checks, changes or removes a connected domain. Use when an agent with a Mosaic site says "use my own domain", "connect janesmithhomes.com", "what DNS records do I need?" or "my domain is not working".
argument-hint: "[domain name]"
---

# Connect a domain to a Mosaic website

Placester prepares the address and the HTTPS certificate. The agent changes the
DNS records at the company where they bought the domain. You never change DNS.

## 1. Read the state

Find the site with `mosaic_site_status`, then call
`mosaic_get_site_settings`. Note `launched`, `domain`, `domain_status` and the
`revision`. If a domain is already connected, go to step 4 unless the agent
wants a different one. For a classic Placester website, the agent manages
domains in Placester Admin, under Sites.

Connecting a domain does not launch the site. If the site is not launched, use
`mosaic-launch` first. Otherwise visitors to the domain get an offline page.

## 2. Ask three questions

1. What is the exact address? `www.example.com` and `example.com` are two
   different addresses, and a Mosaic site connects to one of them. Suggest
   `www`, because some DNS companies do not support the record that the
   address without `www` needs. The agent can forward the other address at
   their DNS company.
2. Do you own it, and can you sign in to change its DNS?
3. Does the address show a website today, or is email used on this domain?

If the address shows a website now, say that the new site will replace it at
that address. Email usually keeps working if the agent adds only the records
you give them. They must not change the nameservers or the MX records.

## 3. Connect

1. Choose `validation`: `cloudfront` for an address with no website on it,
   `self-hosted` for one that has a website now.
2. Repeat the exact address and what will change. Ask for a clear yes.
3. Call `mosaic_map_site_domain` with the address, the `validation` and the
   `revision`.
4. Give the agent the records from `domain_status.dns_records` in a table:
   type, name and value. Copy the values exactly. `CNAME_OR_ALIAS` means a
   CNAME for an address such as `www`, and an ALIAS or ANAME for the address
   without `www`.

For `self-hosted`, the order matters. The current website must first send the
addresses in `validation_redirects` from `from` to `to`, so that the
certificate is ready before the switch. Many website builders cannot do this.
If the agent cannot, stop before the DNS change and send them to
support@placester.com. Do not tell them to switch DNS early; the address can
show a security warning until the certificate is ready.

If the result has no records yet, call `mosaic_refresh_site_domain`.

## 4. Follow the status

After the agent adds the records, call `mosaic_refresh_site_domain`. DNS
changes can take from a few minutes to a day or more. Do not check again and
again; ask the agent to come back.

| Status | Tell the agent |
|---|---|
| `state: ready` | The domain works with HTTPS. Ask them to open it. |
| `dns_status` is not `valid-configuration` | The records are missing, wrong or not visible yet. Compare them one by one. |
| `certificate_status` is not `issued` | Placester waits for the certificate. Keep the records in place. |
| `MOSAIC_DOMAIN_IN_USE` | Another site uses this address. If it is the agent's old website, support@placester.com can help to free it. |

Say that the domain is connected only when `state` is `ready`.

## Change or remove

A site has one custom domain. Connecting another one replaces it, and the old
address stops working at once. `mosaic_remove_site_domain` goes back to the
free Placester address. `mosaic_set_site_subdomain` also removes the custom
domain. For each one, say which address stops working and ask for a clear yes.
The agent then removes the old records at their DNS company.
