# How to Automate Anything with n8n: A Complete Beginner's Guide

n8n lets you connect apps, process data, and build automations — with code or without. This guide walks you through your first workflow in 10 minutes.

---

## Step 1: Install n8n (2 minutes)

```bash
npm install -g n8n
n8n start
```

Open `http://localhost:5678`. You're looking at the n8n editor.

Or use [n8n.cloud](https://n8n.cloud) for a hosted version — no installation needed.

---

## Step 2: Understand the Building Blocks

Every n8n workflow has three parts:

1. **Trigger** — What starts the workflow. Could be a schedule, a webhook, or an app event.
2. **Nodes** — The steps that do work. Each node connects to an app or processes data.
3. **Connections** — Lines between nodes that pass data forward.

---

## Step 3: Build Your First Workflow (5 minutes)

Let's build: "When I get a new Gmail, log it to Google Sheets."

1. Add a **Gmail Trigger** node — set it to watch for new emails
2. Add a **Google Sheets** node — select your spreadsheet
3. Connect them — Gmail output flows into Sheets
4. Click **Execute Workflow** — done!

That's it. You've automated email logging.

---

## Step 4: Add Logic (3 minutes)

Now let's make it smarter. Add a **Filter node** between Gmail and Sheets:

- Only process emails from `boss@company.com`
- Only process emails with "urgent" in the subject

Now your spreadsheet only gets important emails.

---

## Step 5: Go Further

From here, you can:

- **Add more apps** — Slack, Discord, Shopify, Stripe. n8n connects to 400+
- **Write code** — Add a Function node and write JavaScript for custom logic
- **Schedule it** — Set your workflow to run every hour, every day, or on a cron schedule
- **Use AI** — Connect to OpenAI or local LLMs for text generation and analysis
- **Deploy** — Export your workflow as JSON and share it with your team

---

## Common Questions

**Is n8n really free?**
Yes — self-hosted n8n is completely free with unlimited workflows and tasks. Cloud starts at $20/month.

**Do I need to know how to code?**
No. Basic automations are no-code. Code nodes are optional for advanced logic.

**What apps does n8n support?**
400+ native integrations plus any REST API via the HTTP Request node.

**How is n8n different from Zapier?**
n8n is self-hosted (your data stays with you), supports full JavaScript/Python code, and costs $0 at any scale when self-hosted.

---

## Next Steps

1. [Browse free workflow templates](../templates/)
2. Read [n8n vs Zapier vs Make (2026)](n8n-vs-zapier-vs-make-2026.md) for a detailed comparison
3. Check the [official n8n docs](https://docs.n8n.io/) for advanced features
