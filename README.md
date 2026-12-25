# Customer Support Reply Assistant

A Claude skill that helps small businesses reply to customers quickly and courteously. It reads a customer message, identifies the issue, drafts a reply using the business's own policies, and flags cases that need a person to take over.

## Who it is for

Small business owners and their staff, such as shops, salons, food delivery services, and online sellers, who handle customer messages by email, chat, social media, or messaging apps.

## Tone

Warm and professional. Short sentences, empathy before solutions, and no defensive wording. You can change this in `SKILL.md`.

## What it does

- Reads customer messages and identifies the issue type and urgency
- Drafts a ready-to-send reply, with placeholders for anything missing
- Offers a second, alternative draft when the right tone is unclear
- Writes a short internal note for the team
- Creates reusable templates for common questions (delivery, refunds, bookings)
- Flags cases for a human: legal threats, health or food safety, suspected fraud, and repeated unresolved contacts
- Replies in English or Bangla, matching the customer's language

## What it does not do

- It cannot look up orders, payments, or customer accounts unless a connector is active in your chat.
- It cannot promise refunds or deadlines your policy does not cover.
- It does not send messages. You review and send each reply.
- It does not keep customer records between chats.

## How to use it

Paste the customer's message and tell the assistant your policies. Examples:

- "Customer says the order is late. Delivery takes 3 to 5 working days. Sign off as Sadia, Customer Care."
- "Draft a reply to this refund request. Our return window is 7 days, and the item must be unused."
- "Write a template for booking changes. We charge a 200 BDT fee for changes within 24 hours."
- "Customer is angry about a damaged item. Is this one for a human to handle?"
- "একজন গ্রাহক জানতে চাচ্ছেন তাঁর অর্ডার কখন আসবে। উত্তরটা বাংলায় লিখে দাও।"

If the assistant needs your policies, business name, or sign-off name, it will ask once, then go ahead.

## Placeholders

When a detail is missing, the assistant uses square brackets in the draft, such as `[refund window]` or `[customer name]`. Fill these in before sending.

## Escalation rules

The assistant flags these for a human before drafting:

| Case | Why |
| --- | --- |
| Legal threats, regulators, or media | Needs a decision from the owner |
| Injury, food safety, or allergy concerns | Health and safety risk |
| Suspected fraud, stolen card details, or a data breach | Security risk |
| Payment disputes above your set amount | Financial decision |
| Two or more unresolved contacts about the same issue | The customer needs a different route |
| Anything involving a minor or vulnerable person | Needs careful handling |

You can change the amount threshold in `SKILL.md`.

## Privacy

Do not paste passwords, PINs, OTPs, or full card numbers into the chat, and do not ask customers for them. The assistant masks account and contact details in drafts.

## Files in this folder

- `SKILL.md`: the instructions Claude follows when the skill is active
- `README.md`: this guide for people who install or review the skill

## How to install

1. Download or copy the `customer-support-assistant` folder.
2. In Claude, open the skills section of your settings and add the folder as a new skill. If you use a Project, you can paste the contents of `SKILL.md` into the Project instructions instead.
3. Start a new chat, paste a customer message, and add your policies.

## Customising

- **Tone:** edit the **Role** and **Tone guide** sections of `SKILL.md`.
- **Escalation amount:** edit the payment dispute line in the **Escalation** section.
- **Templates:** add your own standard replies under a new heading in `SKILL.md`.
- **Order lookup:** add a connector to your order or helpdesk system in your Claude settings, then update the **What you cannot do** section.

## Version

Version 1.0. Built for small business clients. Warm, professional tone.
