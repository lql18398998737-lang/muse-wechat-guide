# Muse Personal AI Agent: WeChat Integration Notes & Invite Code

I connected Meta's personal AI agent Muse to WeChat and use it daily from WeChat: research, documents, reminders, images and files. This repo records my hands-on notes, safety caveats, and how new users can claim the invite reward.

> Disclosure: the invite code below is mine. Redeem it within 48 hours of joining and we each receive 1 billion Muse tokens (subject to the terms shown on Muse's invite screen).

## 🎁 Invite code

- Join Muse: https://muse.ai/join
- Invite code: `GNSVTH`
- How to redeem: within 48 hours of joining, open **Settings > Redeem referral code** in the Muse app and enter the code; on muse.ai, use **Settings > General > Usage > Redeem invite code**.

Opening the link alone does not redeem the code — you must complete the step above for the reward to credit.

## What Muse can do

Muse is a personal agent with its own computer, not a plain chatbot:

- Web research, price comparison, trip planning, email and calendar help (each account connection needs your approval)
- Documents, spreadsheets and decks; image and voice generation
- Long-term memory of your preferences, goals and instructions
- Scheduled work and proactive reports while you are away
- Reminders and ongoing tracked items

## Connecting Muse to WeChat (hands-on)

Muse's official messaging channel today is WhatsApp; there is no official WeChat channel. I used community open-source projects that speak Tencent's official iLink interface with QR-code authorization:

- Skill: https://github.com/samirlindskog538-web/muse-wechat-ilink-skill
- Upstream bridge: https://github.com/gfydfhcf/wechat-ilink-muse-bridge

Findings:

1. QR authorization happens on Tencent's servers; no WeChat password is typed.
2. The bot only sees messages sent to it — not your main-account chats, contacts or Moments.
3. Login credentials stay on your own machine. Never share `session.json` or commit it to GitHub.
4. Session lifetime is unpredictable; when it expires you scan again.
5. Audit any third-party bridge before running it: which hosts it contacts and where credentials live.

Only two steps need the human: scan the QR code, then send the bot a first message to bind as owner. Muse can do the rest of the deployment itself.

## FAQ

**What if I miss the 48-hour window?**
The redemption window is the first 48 hours after joining; after that this code can no longer be redeemed, so redeem right after joining.

**Is the WeChat bridge official?**
No. The protocol is Tencent's official iLink, but Muse on WeChat is a community project, not a Meta or Tencent product. Evaluate it yourself before use.

---

If these notes helped, join Muse with the invite code above and we each get 1 billion tokens.
