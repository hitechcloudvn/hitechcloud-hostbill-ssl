<p align="center"><img src="images/banner-en.png" alt="HiTechCloud SSL Certificates for HostBill"></p>

# HiTechCloud SSL Certificates for HostBill: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

SSL Certificates from HiTechCloud, sold and managed inside HostBill.

Download: [PowerPoint](hitechcloud-hostbill-ssl-en.pptx) · [PDF](hitechcloud-hostbill-ssl-en.pdf)

## Certificates sold, renewed and billed in one place

| Before | With this project |
| --- | --- |
| Certificates are ordered by hand and renewals are forgotten | Create places the order and pays it from your credit |
| A failed payment can turn into a second order | Running Create again only pays the open invoice |
| Customers ask support whether the certificate is issued | Validation status and certificate download on the service page |
| The panel says suspended while the service keeps running unnoticed | The note or error states that the service is still running and billed |

## What the HostBill module does

<img src="images/features-en.png" alt="Certificate order; Order with a CSR; Validation and download; Renewal; Clear suspension; Protected actions">

## From paid invoice to a certificate order

<img src="images/flow-en.png" alt="Account activated → Order sent → Credit payment → Certificate ordered">

## Files and required plugin

| Part | What it does |
| --- | --- |
| class.hitechcloud_ssl.php | Hosting module: lifecycle functions and product options |
| lib/SslGroup.php | Actions and product keywords of this group |
| user/ + templates/clientarea/ | Controller and template of the HiTechCloud widget on the service page |
| hitechcloud-hostbill-core | Required plugin: credentials, HTTP client, product import, cron sync, API log |

## Install on HostBill

1. Install and configure hitechcloud-hostbill-core
2. Unzip into the HostBill root and activate hitechcloud_ssl
3. Add an App connection and run Test connection
4. Import the products of this group from the core plugin

```bash
unzip hitechcloud-hostbill-ssl-<version>.zip \
  -d /path/to/hostbill

# Settings > Modules > Hosting Modules
#   activate hitechcloud_ssl
# Settings > Apps > add connection
#   host: ote.hitechcloud.vn (test)
#   password: API token (empty = core token)
```

## Check these before you sell

- **Core plugin required.** Install hitechcloud-hostbill-core first: HostBill on PHP 8.1 to 8.4
- **Terminate is a request.** Cancellation goes out for end of period or immediately and is reported as a request
- **No admin action buttons yet.** Service actions are in the client widget. The admin account page shows the link to the service only
- **A CSR is required.** Add form fields with the variables csr, approver_email and server_software; without a CSR the order is refused

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hitechcloud-hostbill-ssl-en.pdf)
