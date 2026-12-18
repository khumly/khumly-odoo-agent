# khumly-odoo-agent

**Your Khumly AI agent reading your ERP: today's Odoo sales orders or ERPNext invoices become a short owner's report,
and only totals, never the raw database, leave your server.**

[Docs](https://agent.khumly.com/docs) · [API reference](https://agent.khumly.com/docs/api) ·
[More examples](https://github.com/khumly/khumly-examples)

| Folder | ERP | Language | What it does |
|---|---|---|---|
| [odoo-sales-insights](odoo-sales-insights/) | Odoo 14–18, Odoo.sh, Odoo Online | TypeScript (Node 22.6+) | today's confirmed `sale.order` records → headline numbers, top customers and products, anything unusual, three actions for tomorrow |
| [erpnext-python](erpnext-python/) | ERPNext / Frappe | Python 3.9+ | a day's submitted Sales Invoices → a finance summary (sales, returns, money to collect), optionally posted back as a Comment |

Both read the ERP with its own API key, sum the data up locally and send the agent one message with the summary.
Both have a `--dry-run` that checks the ERP side without calling the agent.

## Install

### Odoo (TypeScript)

```sh
git clone https://github.com/khumly/khumly-odoo-agent.git
cd khumly-odoo-agent/odoo-sales-insights
npm install
```

`npm install` fetches the Khumly SDK from Khumly's own package host, which works today:
`npm install https://agent.khumly.com/sdk/khumly-agent-latest.tgz`. Coming to npm: `npm install @khumly/agent`.

### ERPNext (Python)

```sh
cd khumly-odoo-agent/erpnext-python
pip install -r requirements.txt
```

`requirements.txt` fetches the Khumly SDK from Khumly's own package index, which works today:
`pip install khumly --extra-index-url https://agent.khumly.com/pypi/simple/`. Coming to PyPI: `pip install khumly`.
The SDK has no dependencies of its own.

## Quick start

```sh
export KHUMLY_API_KEY="khk_…"            # my.khumly.com → "API and SDK", scope chat

# Odoo
export ODOO_URL="https://mycompany.odoo.com" ODOO_DB="mycompany" ODOO_USER="me@example.com" ODOO_API_KEY="…"
npm run dry-run        # prints the data, calls no agent
npm start              # the report

# ERPNext
export ERPNEXT_URL="https://erp.example.com" ERPNEXT_API_KEY="…" ERPNEXT_API_SECRET="…"
python summary.py --dry-run
python summary.py --comment-doctype Company --comment-name "My Company"
```

Run either from cron at the end of the day. Each folder's README has every option.

## Why the data is summed up first

The agent gets what the report needs (totals by customer, product, status), not customer records. That keeps the
message small, keeps personal data at home, and makes the answer cheaper. When the agent wants to do something with
consequences it asks first; those questions wait at `GET /v1/approvals` until a person answers them.

## License

MIT, see [LICENSE](LICENSE). ERP and Khumly keys come from environment variables, never from the code.
