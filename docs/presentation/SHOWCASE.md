<p align="center"><img src="images/banner-en.png" alt="HiTechCloud Dedicated Server for FOSSBilling"></p>

# HiTechCloud Dedicated Server for FOSSBilling: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

A FOSSBilling product type that delivers HiTechCloud Dedicated Server on activation.

Download: [PowerPoint](hitechcloud-fossbilling-dedicated-en.pptx) · [PDF](hitechcloud-fossbilling-dedicated-en.pdf)

## Physical servers, sold like any other plan

| Before | With this project |
| --- | --- |
| Physical server orders are retyped by hand into the supplier portal | Activation places the order and pays it from your credit |
| A failed payment can turn into a second order | A retry pays the open invoice again, it never orders twice |
| A power cycle needs a ticket and a technician | Power on, off and reboot buttons in the client area |

## What the FOSSBilling module does

<img src="images/features-en.png" alt="Order on activation; Server power; Renewal; Product import; Suspend by power; Cancel and delete">

## From paid invoice to a physical server

<img src="images/flow-en.png" alt="Order activated → Order sent → Credit payment → Server handed over">

## Inside the FOSSBilling module

| Part | What it does |
| --- | --- |
| Service.php | Product type class, built on BaseService of the core |
| Api/Admin.php | Test connection, product import, service info, actions, change package |
| Api/Client.php | Service info and actions; a client reaches only their own orders |
| templates/ | Twig pages for settings, product configuration, admin and client areas |
| manifest.json | Extension name, version and requirements |

## Install on FOSSBilling

1. Extract the release zip into modules/
2. Activate HiTechCloud Dedicated Server & Colocation in Extensions
3. Set OTE sandbox, token and markup, then Test connection
4. Import products, review them and enable what you sell

```bash
cd /path/to/fossbilling
unzip hitechcloud-fossbilling-dedicated-vX.Y.Z.zip \
  -d modules/

# Admin > Extensions > activate
#   HiTechCloud Dedicated Server & Colocation
# module settings: OTE sandbox, token, markup
# Test connection, then Import products
```

## Check these before you sell

- **Not installed in FOSSBilling yet.** Its API calls ran on OTE. The Cloud Server module, generated from the same core, was tested on FOSSBilling 0.8.9
- **Requirements.** FOSSBilling 0.8.x, PHP 8.3+, a HiTechCloud account with a personal token and enough credit
- **Package change through the API.** FOSSBilling has no upgrade hook: call the admin API method change_package of this module
- **Power off is not cancellation.** A suspended server is powered off but stays billed to your HiTechCloud account until you cancel it

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hitechcloud-fossbilling-dedicated-en.pdf)
