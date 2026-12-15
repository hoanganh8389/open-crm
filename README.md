# Open CRM

<!-- opensilk:campaign:start -->
<p align="center"><a href="https://github.com/hoanganh8389/open-silk"><img src="https://raw.githubusercontent.com/hoanganh8389/opensilk-growth/main/brand/kill-saas-now.svg" alt="KILL SAAS NOW. 10 minutes. 90% already done. If you want. Built for ownership. Powered by reuse. Verified by evidence." width="720"></a></p>

**KILL SAAS NOW. 10 minutes. 90% already done. If you want.** Built for ownership. Powered by reuse. Verified by evidence.

**Kill one SaaS. Own your business.**

- **Own your customers** — [Open Cake](https://github.com/hoanganh8389/open-cake).
- **Own your sales** — [Open-Kiot](https://github.com/hoanganh8389/open-kiot) & [Open POS](https://github.com/hoanganh8389/open-pos).
- **Own your numbers** — [Open-Kế toán](https://github.com/hoanganh8389/open-ketoan).
- **Own your technology** — [OpenSilk](https://github.com/hoanganh8389/open-silk).

**This repo: Own Your Customer Relationships.**

<sub>Kill means ending a subscription by choice, after you migrate, back up and accept the result. Keep your SaaS if it is the right choice.</sub>
<!-- opensilk:campaign:end -->

<!-- [2026-10-09 Johnny Chu - Chu Hoàng Anh] PHASE-0.96 — README của plugin riêng bizcity-twin-crm (Zalo Brain CRM). -->

**Open CRM is the team arm of Zalo Brain.** It turns the conversation ledger that Zalo Brain keeps for every Zalo number into a sales and customer-care operation: pipeline, tasks and handoff, SLA, reports, campaigns and broadcast, B2B accounts, invoices, automated after-sales (Woo recap, CSAT, shipping), email automation, print-ads, service dispatch and the React inbox.

**Author:** Biz Central Brain — Johnny Chu (Chu Hoàng Anh). Bizcity Central Brain, copyright registration certificate No. 8877/2026/QTG.

## Where it lives

| | |
|---|---|
| Folder | `wp-content/plugins/bizcity-twin-crm/` — a **separate plugin**, outside `bizcity-twin-ai` (PHASE-0.96, D96-1) |
| Layout | Flat: `bizcity-twin-crm.php`, `bootstrap.php`, `zalo-brain.json`, `includes/`, `apps/`, `templates/`, `assets/dist/`, `data/`, `manifests/` |
| Git | `github.com/hoanganh8389/open-crm` (its own repository; only PHP + built dist are published — R-PROD-REPO) |
| Requires | **Zalo Brain** = `bizcity-twin-ai` (`Requires Plugins`), PHP 7.4, WordPress 6.0. Activated **per site** — single-site or any subsite; never network-wide (`Network: false`) |
| Licence | **Premium** add-on (1API master tier) |
| Name | Brand **Open CRM** (was “Zalo Brain CRM” until 2026-11-21, owner decision). Owner, the BizCity trademark, the folder slug `bizcity-twin-crm`, the text domain and the `BizCity_`/`bizcity_` prefix are unchanged. <!-- [2026-11-21 04:08 PM Johnny Chu - Chu Hoàng Anh] BRAND-OPEN-CRM --> |
| Earlier home (superseded) | `bizcity-twin-ai/plugins/bizcity-twin-crm/` as "BizCity Twin CRM (Inbox Hub)" 0.32.x, a mandatory bundle — until 2026-10-09 |

## How it is loaded

`bizcity-twin-ai` loads the **CRM spine** (`core/crm`, contract `crm-spine@1`) on every request: contacts, inboxes, conversations, messages, attachments, labels, teams and inbox members, archive receipts, magic links, the channel ingestor and outbound dispatcher, the spine REST routes and the spine DB installer. This plugin boots on top at `plugins_loaded@6`:

1. `BizCity_CRM_Spine::register_extension( zalo-brain.json )` — tells the spine which features it brings (`pipeline`, `tasks`, `sla`, `reports`, …). Core code asks `BizCity_CRM_Spine::has( 'pipeline' )` before touching anything that exists only here, and answers `crm_feature_unavailable` when this plugin is absent.
2. `BizCity_CRM_DB_Installer_Ext` appends its CREATE statements to the spine's single `dbDelta` pass (`bizcity_crm_install_tables`) and runs its migrations on `bizcity_crm_install_migrate`. Own version option `bizcity_crm_ext_db_ver`. Nothing is ever dropped on deactivation.
3. `BizCity_CRM_REST_Controller extends BizCity_CRM_Spine_REST` registers the extension routes under the shared namespace `bizcity-crm/v1`; the spine registered its own routes at priority 9.

Without Zalo Brain the plugin shows one admin notice and loads nothing. Without this plugin, Zalo Brain still receives, answers, archives and scopes every conversation — only the team features are missing.

## What moved where (PHASE-0.96)

| Stays in Zalo Brain (`core/crm`) | This plugin | Dropped 2026-10-09 (archived in `_archived/PHASE-0.96`, not published) |
|---|---|---|
| ledger tables (15), Repository, ingestor, outbound dispatcher, inbox access + staff policy, contracts (Actor/Authority), channel adapters, magic links + admin-chat grants, Guru per inbox, spine REST, spine installer | pipeline, tasks/handoff/kanban, SLA, reports + AI usage, submissions/lead capture, calendar adapter, CSKH tự động (Woo), campaigns/broadcast/QR/loyalty, B2B + invoices, email automation, print-ads, service dispatch, staff admin REST, React SPA, menu "Open CRM", `/crm/` | PHP AI replier (the cell answers now), CRM rule engine (all automation = bizcity-automation), identity-conflict queue (identity has one source of truth: the cell) |

Design and checklist: `bizcity-twin-ai/core/channel-gateway/docs/PHASE-0.96-ZALO-BRAIN-CRM-SPLIT/` (kept local, not published).

## Rules that apply here

- Never `require` a core file by path (D96-4). Core classes are loaded before this plugin or they are not there at all.
- Class, table, REST and capability names are unchanged from the bundled era (`BizCity_CRM_*`, `bizcity_crm_*`, `bizcity-crm/v1`, `bizcity_crm_*` caps).
- All writes go through the Repository + `BizCity_CRM_Event_Emitter` (R-UNIFY); every UI write is a verb button → `ActionSheet` (R-ACTION-SHEET); every flow ≤ 4 steps (R-LEAN-4).

<!-- opensilk:footer:start -->
---

## [KILL SAAS NOW](https://github.com/hoanganh8389/open-silk)

**10 minutes. 90% already done. If you want.**

Kill one SaaS. Own your business.

- **Own your customers** — [Open Cake](https://github.com/hoanganh8389/open-cake).
- **Own your sales** — [Open-Kiot](https://github.com/hoanganh8389/open-kiot) & [Open POS](https://github.com/hoanganh8389/open-pos).
- **Own your numbers** — [Open-Kế toán](https://github.com/hoanganh8389/open-ketoan).
- **Own your technology** — [OpenSilk](https://github.com/hoanganh8389/open-silk).

Start with 90% done. Aim for up to 90% fewer AI tokens.

Tools of the campaign: [Clone Everything](https://github.com/hoanganh8389/clone-everything) · [Excel to Anything](https://github.com/hoanganh8389/excel-to-anything) · [Screenshot to Anything](https://github.com/hoanganh8389/screenshot-to-anything) · [HTML to Anything](https://github.com/hoanganh8389/html-to-anything) · [AgentLess](https://github.com/hoanganh8389/agentless-skill).

**[Powered by OpenSilk](https://github.com/hoanganh8389/open-silk).**

⭐ [Star OpenSilk on GitHub](https://github.com/hoanganh8389/open-silk) · [Report an issue](https://github.com/hoanganh8389/open-crm/issues) — Built in the open by the OpenSilk maintainers.

<sub>Built for ownership. Powered by reuse. Verified by evidence.</sub>

## [BỎ SAAS NGAY](https://github.com/hoanganh8389/open-silk)

**10 phút. 90% đã làm sẵn. Nếu bạn muốn.**

Bỏ một SaaS. Làm chủ doanh nghiệp của bạn.

- **Sở hữu khách hàng** — [Open Cake](https://github.com/hoanganh8389/open-cake).
- **Sở hữu bán hàng** — [Open-Kiot](https://github.com/hoanganh8389/open-kiot) & [Open POS](https://github.com/hoanganh8389/open-pos).
- **Sở hữu số liệu** — [Open-Kế toán](https://github.com/hoanganh8389/open-ketoan).
- **Sở hữu công nghệ** — [OpenSilk](https://github.com/hoanganh8389/open-silk).

Bắt đầu với 90% đã làm sẵn. Hướng tới giảm đến 90% token AI.

Công cụ của chiến dịch: [Clone Everything](https://github.com/hoanganh8389/clone-everything) · [Excel to Anything](https://github.com/hoanganh8389/excel-to-anything) · [Screenshot to Anything](https://github.com/hoanganh8389/screenshot-to-anything) · [HTML to Anything](https://github.com/hoanganh8389/html-to-anything) · [AgentLess](https://github.com/hoanganh8389/agentless-skill).

**[Powered by OpenSilk](https://github.com/hoanganh8389/open-silk).**

⭐ [Star OpenSilk trên GitHub](https://github.com/hoanganh8389/open-silk) · [Báo lỗi](https://github.com/hoanganh8389/open-crm/issues) — Được xây dựng công khai bởi nhóm OpenSilk.

<sub>Xây để sở hữu. Nhanh nhờ dùng lại. Tin nhờ bằng chứng.</sub>
<!-- opensilk:footer:end -->

<!-- opensilk:contact:start -->
**Contact · Liên hệ:** Johnny Chu (Chu Hoàng Anh)

📞 0931576886 · ✉️ [hoanganh.itm@gmail.com](mailto:hoanganh.itm@gmail.com) · [x.com/hlvchu](https://x.com/hlvchu) · [x.com/johnnychubiz](https://x.com/johnnychubiz) · [bizcity.vn](https://bizcity.vn)
<!-- opensilk:contact:end -->
