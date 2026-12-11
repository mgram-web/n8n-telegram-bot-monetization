# Monetize a Telegram bot built in n8n

An n8n workflow that adds two income sources to a Telegram bot you run in n8n:

- **Sponsor tasks.** Before the bot answers, it asks [MGRAM](https://mgram.biz/en?utm_source=github&utm_medium=n8n) for tasks: join a channel, start a bot. The user completes them and taps **Check**. You are paid for every confirmed action.
- **Reply Ads.** After your bot answers, MGRAM sends one short ad from your bot. You are paid per 1,000 impressions.

Bot owners get 70% of every placement, paid out in USDT. MGRAM's advertisers today mostly target Russian-speaking and CIS users, so bots with that audience see the most tasks and ads.

![Workflow](workflow.png)

## How it works

| Step | Node | What happens |
|---|---|---|
| 1 | Telegram Trigger, Settings, Route update | Messages and button presses come in. **Settings** holds the texts and the number of tasks. The **Check** button goes one way, private messages another. Other updates are left on a free output for your own logic. |
| 2 | MGRAM: get tasks | `POST https://api.mgram.biz/tasks` with the user's id and language. |
| 3 | Pending tasks, Tasks to show | Up to 3 open tasks become URL buttons plus a **Check** button. No tasks means the user goes on. |
| 4 | Your bot's reply | Replace this node with your bot's logic (an AI Agent, a database lookup, anything). |
| 5 | MGRAM: show Reply Ad | `POST https://api.mgram.biz/reply-ads/show`. MGRAM picks an ad and sends it from your bot. |
| 6 | MGRAM: check tasks | On **Check**: `POST /tasks/check`. All done: the message changes to "access is open". Not done: an alert. |

The MGRAM nodes continue on error. If the API is slow or unreachable, the user goes straight to your bot's reply, so the bot never stops answering because of ads.

## Setup

1. Open [@mgram](https://t.me/mgram?start=f_n8n_own) in Telegram and connect your bot with its token from @BotFather. MGRAM does not change your bot's webhook, so the n8n Telegram Trigger keeps working.
2. In @mgram open your bot's stats, then **Settings > API access**, and copy the key.
3. In n8n, create a **Header Auth** credential: Name `Authorization`, Value `Bearer YOUR_KEY`. Select it in the three MGRAM nodes.
4. Select your Telegram credential in the Telegram nodes.
5. Import `mgram-telegram-bot-n8n.json` (Workflows > Import from file). Optionally change the texts and the number of tasks (1 to 3) in **Settings**.
6. Replace **Your bot's reply** with your logic and activate the workflow.

Sponsor tasks work from the first user. Reply Ads open once the bot has 50 users.

## Notes

- Tested on n8n 2.50.9 against a mock of the MGRAM API and the Telegram Bot API: no tasks, API down, 1 to 4 tasks, Check done and not done, a group message, another bot button.
- Tasks are shown in private chats only.
- Show ads after a useful answer, not on payment or sign-up screens. MGRAM limits how often one person sees an ad.
- The API reference, webhooks (`task.completed`, `task.refunded`) and SDKs for Python, JavaScript and Go: [api.mgram.biz](https://api.mgram.biz/).

## License

MIT
