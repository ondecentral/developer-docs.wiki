## Summary

Publish the **Instagram influencer ROI guide**. It's written for one customer: 15 commission-only Instagram influencers, each with their own Shopify discount code, who wants to separate the positive-ROI influencers from the negative-ROI ones. Generalize it later. The end-to-end conversion-metrics walkthrough will be a separate guide.

The Google Doc ("Multi-creator Campaign Documentation", internal) has been rewritten to the text below. All 15 original screenshots are kept at full resolution (2048px wide, the largest Google Docs serves) on the `docs/multi-creator-guide-assets` branch under `assets/multi-creator-guide/`.

---

# Instagram influencer ROI guide

This guide sets up one campaign for your Instagram influencers and shows which ones make you money and which ones lose you money. Each influencer gets their own tracking link that applies their Shopify discount code, and Lucia credits each sale to the link the buyer clicked.

## Before you start

Make sure Lucia conversion tracking is set up on your Shopify store. Without it, no sales show up.

Write down three numbers:
- Your average profit margin, for example 50%.
- The commission you pay, for example 10%.
- What your time with each influencer costs per month, for example 2 hours × $50 = $100.

## Create the campaign

Log in at [app.luciaprotocol.com](https://app.luciaprotocol.com) and click **Campaigns** in the right-hand panel.

![All campaigns](https://raw.githubusercontent.com/ondecentral/developer-docs/ac755693bd5f38dd6f9e5ec25cfdf3bdac39e12e/assets/multi-creator-guide/01.png)

Click **Create your first campaign** (or **New campaign**) and choose **Multi-creator**.

![Campaign type: Multi-creator](https://raw.githubusercontent.com/ondecentral/developer-docs/ac755693bd5f38dd6f9e5ec25cfdf3bdac39e12e/assets/multi-creator-guide/02.png)

Enter a campaign name and set the destination URL to your store.

![Name, destination, platforms](https://raw.githubusercontent.com/ondecentral/developer-docs/ac755693bd5f38dd6f9e5ec25cfdf3bdac39e12e/assets/multi-creator-guide/03.png)

Under **Platforms**, select only **Instagram**. (The screenshot also has Gmail and X selected; you don't need them.)

## Set the budget

![Budget step](https://raw.githubusercontent.com/ondecentral/developer-docs/ac755693bd5f38dd6f9e5ec25cfdf3bdac39e12e/assets/multi-creator-guide/04.png)

Choose **Pay per result**, since your influencers are paid commission.

**Turn on Cap spend per link.** This is the step that makes ROI work: it lets you give each influencer their own cost. (It's off in the screenshot above.)

For the total budget, enter 15 × your monthly time cost, for example 15 × $100 = $1,500.

## Add one link per influencer

![Links step, empty](https://raw.githubusercontent.com/ondecentral/developer-docs/ac755693bd5f38dd6f9e5ec25cfdf3bdac39e12e/assets/multi-creator-guide/05.png)

Click **Add influencer link** once for each of your 15 influencers, or create the links with the Claude or Codex MCP.

![Domain dropdown](https://raw.githubusercontent.com/ondecentral/developer-docs/ac755693bd5f38dd6f9e5ec25cfdf3bdac39e12e/assets/multi-creator-guide/06.png)

Set the domain to **libqc.org**, or to your own custom domain.

![Default links](https://raw.githubusercontent.com/ondecentral/developer-docs/ac755693bd5f38dd6f9e5ec25cfdf3bdac39e12e/assets/multi-creator-guide/07.png)

For each link, fill in:
- **Name:** the influencer's Instagram handle.
- **Platform:** Instagram.
- **Destination:** your store link with their code on the end, for example `yourstore.com/collections/sale?discount=THEIRCODE`. Use this `?discount=` form; it keeps Lucia's tracking on the page.
- **Spend cap:** your monthly time cost for that influencer. This field only appears when **Cap spend per link** is on.

![Alice: discount=VIVE20](https://raw.githubusercontent.com/ondecentral/developer-docs/ac755693bd5f38dd6f9e5ec25cfdf3bdac39e12e/assets/multi-creator-guide/08.png)

![Bob: discount=BLACKFRIDAY25](https://raw.githubusercontent.com/ondecentral/developer-docs/ac755693bd5f38dd6f9e5ec25cfdf3bdac39e12e/assets/multi-creator-guide/09.png)

![Charlie: discount=BLACKFRIDAYBOGO](https://raw.githubusercontent.com/ondecentral/developer-docs/ac755693bd5f38dd6f9e5ec25cfdf3bdac39e12e/assets/multi-creator-guide/10.png)

Each influencer now has their own short link and their own code. (Charlie is set to X in these screenshots; choose Instagram for every influencer.)

## Launch and share the links

Click **Continue to review**, check everything, then click **Launch campaign**.

![Review step](https://raw.githubusercontent.com/ondecentral/developer-docs/ac755693bd5f38dd6f9e5ec25cfdf3bdac39e12e/assets/multi-creator-guide/11.png)

Send each influencer their **short link** (not just their code) for their bio and stories. A sale only counts when the buyer clicks the link. Someone who types the code at checkout without clicking isn't credited to anyone.

Your campaign now appears under **Campaigns**.

![Campaigns list](https://raw.githubusercontent.com/ondecentral/developer-docs/ac755693bd5f38dd6f9e5ec25cfdf3bdac39e12e/assets/multi-creator-guide/12.png)

Click the **⋯** menu on the right and choose **Open campaign**.

![Row actions menu](https://raw.githubusercontent.com/ondecentral/developer-docs/ac755693bd5f38dd6f9e5ec25cfdf3bdac39e12e/assets/multi-creator-guide/13.png)

The campaign's **Overview** tab lists every link. Spend isn't tracked yet, so ignore the **Budget used** and **Health checks** cards.

![Campaign overview](https://raw.githubusercontent.com/ondecentral/developer-docs/ac755693bd5f38dd6f9e5ec25cfdf3bdac39e12e/assets/multi-creator-guide/14.png)

## Find your positive-ROI influencers

Open the **Links** tab, set the date range to **All time**, and sort by **Return**. Return is the revenue an influencer brought in divided by the spend cap you gave them. Click a row to see its details.

![Links tab](https://raw.githubusercontent.com/ondecentral/developer-docs/ac755693bd5f38dd6f9e5ec25cfdf3bdac39e12e/assets/multi-creator-guide/15.png)

Compare each influencer's Return with your break-even number:

> **Break-even Return = 1 ÷ (margin − commission)**
> With a 50% margin and 10% commission, that's 1 ÷ 0.40 = 2.5x.

- Above 2.5x: positive ROI. Keep them.
- Below 2.5x: negative ROI. Drop them or renegotiate.

Give each influencer about 30 days of sales before you judge them.