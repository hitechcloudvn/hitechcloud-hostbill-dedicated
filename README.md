# HiTechCloud Dedicated / bare-metal servers and colocation for HostBill

[Tiếng Việt](README.vi.md)

HostBill Hosting module `hitechcloud_dedicated` with a client area widget: resell HiTechCloud
**Dedicated / bare-metal servers and colocation** services through the public User API of my.hitechcloud.vn. Needs the core plugin
[hitechcloud-hostbill-core](https://github.com/hitechcloudvn/hitechcloud-hostbill-core) (credentials, HTTP client on the official PHP
SDK, product import, cron sync).

## Function mapping

| HostBill function | What happens upstream |
|---|---|
| Create | `POST /order/{product}` (cycle from the account, configured option map), invoice paid from your credit; the upstream service ID is stored in the account detail "HiTechCloud service ID". A retry after a failed payment pays the same invoice, never orders twice |
| Suspend | Suspend can also power the service off upstream (product option "On suspend" = poweroff). |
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
| `poweron` | Power on | client | `POST /service/@id/poweron` |
| `poweroff` | Power off | client | `POST /service/@id/poweroff` |
| `reboot` | Reboot | client | `POST /service/@id/reboot` |
| `reset` | Hard reset | client | `POST /service/@id/reset` |
| `reinstall` | Reinstall OS | client | `POST /service/@id/reinstall` |
| `rescue` | Boot rescue | client | `POST /service/@id/rescue` |
| `rescue_cancel` | Cancel rescue | client | `POST /service/@id/rescue/cancel` |
| `pdu_on` | PDU port on | client | `POST /service/@id/pdu/@port` |
| `pdu_off` | PDU port off | client | `POST /service/@id/pdu/@port` |

## Installation

1. Install and configure [hitechcloud-hostbill-core](https://github.com/hitechcloudvn/hitechcloud-hostbill-core) first.
2. Unzip `hitechcloud-hostbill-dedicated-<version>.zip` into the HostBill root (`includes/modules/Hosting/hitechcloud_dedicated`).
3. Settings → Modules → Hosting Modules → activate **hitechcloud_dedicated**.
4. Settings → Apps → add a connection of that type: hostname `api.hitechcloud.vn` or
   `ote.hitechcloud.vn`, password = token (empty = token of the core plugin). Test connection.
5. Extras → HiTechCloud Reseller → Import products of this group (matched by: dedicated, bare metal, máy chủ, colocation, server), or
   create a product with module `hitechcloud_dedicated` and fill "Upstream product ID".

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
