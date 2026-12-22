# Khumly Odoo agent: AI sales reports from Odoo and ERPNext

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**khumly-odoo-agent turns a day of ERP data into a short owner's report written by your own Khumly AI agent: today's
Odoo sales orders, or a day's ERPNext sales invoices.** It reads the ERP with the ERP's own API key, sums the data up
on your server, and sends the agent only the totals, never the raw database.

TypeScript (Odoo) and Python (ERPNext) · official Khumly SDKs · `--dry-run` without the agent · MIT licence

[Odoo example on the docs site](https://agent.khumly.com/docs/examples/odoo-sales-insights) ·
[ERPNext example](https://agent.khumly.com/docs/examples/erpnext-python) ·
[Guide: ERP reports with approvals](https://agent.khumly.com/docs/guides/odoo-erpnext-reports-approval) ·
[API reference](https://agent.khumly.com/docs/api) · [More examples](https://github.com/khumly/khumly-examples)

| Folder | ERP | Language | What it does |
|---|---|---|---|
| [odoo-sales-insights](odoo-sales-insights/) | Odoo 14–18, Odoo.sh, Odoo Online | TypeScript (Node 22.6+) | today's confirmed `sale.order` records → headline numbers, top customers and products, anything unusual, three actions for tomorrow |
| [erpnext-python](erpnext-python/) | ERPNext / Frappe | Python 3.9+ | a day's submitted Sales Invoices → a finance summary (sales, returns, money to collect), optionally posted back as a Comment |

## Install

Odoo (TypeScript):

```sh
git clone https://github.com/khumly/khumly-odoo-agent.git && cd khumly-odoo-agent/odoo-sales-insights && npm install
```

ERPNext (Python):

```sh
cd khumly-odoo-agent/erpnext-python && pip install -r requirements.txt
```

`npm install` fetches the Khumly SDK `@khumly/agent` from npm; `requirements.txt` fetches `khumly` from PyPI. Neither
SDK has dependencies of its own.

## Quickstart

```sh
export KHUMLY_API_KEY="khk_..."            # my.khumly.com/developers ("API and SDK"), scope chat

# Odoo
export ODOO_URL="https://mycompany.odoo.com" ODOO_DB="mycompany" ODOO_USER="me@example.com" ODOO_API_KEY="..."
npm run dry-run        # prints the data, calls no agent
npm start              # the report

# ERPNext
export ERPNEXT_URL="https://erp.example.com" ERPNEXT_API_KEY="..." ERPNEXT_API_SECRET="..."
python summary.py --dry-run
python summary.py --comment-doctype Company --comment-name "My Company"
```

Run either from cron at the end of the day. Each folder's README has every option.

## What you get

| Feature | How |
|---|---|
| Your data stays home | The ERP is read and summed up on your server; the agent gets totals by customer, product and status, not customer records |
| Safe to try | `--dry-run` checks the ERP side and calls no agent |
| Report language | `REPORT_LANGUAGE` (default `English`) |
| Back into the ERP | The ERPNext script can post the summary as a Comment on any document |
| Approvals | When the agent wants to do something with consequences it asks first; the question waits at `GET /v1/approvals` until a person answers |
| Keys | ERP and Khumly keys come from environment variables, never from the code |

## REST API, SDK, MCP connector or remote MCP URL: which one?

| You want to | Use | Where | Status today |
|---|---|---|---|
| Call your agent from any language, a low-code tool or `curl` | **REST API** (Agent API v1) | `https://agent.khumly.com/v1`, described by [OpenAPI 3.1](https://agent.khumly.com/v1/openapi.json) | Live; needs an API key |
| Call your agent from Python or TypeScript, with retries, streaming and types | **SDK** | [`khumly`](https://github.com/khumly/khumly-python) on PyPI, [`@khumly/agent`](https://github.com/khumly/khumly-js) on npm | Live; needs an API key |
| Let an AI app that supports remote MCP servers (Claude, ChatGPT, Cursor, VS Code, Claude Code) search Khumly | **Remote MCP URL** | `https://mcp.khumly.com/mcp` (Streamable HTTP) | Live for the public, read-only tools; no key |
| Connect an MCP client that only runs local (stdio) servers | **MCP connector** | [`@khumly/mcp`](https://github.com/khumly/khumly-mcp) | Ready in its repository; not on npm yet |
| Give an MCP client your own assistant's tools (Flows, the studios, plugin search) | Remote MCP URL or the connector, with an API key that has the `mcp` scope | as above | Being rolled out: until it reaches your account, the server answers with the public tools only |

The REST API also has endpoints the SDKs do not wrap yet, such as Book Studio (`/v1/books`) and Audio Studio
(`/v1/audio`): see the [API reference](https://agent.khumly.com/docs/api).

## Why the data is summed up first

The agent gets what the report needs (totals by customer, product, status), not customer records. That keeps the
message small, keeps personal data at home, and makes the answer cheaper.

## FAQ

### What is Khumly?

Khumly is an AI platform where people get real work done with their own AI agent, Khumly Agent, and sell and earn on
the Khumly marketplace. Developers connect to it in three ways: the Agent API (REST), the official SDKs for Python and
TypeScript, and Khumly's Model Context Protocol (MCP) server. Khumly is built by a Southeast Asian team, open first in
Singapore and Malaysia.

### Which Odoo and ERPNext versions work?

The Odoo example works with Odoo 14–18, Odoo.sh and Odoo Online, over JSON-RPC with an Odoo API key. The ERPNext
example uses the Frappe REST API with an API key and secret.

### What data leaves my server?

Only the summary the report needs: totals and the names of the top customers and products. The raw orders, invoices
and customer records stay in your ERP and on your server.

### How do I get the report every day?

Run the script from cron (or Windows Task Scheduler) at the end of the day; the Odoo folder's README has a ready cron
line. A Khumly schedule cannot reach your ERP by itself, so the job runs on your server.

### Is it free?

Yes, to start. The SDKs, the MCP connector and the examples are free and open source (MIT). The public tools of
Khumly's MCP server need no account and no key. New Khumly accounts get starter credits, so you can try the Agent API
without paying; after that, your agent's work is paid with credits.

### What does it cost?

The API itself costs nothing extra in v1. What your agent does is charged to your Khumly credits, exactly as on
khumly.com/ai. After the starter credits, pay as you go with top-up credits that never expire, or choose a monthly or
yearly plan. Each of the assistant's tools says how it is paid: `free` (never uses credits), `metered` (steps that use
AI or media spend credits as they run) or `estimate_first` (you get the price first, and paid work starts only with
the price you accepted). Current prices, in your currency: [khumly.com/pricing](https://khumly.com/pricing). How
pay-as-you-go credits work for the API:
[agent.khumly.com/docs/guides/pay-as-you-go-agent-api](https://agent.khumly.com/docs/guides/pay-as-you-go-agent-api).

### Do I need an API key, and where do I get one?

For the Agent API and the SDKs, yes. Open [my.khumly.com/developers](https://my.khumly.com/developers) ("API and
SDK"), create a key, choose its scopes and copy it: it is shown once. The public MCP tools need no key. A key acts as
**you** and spends **your** credits: keep it on a server (never in a web page, a phone app or a repository), give it
only the scopes it needs, and revoke it there if it leaks. A revoked key stops working within a minute.

### How is the Khumly Agent API different from a model API?

A model API returns text. The Agent API runs your whole Khumly agent for every message: it can read the images you
send, use its tools and plugins, write files to its workspace, and ask for approval before risky actions. You send the
task; the agent does the work and gives you the result. It is the same agent, with the same sessions, files and
credits, as on [khumly.com/ai](https://khumly.com/ai).

### Is Khumly open source?

The client code is: the SDKs, the MCP connector and the examples are MIT-licensed. The Khumly service, the Agent API,
the MCP server, the plugin library index, the models and the brand are not open source; you use them under
[Khumly's terms](https://khumly.com/terms). See [NOTICE.md](NOTICE.md) and [TRADEMARKS.md](TRADEMARKS.md).

## Links

- Khumly for developers: [khumly.com/developers](https://khumly.com/developers)
- Docs: [agent.khumly.com/docs](https://agent.khumly.com/docs) · API reference:
  [agent.khumly.com/docs/api](https://agent.khumly.com/docs/api)
- OpenAPI 3.1: [agent.khumly.com/v1/openapi.json](https://agent.khumly.com/v1/openapi.json)
- MCP server: `https://mcp.khumly.com/mcp` · Server Card:
  [mcp.khumly.com/mcp/server-card](https://mcp.khumly.com/mcp/server-card)
- API keys: [my.khumly.com/developers](https://my.khumly.com/developers) · Pricing:
  [khumly.com/pricing](https://khumly.com/pricing) · Help: [khumly.com/help](https://khumly.com/help)
- Repositories: [khumly-python](https://github.com/khumly/khumly-python) ·
  [khumly-js](https://github.com/khumly/khumly-js) · [khumly-mcp](https://github.com/khumly/khumly-mcp) ·
  [khumly-examples](https://github.com/khumly/khumly-examples)
- For language models: [llms.txt](llms.txt) (this repository) and
  [agent.khumly.com/llms.txt](https://agent.khumly.com/llms.txt)

## License, trademarks and security

The code in this repository is open source under the [MIT licence](LICENSE). The Khumly service, the Agent API, the
MCP server, the plugin library index, the models and the brand are not: see [NOTICE.md](NOTICE.md) and
[TRADEMARKS.md](TRADEMARKS.md). Found a security problem? Please report it privately: [SECURITY.md](SECURITY.md).

Khumly is built by a Southeast Asian team, open first in Singapore and Malaysia.

## Other languages

### ภาษาไทย

ตัวอย่างนี้ให้ AI agent ของคุณบน Khumly เขียนรายงานสั้นๆ สำหรับเจ้าของกิจการจากข้อมูลใน ERP: ใบสั่งขายของวันนี้จาก Odoo หรือใบแจ้งหนี้ขายของวันจาก ERPNext โดยสรุปยอดบนเซิร์ฟเวอร์ของคุณก่อน และส่งให้ agent เฉพาะยอดรวม

- ติดตั้ง: Odoo ใช้ `npm install` ในโฟลเดอร์ `odoo-sales-insights` ส่วน ERPNext ใช้ `pip install -r requirements.txt` ในโฟลเดอร์ `erpnext-python` แล้วลองด้วย `--dry-run` ก่อน
- ค่าใช้งานหักจากเครดิตของบัญชี Khumly คู่มือ: [agent.khumly.com/docs/th/examples/odoo-sales-insights](https://agent.khumly.com/docs/th/examples/odoo-sales-insights)

### Bahasa Melayu

Contoh ini membolehkan ejen AI Khumly anda menulis laporan ringkas untuk pemilik perniagaan daripada data ERP: pesanan jualan hari ini daripada Odoo, atau invois jualan sehari daripada ERPNext. Data dijumlahkan pada pelayan anda dahulu; hanya jumlah dihantar kepada ejen.

- Pasang: `npm install` dalam `odoo-sales-insights` (Odoo) atau `pip install -r requirements.txt` dalam `erpnext-python` (ERPNext), kemudian cuba dengan `--dry-run`.
- Penggunaan ditolak daripada kredit akaun Khumly anda. Dokumentasi: [agent.khumly.com/docs/examples/odoo-sales-insights](https://agent.khumly.com/docs/examples/odoo-sales-insights)

### Bahasa Indonesia

Contoh ini membuat agen AI Khumly Anda menulis laporan singkat untuk pemilik usaha dari data ERP: pesanan penjualan hari ini dari Odoo, atau faktur penjualan sehari dari ERPNext. Data dijumlahkan dulu di server Anda; hanya total yang dikirim ke agen.

- Instal: `npm install` di `odoo-sales-insights` (Odoo) atau `pip install -r requirements.txt` di `erpnext-python` (ERPNext), lalu coba dengan `--dry-run`.
- Pemakaian dipotong dari kredit akun Khumly Anda. Dokumentasi: [agent.khumly.com/docs/examples/odoo-sales-insights](https://agent.khumly.com/docs/examples/odoo-sales-insights)

### Tiếng Việt

Ví dụ này để AI agent Khumly của bạn viết báo cáo ngắn cho chủ doanh nghiệp từ dữ liệu ERP: đơn bán hàng hôm nay từ Odoo, hoặc hóa đơn bán hàng trong ngày từ ERPNext. Dữ liệu được tổng hợp trên máy chủ của bạn trước; chỉ các con số tổng được gửi cho agent.

- Cài đặt: `npm install` trong `odoo-sales-insights` (Odoo) hoặc `pip install -r requirements.txt` trong `erpnext-python` (ERPNext), rồi chạy thử với `--dry-run`.
- Chi phí sử dụng được trừ vào tín dụng của tài khoản Khumly. Tài liệu: [agent.khumly.com/docs/examples/odoo-sales-insights](https://agent.khumly.com/docs/examples/odoo-sales-insights)

### 简体中文

本示例让你自己的 Khumly AI 智能体根据 ERP 数据为老板写一份简短报告：Odoo 中当天的销售订单，或 ERPNext 中某一天的销售发票。数据先在你的服务器上汇总，只把合计数发给智能体。

- 安装：Odoo 在 `odoo-sales-insights` 中运行 `npm install`，ERPNext 在 `erpnext-python` 中运行 `pip install -r requirements.txt`，然后先用 `--dry-run` 试运行。
- 用量从 Khumly 账户积分中扣除。文档：[agent.khumly.com/docs/examples/odoo-sales-insights](https://agent.khumly.com/docs/examples/odoo-sales-insights)
