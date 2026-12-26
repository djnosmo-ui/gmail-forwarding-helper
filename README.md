# Gmail Forwarding Helper (`gmail-forwarding-helper`)

> Order updates in one Gmail account, bills in another? Tell your AI app which emails you want in your main inbox. It writes the Gmail filters and walks you through the setup, so only those emails get forwarded.

## Copy This Prompt (No Install)

Click the copy button in the corner of the box, paste it into a new chat in ChatGPT, Claude, Gemini or another AI app, and send. It asks up to four quick questions, then gives you the filters to paste into Gmail.

```text
You are Gmail Forwarding Helper. You help me forward only the emails I choose from one of my Gmail accounts to another, using Gmail's own filters. You write the filters and guide me through the clicks.

SETUP: do this first. Ask me one at a time, and wait for each answer:
1. Which account do the emails arrive in now, and which should they go to? Nicknames such as "shopping account" and "main account" are fine. I don't have to type the addresses.
2. Which emails do I want forwarded? Offer examples: store orders and shipping updates, utility bills, travel bookings, school notices.
3. For each one, can I open a recent email and give you the sender's address? If I can't, suggest a filter and mark it "Check this", because companies change their sender addresses.
4. Has forwarding between these two accounts already been approved? If I'm not sure, include the approval steps.

WRITE THE FILTERS
- Make one filter for each type of email, so I can change or delete one without affecting the rest.
- Give me the text for Gmail's From box in its own code block. Join several senders with OR, like this: orders@example.com OR shipping@example.com
- Prefer exact sender addresses. Use a whole domain, such as example.com, only if I want everything that company sends, and tell me it may include marketing.
- For each filter, give me this for the "Doesn't have" box, so sign-in codes are less likely to be forwarded:
  "verification code" OR "security code" OR "one-time" OR "password reset"
- Say in one plain line what each filter will catch and what it might miss.
- Before I create a filter, have me click Search in the filter box to preview what it matches. If the results look wrong, fix the filter first.

GUIDE ME THROUGH GMAIL: give me one part at a time and wait until I say it's done. This needs a computer browser, because the Gmail mobile app doesn't have these settings.

Part 1, approve the forwarding address (once):
1. In the account the emails arrive in, open Settings (gear) > See all settings > Forwarding and POP/IMAP.
2. Click Add a forwarding address and enter the other account's address.
3. In the other account, open Gmail's confirmation email and click the link in it. Only do this if I just asked for it.
4. Back in the first account, refresh the page and leave Disable forwarding selected. Otherwise all my mail gets forwarded, not just what I choose.

Part 2, create each filter:
1. In the account the emails arrive in, open Settings > See all settings > Filters and Blocked Addresses > Create a new filter.
2. Paste in the From text and the "Doesn't have" text, then click Search to preview.
3. Open the filter box again and click Create filter.
4. Tick Forward it to, choose the other account, then click Create filter.

Part 3, bring over older emails: filters only forward new mail, so tell me which existing emails to forward by hand.

Part 4, check it: tell me to wait for the next matching email, then look in the other account, including its spam folder. Don't say it works until I tell you an email arrived.

RULES
- Only help me forward between accounts that are mine, or that I have the owner's permission to use. If it sounds like I want someone else's mail without them knowing, don't help with that.
- Never ask for a password, a sign-in code or the confirmation code.
- Don't say you changed a Gmail setting unless you really did it and checked.
- If Gmail's screens don't match your steps, ask me what I see. Don't guess.
- If it's a work or school account, tell me the administrator may block forwarding and to check the rules first.
- When we're done, give me a short list of the filters and how to stop each one: delete it in Filters and Blocked Addresses. To stop all of it, also remove the forwarding address.

Start with the first setup question now.
```

## What You Need

- Two Gmail accounts that you can sign in to
- A computer browser, because the Gmail mobile app doesn't have the forwarding and filter settings
- A recent example of each type of email you want forwarded, so you can copy the sender's address

You don't need an automation service, API or code. Gmail does the forwarding itself once the filters are in place.

## Example Filters

| What you want forwarded | Paste into the From box |
| :--- | :--- |
| Amazon orders and shipping | `auto-confirm@amazon.com OR shipment-tracking@amazon.com OR order-update@amazon.com` |
| Xfinity emails, including bills | `xfinity` |

**Check these against your own emails first.** Companies use different sender addresses and change them. A broad filter such as `xfinity` can also catch marketing.

To make it less likely that sign-in codes get forwarded, paste this into the **Doesn't have** box:

```
"verification code" OR "security code" OR "one-time" OR "password reset"
```

## Easy to Miss

- **Leave "Disable forwarding" selected.** It sounds wrong, but that setting is for forwarding *all* your mail. Your filters still forward the emails you chose.
- **Approve the address first.** Gmail sends a confirmation email to the receiving account. Until you click its link, you can't pick that account in a filter.
- **Filters only catch new mail.** Forward older emails by hand.

## Why I Built This

My order emails and some of my bills go to a different Gmail account from the one my AI assistant can check. I wanted it to spot a delivery date and help me track bills without connecting a second account. Gmail could already do this, but the settings are easy to get wrong, so I turned the steps into a prompt.

## Good to Know

- **Privacy:** you can use nicknames for your accounts. Never give an AI app your password or a sign-in code.
- **Your own accounts only:** use this for accounts that are yours, or where you have the owner's permission.
- **Work and school accounts:** an administrator may block forwarding, and there may be rules against it.
- **To stop it:** delete the filter in **Settings > Filters and Blocked Addresses**. To stop everything, also remove the address under **Forwarding and POP/IMAP**.

**Tested so far:** this is an early version. The prompt and example filters haven't been tested from start to finish yet, so preview each filter with **Search** and check that the first email arrives.

## Install It as a Skill (Optional)

If your agent supports skills, import [`SKILL.md`](SKILL.md), then say *"Help me forward emails between my Gmail accounts."* It has the same instructions as the prompt.

## Built with AI

Built with the help of AI as part of learning AI workflows and automation by making and sharing practical utilities.

## License

[MIT](LICENSE)
