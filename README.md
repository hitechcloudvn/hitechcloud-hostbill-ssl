<p align="center"><img src="docs/presentation/images/banner-en.png" alt="HiTechCloud SSL Certificates for HostBill: SSL Certificates from HiTechCloud, sold and managed inside HostBill"></p>

# HiTechCloud SSL Certificates for HostBill

**English** · [Tiếng Việt](README.vi.md)

HostBill Hosting module `hitechcloud_ssl` with a client area widget, for HiTechCloud resellers. It covers SSL/TLS certificates, and works through the public User API of [my.hitechcloud.vn](https://my.hitechcloud.vn). Credentials, HTTP client, product import and cron sync come from the core plugin [hitechcloud-hostbill-core](https://github.com/hitechcloudvn/hitechcloud-hostbill-core), which must be installed first.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/hitechcloud-hostbill-ssl-en.pptx), [PDF](docs/presentation/hitechcloud-hostbill-ssl-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="What the HostBill module does: Certificate order; Order with a CSR; Validation and download; Renewal; Clear suspension; Protected actions"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Account activated → Order sent → Credit payment → Certificate ordered"></p>

## Function mapping

| HostBill function | What happens upstream |
|---|---|
| Create | `POST /certificate/order` (CSR, approver e-mail and server software from the form fields below, years from the billing cycle), invoice paid from your credit; the upstream service ID is stored in the account detail "HiTechCloud service ID". A retry after a failed payment pays the same invoice, never orders twice |
| Suspend | The User API has no suspend for this service type: suspend is local only and the module says so in the service note. |
| Unsuspend | Reverses what suspend did |
| Terminate | `POST /service/{id}/cancel`: a cancellation request (end of period or immediate, product option "On terminate"), reported as a request |
| Renewal | `POST /service/{id}/renew`, paid from credit, when HostBill renews the account |
| ChangePackage | Only if `GET /service/{id}/upgrade` offers the new product; otherwise a clear error |
| testConnection | `GET /details` with the App connection token |
| Client area | Widget "HiTechCloud" on the service page: upstream details (secrets never shown) and the actions below, protected by the HostBill security token |

To link an existing upstream service, type its ID in the account detail "HiTechCloud service ID".

SSL products need HostBill form fields with the variables `csr` (required, PEM), `approver_email` and `server_software`; without a CSR the order is refused.

## Service actions

An action is shown only when `GET /service/{id}/methods` lists its route for that service.

| Key | Action | Who | Upstream route |
|---|---|---|---|
| `refresh_status` | Refresh status | client | `GET /service/@id/webnic_ssl_v3/status` or `GET /service/@id/webnic_ssl/status` or `GET /service/@id/daousign_ssl_v2/status` or `GET /service/@id/daousign_ssl/status` |
| `download` | Download certificate | client | `GET /service/@id/webnic_ssl_v3/certificate` or `GET /service/@id/webnic_ssl/certificate` or `GET /service/@id/daousign_ssl_v2/certificate` or `GET /service/@id/daousign_ssl/certificate` or `GET /certificate/@id/crt` |
| `change_dcv` | Change domain validation method | client | `POST /service/@id/webnic_ssl/change-dcv-method` |
| `resend_approver` | Resend approver e-mail | client | `POST /service/@id/webnic_ssl/resend-approver-email` |

## Installation

1. Install and configure [hitechcloud-hostbill-core](https://github.com/hitechcloudvn/hitechcloud-hostbill-core) first.
2. Unzip `hitechcloud-hostbill-ssl-<version>.zip` into the HostBill root (`includes/modules/Hosting/hitechcloud_ssl`).
3. Settings → Modules → Hosting Modules → activate **hitechcloud_ssl**.
4. Settings → Apps → add a connection of that type: hostname `api.hitechcloud.vn` or
   `ote.hitechcloud.vn`, password = token (empty = token of the core plugin). Test connection.
5. Extras → HiTechCloud Reseller → Import products of this group (matched by: ssl, certificate, chứng chỉ), or
   create a product with module `hitechcloud_ssl` and fill "Upstream product ID".

## Product options

| Option | Meaning |
|---|---|
| Upstream product ID | HiTechCloud product ID |
| Upstream billing cycle | `auto` = account cycle, or a fixed upstream cycle |
| On suspend | `local` or `poweroff` (only where the service supports it) |
| On terminate | `end` or `immediate` |
| Pay upstream invoices from credit | Pay upstream invoices from your credit |
| Client actions | Show the actions to the client |
| Configurable option map | `option variable=upstream custom field ID`, pairs separated by `;` |

## Development

`git clone https://github.com/hitechcloudvn/hitechcloud-hostbill-core core && composer install --working-dir=core`,
then `core/includes/modules/Other/hitechcloud_reseller/vendor/bin/phpunit`.

## License

MIT, see [LICENSE](LICENSE).

## Project documents

[License](LICENSE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md) · [Changelog](CHANGELOG.md)
