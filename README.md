# AI Ad Comment Manager (n8n + Meta Ads)

I run Meta ads for e-commerce brands. One problem I keep seeing: the comments under ads get ignored.
Someone asks "do you ship to Canada?" under an ad with $500/day behind it, and nobody answers for two days.
A complaint sits at the top of the ad and kills the conversion rate. Spam links stay up.
And nobody looks at what the comments say about the creative itself.

So I built two n8n workflows that fix this.

## What it does

**1. Ad Comment Manager** (runs every 15 minutes)

- Pulls new comments from all active ads
- AI sorts each comment: `question`, `hesitant`, `negative`, `positive`, `confused`, `spam`, `other`
- Writes a suggested reply using **only** the brand's FAQ (no invented prices or promises)
- Saves everything to a table
- Sends the social media manager **one email** with every comment that needs a reply, complaints first, each with a "Reply on Facebook →" button

**2. Ad Comment Daily Report** (every morning at 8:00)

- Per ad: % positive, % buying interest, % negative, % confused, and the top objections
- Flags problems (an ad with 25%+ negative comments, 20%+ confused, spam to hide)
- AI gives each ad a verdict: **scale / keep / clarify / fix**
- Suggests new ad angles taken from real customer questions

## Example output

From the test run on the demo data (52 comments, 5 ads, fictional skincare brand "Lumi Skin"):

**Alert email:** "💬 2 ad comments need a reply (Lumi Skin)": a delivery complaint first, then a shipping question, both with a ready reply from the FAQ. The positive comment was left out because it doesn't need a reply.

**Daily report:** "Lumi Skin ad comments: 25 buying questions, 8 complaints"

| Ad | Verdict | Why |
|---|---|---|
| Vitamin C Glow, before/after | FIX | 55% negative comments |
| Holiday Glow Bundle, 25% off | SCALE | 85% of comments are buying questions |
| Calm Barrier Serum, UGC | KEEP | healthy, no warnings |
| Brand Story video | CLARIFY | 38% don't understand what is being sold |
| Retargeting, reviews | SCALE | high buying interest |

![Comment manager workflow](workflow-comment-manager.png)
![Daily report workflow](workflow-daily-report.png)
![Alert email](alertemail.png)
![Daily report email](reportemail1.png)
![Daily report email](reportemail2.png)
![Daily report email](reportemail3.png)

## Design decisions

- **A human posts the reply, not the AI.** Auto-replying with AI on ads is risky: wrong answers are public, and Meta doesn't like bot-like replies. The AI does the sorting and the first draft, and a person clicks and posts. That's 10 seconds per comment instead of 2 minutes.
- **Replies come from a FAQ file only.** The prompt gets the brand facts and is told to say "we'll message you" when the answer isn't there.
- **Free Groq tier.** The limit is 8,000 tokens per minute and one comment is about 1,600 tokens, so comments go through a loop one by one with a 15-second wait. Slow, but free and nothing gets lost.
- **No comment gets lost.** Comments are checked against the table by `comment_id` before the AI step. If the AI call fails, the comment isn't saved, so the next run picks it up again.
- A fallback model (`gpt-oss-20b`) runs when the main model fails.

## Files

```
ad-comment-manager.json                  # workflow 1
ad-comment-daily-report.json             # workflow 2
ad-comments.json                         # demo data in Meta Graph API format
faq.md                                   # brand facts the AI is allowed to use
```

## Setup

1. Import both workflows into n8n (tested on 2.50.9)
2. Create a Data table `Ad Comments` with these columns: comment_id, ad_id, ad_name, campaign, author, message, created_time, permalink, category, sentiment, summary, objection, suggested_reply (string) and likes (number)
3. Add credentials: Groq API (free) and SMTP
4. Replace `REPLACE_WITH_YOUR_CREDENTIAL` / `REPLACE_WITH_YOUR_DATA_TABLE_ID` and set your emails in the **Config** nodes
5. For a real account: change `comments_url` to the Graph API call `/{ad_account_id}/ads?fields=name,campaign{name},comments{id,message,from,created_time,like_count,permalink_url,is_hidden}` with a token that has `ads_read` and `pages_read_engagement`

## Limitations

- Demo data only. The real Graph API needs a Meta app and page access token
- Instagram comments use a different endpoint (not included)
- One brand per workflow copy

## About me

I'm Vigan Ibrahimi, a Meta ads specialist building AI automations with n8n for e-commerce and lead gen.
[LinkedIn](https://www.linkedin.com/in/viganibrahimii)

© 2026 Vigan Ibrahimi. All rights reserved.
