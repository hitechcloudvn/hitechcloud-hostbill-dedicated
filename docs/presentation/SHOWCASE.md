<p align="center"><img src="images/banner-en.png" alt="HiTechCloud Dedicated Server for HostBill"></p>

# HiTechCloud Dedicated Server for HostBill: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Dedicated Server from HiTechCloud, sold and managed inside HostBill.

Download: [PowerPoint](hitechcloud-hostbill-dedicated-en.pptx) · [PDF](hitechcloud-hostbill-dedicated-en.pdf)

## Physical servers, sold like any other plan

| Before | With this project |
| --- | --- |
| Physical server orders are retyped by hand into the supplier portal | Create places the order and pays it from your credit |
| A failed payment can turn into a second order | Running Create again only pays the open invoice |
| A power cycle needs a ticket and a technician | Power, reinstall, rescue and PDU ports on the service page |

## What the HostBill module does

<img src="images/features-en.png" alt="Automatic ordering; Power and PDU ports; Reinstall and rescue; Renewal; Suspend with power off; Protected actions">

## From paid invoice to a physical server

<img src="images/flow-en.png" alt="Account activated → Order sent → Credit payment → Server handed over">

## Files and required plugin

| Part | What it does |
| --- | --- |
| class.hitechcloud_dedicated.php | Hosting module: lifecycle functions and product options |
| lib/DedicatedGroup.php | Actions and product keywords of this group |
| user/ + templates/clientarea/ | Controller and template of the HiTechCloud widget on the service page |
| hitechcloud-hostbill-core | Required plugin: credentials, HTTP client, product import, cron sync, API log |

## Install on HostBill

1. Install and configure hitechcloud-hostbill-core
2. Unzip into the HostBill root and activate hitechcloud_dedicated
3. Add an App connection and run Test connection
4. Import the products of this group from the core plugin

```bash
unzip hitechcloud-hostbill-dedicated-<version>.zip \
  -d /path/to/hostbill

# Settings > Modules > Hosting Modules
#   activate hitechcloud_dedicated
# Settings > Apps > add connection
#   host: ote.hitechcloud.vn (test)
#   password: API token (empty = core token)
```

## Check these before you sell

- **Core plugin required.** Install hitechcloud-hostbill-core first: HostBill on PHP 8.1 to 8.4
- **Terminate is a request.** Cancellation goes out for end of period or immediately and is reported as a request
- **No admin action buttons yet.** Service actions are in the client widget. The admin account page shows the link to the service only
- **Power off is optional.** With On suspend = local the machine keeps running and billing; choose poweroff to stop it

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hitechcloud-hostbill-dedicated-en.pdf)
