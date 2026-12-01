# Privacy Policy - Raven Discord Bot

**Last Updated:** December 1, 2026
**Effective Date:** January 31, 2026

## The Short Version

- The Bot stores your Discord user ID plus the gameplay data its features need: music stats, Int Coins balances, game and tournament history, and your linked Riot account if you link one.
- It never stores what you write in chat (except a message that trips the spam guard), never sees your card or bank details, and never stores your raw IP address (the verification page stores hashes of your IP and device, described below).
- If you win a cash prize, it stores the payout username you give it so the operator can pay you.
- Nothing is sold or shared with advertisers. Data is kept on our servers in the United States; the few outside services that see some of it are listed in Section 4.
- Leave the server and your game data is deleted 30 days later. Records needed for fair play, safety and money are kept (Section 6). You can also ask for deletion, or for a copy of your data, at contact@starling.gg.

## 1. Introduction

This policy describes what Raven ("the Bot", "we") collects and why. It goes together with the [Terms of Service](https://raw.githubusercontent.com/Rexergamn/raven-bot-legal/main/TOS.md).

## 2. What We Collect

### 2.1 Discord Basics

Your Discord user ID and username, the channel IDs where you use the Bot, and whether you boost the server. Command use is counted per server, not per person. For voice features: which voice channels you join for music and for how long.

### 2.2 Music

Songs you play (title, source URL), play counts, queue history, and listening statistics.

### 2.3 Economy and Games

Int Coins balances and transaction history (deleted after 14 days, except refunds), casino game results, shop purchases, daily quest and Wordle progress, dungeon runs (classes, floors, outcomes), `/journey` runs and the feedback votes you give on them, trading-card collections and battle results, and clan membership and contributions. Balancing analytics (aggregate coin-flow and game statistics) are derived from this data.

Clans level up on shared activity, so if you are in a clan the Bot periodically checks whether two or more clan members are together in the same voice channel. What is stored is the XP award and its source, not a log of who you were in voice with, and never any audio.

### 2.4 Invites and Server Growth

Which invite link you joined through and who created it (used for invite rewards and join screening), and records of Disboard `/bump` usage (who bumped, when) for bump rewards.

### 2.5 League of Legends

If you link a Riot account: your Riot ID, PUUID and summoner ID, region, account level, and current and historical rank. From these we derive and store an estimated skill rating (MMR) and its history over time, plus an automated smurf-likelihood score with the signals that produced it. Tournament participation is stored too: registrations and role picks, your timezone and the scrim times you say you can play, teams, match results, bracket placement, prize records, and any role guarantee staff give you, with the reason they gave.

**Reputation and reports:** after tournament matches, other participants may rate your sportsmanship or file a misconduct report. Votes, reports, dropouts, and the reputation score derived from them are stored and visible to tournament staff. Your reputation tier, but not the score, can show on your profile and on stream, and clans can use it when deciding who joins.

**Team channels:** while a tournament runs, the Bot counts how many messages you send in your team's text channel and how long you spend in its voice channel, never what you say. It also stores what you pick on the team panel: icebreaker answers, trivia guesses, and whether you're coming to a practice. Your activity feeds the reputation score, and tournament staff are told if you stay quiet for several days.

**Predictions:** the answers you give in prediction polls during a match countdown, and whether they came true.

**Streams and recordings:** tournament matches may be livestreamed and recorded. During a streamed match, a broadcast app run by tournament staff reads the live game (picks, bans, and each player's in-game stats) from the League client on the broadcast computer and sends it to the Bot for the stream overlay. A short hash of that app's IP address is logged for troubleshooting; it belongs to the staff member running the broadcast, never to players. Recordings and clips are stored on the operator's hardware and may be published (see the Terms of Service, Section 4.6).

**Looking For Group:** the groups you host or join, the lobby link you share, which Riot account hosted, the role and tags you pick, which games your group played together and whether you won (checked against Riot's match history), who you pick as your favourite teammate, and any reports you file or that are filed about you. Your picks are private; if two players pick each other, the group's thread is told. Your LFG activity can count toward your reputation.

**Avoid list:** the players you choose never to be put on a team with, and the reason you pick for each. Tournament staff can see these, and staff can add or remove one for you. The player you avoid is never told. If many players avoid the same person for conduct reasons, that person's reputation score can drop.

### 2.6 Prizes

If you place in a tournament with a prize: your placement, the prize amount, and whether it has been paid. Gift-card codes are stored encrypted until they are delivered to you by direct message. For a cash prize, the Bot asks you by direct message for a payout method and username (for example a PayPal username, which may be an email address you choose to give). It is used only to pay you, is visible only to tournament staff, and is kept as the record of the payment. We never receive card or bank details.

### 2.7 Join Screening (Gatekeeper)

When you join a server using the verification gate, the Bot records your join: when your Discord account was created, when you joined, who invited you, and an automated risk score with human-readable flags (for example "account created less than 24 hours ago" or "name closely matches an existing member"). The score is computed from account age, avatar presence, username shape, name similarity to existing members and to banned or removed accounts, join timing patterns, the invite graph, Discord's own spam and AutoMod flags, and, if you complete web verification, its results (Section 2.8). Held joins and moderator decisions (approve/reject) are recorded. If you try to link a Riot account and it isn't found in the region you picked, the last Riot ID you typed is kept on this record. Moderators see it, with your linked account if you have one, on alerts about you.

### 2.8 Web Verification (only if the server enables it)

The server may require a short browser check (a Cloudflare Turnstile captcha) before access, and may ask for it again before a tournament sign-up when the last one is more than six months old. When you complete that page, your IP address is processed **transiently** to derive and store:

- a keyed hash of the IP (HMAC-SHA-256, with a secret key only the operator holds), used only to detect alternate accounts
- country-level location and your internet provider's name (via ip-api.com)
- whether the connection looks like a VPN, proxy, or datacenter
- your browser's user-agent string

The same page also reads a small amount of information from your browser and device, used only to recognise when two accounts verify from the same machine:

- a rendering fingerprint (a test image drawn by your graphics hardware, stored only as a one-way hash) and your graphics card's model name
- your screen resolution and usable desktop area, CPU core count, memory size, and operating system name and version
- your phone's model name, where the browser reports one
- your browser's timezone and language list (compared against the country of your IP to detect VPN use)
- which fonts from a fixed list are installed (a yes or no for each)
- an audio fingerprint: a silent test tone is processed (nothing is played and the microphone is never used) and a number derived from the result is stored
- whether the browser alters or hides these answers (for example by adding noise to the test image, or through an extension or automation tool); an altered answer is not used for matching, and the fact that it was altered is recorded
- a random identifier stored in your browser, which you can remove at any time by clearing site data for the verification page
- whether the device is a phone, tablet, or desktop computer

We do **not** use WebRTC address discovery or any tracking that follows you to other websites. Nothing on this page is used for advertising, and none of it leaves the Bot.

The raw IP is never stored or logged, and this data is visible only to moderators.

**Tournament registration.** Tournaments may require that your verification was completed on a desktop computer rather than a phone, because alternate accounts are hardest to detect on mobile connections. This affects tournament sign-up only, never access to the server itself.

### 2.9 Media Requests

For authorized users: requested titles, titles you follow, request status, and timestamps. If you create a media server account through the bot, the username you chose and the account's ID are stored with your Discord ID. The password is shown to you once and is not stored by the bot. If you leave the server, are banned or lose media access, that account is switched off straight away, and switched back on if you get access again within 30 days. After 30 days it is deleted, and titles that only you requested or followed are removed from the media server. Moderators are told when the account is switched off, switched back on or deleted.

### 2.10 Moderation

Moderation actions taken through the Bot (who, what, when, the stated reason) are logged for audit purposes. So are tournament and server actions taken by staff on the website, and alternate-account flags staff set on the economy, with any coins taken back.

**Suspicious-user reports:** a member can report an account as a scam, bot or advertiser. The report (who reported, who was reported, the reason and any details written) is stored and shown to moderators, who can see who filed it. The reported person is never told who reported them. An account that never completed verification may be banned automatically on a report.

**Spam guard:** if a message you send trips the spam guard, the Bot either times you out or, if your account looks hacked, mutes you until you verify again. It stores a short copy of that message so moderators can see why.

### 2.11 Website Sign-In

If you sign in at app.starling.gg, Discord tells us your user ID, username and avatar (the `identify` permission only; never your email address or your list of servers). We store a sign-in session with those details, which lasts up to 30 days or until you sign out.

### 2.12 Purchases Through Discord

If you subscribe or buy Plumes through Discord, the Bot receives only the entitlement (what your account bought) so it can grant your perks or add your Plumes. We store your Plumes balance and a record of each purchase, spend, refund and chargeback. **Discord handles all payment processing; we never receive your payment details.**

### 2.13 Community Feedback Surveys

If you are sent a feedback survey, we store the answers you submit, the questions you were shown, and which engagement segment you fell into (for example "first-time player" or "hasn't played recently"). Surveys are personalized using data we already hold about your activity on the server (how long you've been here, tournament history, and similar) so we don't ask what we can already answer; that context snapshot is saved alongside your answers. Responses are tied to your Discord account so we can grant the completion reward and avoid asking you twice, and tournament staff can read your answers with your name. If you leave the server, your answers stay but are no longer linked to you (Section 6). You can permanently opt out of survey DMs at any time with the button on the message.

### 2.14 Reports Sent With /suggest

When you send a bug report, request or anything else with `/suggest`, we store what you wrote and any images you add, and send them to our issue tracker (Linear, see Section 4). Images are redrawn first, which removes location and camera data. The report goes with details that help us act on it: your Discord name and ID, the server name, when you joined the server and made your Discord account, whether you boost the server, your linked Riot account and rank, your Raven Score, your tournament record, current event and team, your clan, your Int Coins balance, how many reports you've sent before, and the Bot version. Reputation scores, alternate accounts and join screening results are never included.

### 2.15 What We Do NOT Collect

- what you write in chat. The Bot reads messages to answer FAQ questions and to catch spam, but stores only a message that trips the spam guard (see 2.10)
- private/direct message content (the Bot DMs you, but does not read your DMs)
- voice audio of any kind
- card or bank details
- email addresses (unless you give one as a prize payout username, see 2.6), phone numbers, real names, or addresses
- raw IP addresses (see 2.8; normal Discord bot interactions never expose your IP to us at all)

## 3. How We Use It

- **Running features**: playing music, tracking balances, running games and tournaments, granting roles, fulfilling media requests.
- **Fairness and safety**: enforcing cooldowns, detecting cheating and alternate accounts, screening joins, keeping tournaments balanced, and giving moderators an audit trail.
- **Improvement**: aggregate statistics to balance games and fix bugs.
- **Legal**: complying with law and valid legal requests, and enforcing the Terms of Service.

## 4. Sharing and Third Parties

We do not sell your data, share it with advertisers, or disclose it publicly. We may disclose data when required by law.

Services the Bot talks to, each under its own privacy policy:

- **Discord** ([privacy policy](https://discord.com/privacy)): everything the Bot does flows through Discord, including subscription payments.
- **YouTube** ([privacy policy](https://policies.google.com/privacy)): music streaming, and the platform tournament livestreams may be published on; no personal data of yours is sent by the Bot.
- **Riot Games** ([privacy notice](https://www.riotgames.com/en/privacy-notice)): we look up the Riot account you link to fetch rank and match data.
- **Cloudflare** ([privacy policy](https://www.cloudflare.com/privacypolicy/)): carries traffic to the Bot's web pages (app.starling.gg), and runs Turnstile, the captcha on the optional verification page. Cloudflare receives standard request metadata, including your IP, when you visit those pages.
- **GitHub** ([privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)): hosts the starling.gg website and these documents; GitHub receives standard request metadata when you visit them. The site shows only upcoming tournament names and dates, never player data.
- **Payout services**: if you win a cash prize, the payment is sent through the service you chose (for example PayPal), under that service's own privacy policy.
- **ip-api.com** ([privacy policy](https://ip-api.com/docs/legal)): server-side lookup of country and VPN/proxy indicators during web verification; only the IP is sent, never your Discord identity.
- **Media server platforms** (Radarr/Sonarr/Jellyfin): operated by the bot operator; media requests are forwarded there, and a media server account you create through the bot is made there.
- **Linear** ([privacy policy](https://linear.app/privacy)): our issue tracker. Reports you send with `/suggest` are stored there with your name and the details listed in Section 2.14. Only staff can read them.

## 5. Storage and Security

Data lives in a SQLite database on the operator's own hardware, on a private network, with access restricted to the operator (key-based authentication only). Backups are taken regularly, verified, and then encrypted with `age` (modern X25519 public-key encryption) before the unencrypted copy is deleted; only the operator holds the decryption key. An encrypted copy may also be stored off-site in a private Discord channel, where Discord's privacy policy applies to the (unreadable) file. Backups are deleted once they are six months old, as long as newer backups exist. All data in transit is encrypted: Bot traffic goes over Discord's TLS-secured API, and the Bot's web pages are served over HTTPS only. The one exception is the ip-api.com lookup during web verification (Section 2.8), which ip-api.com's free service offers only without encryption; it carries your IP address alone, never your Discord identity. The Bot also keeps a log of what it does, which can include your Discord ID and username but never your IP address. Log files are deleted after 30 days. Error reports, which can include a Discord ID, also go to a private staff channel. If a breach exposes personal data, affected users will be told in Discord.

## 6. Retention and Deletion

**Leaving the server deletes your data.** When you leave the server, or are removed from it, your data is kept for a **30-day grace period** and restored if you rejoin within it. After 30 days the Bot deletes:

- your Int Coins balance (any coins left go to the server's lottery jackpot) and cooldowns
- shop items you own and the looks you have on
- cards, packs, decks and card battle stats
- dungeon, Wordle, `/journey` and quest progress, and lottery tickets
- music and activity statistics
- scrim availability, LFG settings, titles you follow, and requests to join a clan
- the record of which surveys you were sent, and unused one-time links such as survey links

Your media server account is switched off as soon as you leave and deleted after the 30 days. Titles that only you requested or followed are removed from the media server with it. Losing media access without leaving does the same (Section 2.9).

**Survey answers** stay so the results still add up, but they are no longer linked to you. Your Discord ID, the profile snapshot saved with them (except your region), the event they were about and the exact date are removed, and the staff copy of your answers is deleted. Anything you typed stays as you wrote it.

**Kept after you leave, and why:**

- **Fair play:** tournament, match and LFG history, your Raven Score and its history, dropouts, reputation votes and reports (including ones you gave), conduct records and tournament bans, and your linked Riot accounts. Without these, a player could leave and come back with a clean record, or move a banned Riot account to a new Discord account.
- **Safety:** join screening records, the verification hashes in Section 2.8, spam guard records, suspicious-user reports, and moderation and staff logs.
- **Money:** Int Coins refund records, your Plumes balance and purchases (they are still yours if you come back), and prize and payout records.
- **One-time rewards:** invite, booster and `/journey` discovery records, so a reward is never paid twice.
- **Shared with other players:** clan history, players you chose to avoid (this feeds their reputation), card trades, media requests (other members can follow them), `/journey` graves other players can find, and what the Bot posted in the server, such as brackets and results.
- **Your reports:** `/suggest` reports, including the copies in Linear.
- **Do-not-message list:** if you opted out of survey or outreach messages, that is kept so you are never sent one again.

These are kept for as long as the Bot runs on the server. Website sign-ins end on their own within 30 days.

Deleted data can stay inside an encrypted backup until that backup is deleted, at most six months later (Section 5). If a backup is ever restored, the deletion runs again.

**Asking instead.** You can also ask for your data to be deleted, or for a copy of it (Section 12). We first confirm the request came from your Discord account, and a copy of your data is only ever sent to that account in Discord. For deletion, we remove you from the server and the same data is deleted within one month. You can rejoin afterwards. The records listed as kept stay.

## 7. Your Rights

You can ask, at any time and free of charge, to:

- **Access**: see what data we hold about you, and get a copy in a common format.
- **Correct**: fix inaccurate data (for example relink the right Riot account).
- **Delete**: as described in Section 6.
- **Object or restrict**: object to specific processing, or simply stop using the Bot.

If you are in the EEA or UK, these are your rights under the GDPR. We use your data to run the features you use. The records kept after you leave (Section 6) are kept for our legitimate interests in fair play, safety, stopping ban evasion and keeping money records, and prize payment records also where the law requires them. You can object to any of it, and we will stop unless it is needed for those reasons. You can also complain to your local data protection authority. We answer every request within one month.

## 8. Children

The Bot is not for children under 13 (or the digital-consent age in your country), matching Discord's own minimum age. If you believe a child under 13 has used the Bot, contact the operator. The account is banned from the server and all of that child's data is deleted, except what we need to recognise them if they come back on another account.

## 9. International Transfers

Raven runs on our servers in the United States, so your data is stored and processed there, protected as described in this policy.

## 10. Cookies and Tracking

The Bot uses no analytics, advertising, or cross-site tracking. Its web pages use only what they need to work:

- **app.starling.gg** sets one sign-in cookie when you sign in with Discord. It keeps you signed in for up to 30 days and is removed when you sign out.
- **The optional verification page** stores a random identifier in your browser (Section 2.8) and embeds Cloudflare Turnstile, which may set its own cookies to operate the captcha under Cloudflare's policy.

## 11. Changes

This policy may be updated at any time; the "Last Updated" date changes when it is, and material changes are announced in Discord where feasible. Continued use after a change means you accept the update.

## 12. Contact

For any privacy question or request, including deletion or a copy of your data: email contact@starling.gg, or DM the bot operator on Discord. We answer within one month.

---

**Raven Discord Bot**. Privacy Policy effective January 31, 2026, last updated November 24, 2026.
