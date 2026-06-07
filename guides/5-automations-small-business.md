# 5 Automations Every Small Business Should Set Up in n8n

All of these take under 30 minutes to set up. No code required.

---

## 1. Lead Capture → CRM

**Problem:** You're copying form submissions and emails into your CRM by hand.

**Fix:** Every Typeform submission, webhook, or email inquiry automatically creates a contact in HubSpot, Pipedrive, or any CRM.

**n8n workflow:**
```
Webhook/Typeform Trigger → HubSpot Create Contact node
```

**Time saved:** 3-5 hours/week

📥 **Template:** [`lead-capture-crm.json`](../templates/lead-capture-crm.json)

---

## 2. Automatic Invoice Generation

**Problem:** Every Stripe payment means manually creating a PDF invoice and emailing it.

**Fix:** Stripe payment received → auto-generate branded PDF invoice → email to customer. Zero manual billing.

**n8n workflow:**
```
Stripe Trigger (payment.succeeded) → HTML template → PDF → Email
```

**Time saved:** 2-4 hours/week

📥 **Template:** [`invoice-generation.json`](../templates/invoice-generation.json)

---

## 3. Social Media Monitoring

**Problem:** You don't know when people are talking about your brand.

**Fix:** Track brand mentions across platforms. Get Slack alerts instantly when someone mentions you.

**n8n workflow:**
```
Twitter API → Filter (brand keywords) → Slack notification
```

**Time saved:** 1-2 hours/week + never miss a mention

📥 **Template:** [`social-media-monitor.json`](../templates/social-media-monitor.json)

---

## 4. Daily Standup Digest

**Problem:** Your team spends 15 minutes each morning piecing together what's happening.

**Fix:** Pull calendar events, project updates, and tasks into one morning email. Everyone wakes up informed.

**n8n workflow:**
```
Google Calendar + Notion → Merge → HTML email
```

**Time saved:** 2-3 hours/week across team

📥 **Template:** [`daily-standup-digest.json`](../templates/daily-standup-digest.json)

---

## 5. Backup Everything

**Problem:** You'll wish you had backups when you need them.

**Fix:** Database → daily backup to Google Drive. Notion → weekly export to GitHub. Set and forget.

**n8n workflow:**
```
Schedule Trigger → PostgreSQL query → Google Drive upload
```

**Time saved:** Eliminates catastrophic data loss risk

📥 **Template:** [`database-backup.json`](../templates/database-backup.json)

---

## Getting Started

1. [Install n8n](https://docs.n8n.io/hosting/installation/) (free, 2 minutes)
2. Download any template JSON above
3. In n8n, click **Import from File** and select the JSON
4. Configure your API credentials (one-time setup)
5. Click **Execute Workflow**

Each template includes comments explaining every node. Start with #1 today.
