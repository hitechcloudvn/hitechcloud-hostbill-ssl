# HiTechCloud SSL/TLS certificates for HostBill

[Tiếng Việt](README.vi.md)

HostBill Hosting module `hitechcloud_ssl` with a client area widget: resell HiTechCloud
**SSL/TLS certificates** services through the public User API of my.hitechcloud.vn. Needs the core plugin
[hitechcloud-hostbill-core](https://github.com/hitechcloudvn/hitechcloud-hostbill-core) (credentials, HTTP client on the official PHP
SDK, product import, cron sync).

## Function mapping

| HostBill function | What happens upstream |
|---|---|
| Create | `POST /order/{product}` (cycle from the account, configured option map), invoice paid from your credit; the upstream service ID is stored in the account detail "HiTechCloud service ID". A retry after a failed payment pays the same invoice, never orders twice |
| Suspend | The User API has no suspend for this service type: suspend is local only and the module says so in the service note. |
| Unsuspend | Reverses what suspend did |
| Terminate | `POST /service/{id}/cancel` — a cancellation request (end of period or immediate, product option "On terminate"), reported as a request |
| Renewal | `POST /service/{id}/renew`, paid from credit, when HostBill renews the account |
| ChangePackage | Only if `GET /service/{id}/upgrade` offers the new product; otherwise a clear error |
| testConnection | `GET /details` with the App connection token |
| Client area | Widget "HiTechCloud" on the service page: upstream details (secrets never shown) and the actions below, protected by the HostBill security token |

To link an existing upstream service, type its ID in the account detail "HiTechCloud service ID".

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
| Billing cycle | `auto` = account cycle, or a fixed upstream cycle |
| On suspend | `local` or `poweroff` (only where the service supports it) |
| On terminate | `end` or `immediate` |
| Auto-pay upstream | Pay upstream invoices from your credit |
| Client actions | Show the actions to the client |
| Option map | `HostBill option name = upstream custom field ID`, one per line |

## Development

`git clone https://github.com/hitechcloudvn/hitechcloud-hostbill-core core && composer install --working-dir=core`,
then `core/includes/modules/Other/hitechcloud_reseller/vendor/bin/phpunit`.

## License

MIT, see [LICENSE](LICENSE).
