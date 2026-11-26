# LinkedIn daily autopilot

**A scheduled LinkedIn publisher that handles both single-image posts and multi-image carousels, with deduplication, retry limits and an audit log.**

Write a week of posts once, drop the copy and images into a Google Drive folder, and this workflow publishes exactly one post a day at its scheduled time. Single images go through n8n's built-in LinkedIn node. Carousels, which that node can't do, go straight to the LinkedIn REST API.

## Architecture

```mermaid
flowchart TD
    A[Publishing clock<br/>every 30 min, 08:30 to 20:00 IST] --> B[Google Drive<br/>find + download<br/>linkedin-schedule.json]
    B --> C[Parse week schedule]
    C --> D[(n8n Data Table<br/>posted log)]
    D --> E{Pick due post<br/>one-a-day guard<br/>dedupe + retry cap}
    E --> F{Route by format}
    F -->|1 image| G[Drive: fetch image]
    G --> H[LinkedIn node<br/>publish]
    F -->|2-20 images| I[Resolve author URN<br/>/v2/me]
    I --> J[Register upload per slide<br/>POST /rest/images]
    J --> K[Drive: fetch each slide]
    K --> L[Verify slide order<br/>+ attach upload URL]
    L --> M[PUT image bytes]
    M --> N[Assemble multiImage post<br/>alt text + escaping]
    N --> O[POST /rest/posts]
    H --> P[(Log posted / failed)]
    O --> P
```

## What makes it robust

| Problem | How the workflow handles it |
|---------|-----------------------------|
| Posting twice in one day | A hard guard in **Pick Due Posts** stops the run if anything already went out today (IST) |
| Weekly post IDs repeat (p01 to p07) | The dedupe key is `post_id + publish_at`, so next week's p01 is never mistaken for this week's |
| A post that keeps failing | Each post gets at most 3 attempts, counted from the failure log, then it is skipped |
| Missed slots | Every run picks the earliest overdue post, so a missed slot publishes on the next run |
| Carousels in the wrong order | **Attach Upload URL** checks the slide count and filenames against LinkedIn's upload slots and refuses to publish a scrambled carousel |
| LinkedIn's reserved characters | Copy is escaped for LinkedIn's "little" text format before posting, so brackets and asterisks don't break the post |
| Accessibility | Every carousel slide gets alt text, e.g. "Topic — slide 2 of 5" |
| Transient API errors | Image registration and uploads retry 3 times with a 2-second back-off |
| Silent failures | Both publish paths send errors to a failure log instead of stopping the workflow |

## The carousel lane, step by step

1. **Get Person URN / Resolve Author URN**: reads the member ID so LinkedIn knows who owns the images and the post.
2. **Register Carousel Image**: `POST /rest/images?action=initializeUpload`, once per slide, returning an upload URL and an image URN.
3. **Find / Download Carousel Image**: pulls each slide from the Drive folder.
4. **Upload Carousel Image**: PUTs the bytes to that slide's upload URL.
5. **Assemble Carousel Post**: builds the `multiImage` body with alt text and escaped copy.
6. **Publish Carousel**: `POST /rest/posts`.

## The schedule file

Put a `linkedin-schedule.json` in your Drive folder, alongside the images. See [`linkedin-schedule.example.json`](linkedin-schedule.example.json):

```json
{
  "id": "p02",
  "when": "2026-12-02T04:30:00Z",
  "local": "Tue 10:00 IST",
  "topic": "5 automations every CMO should run",
  "images": ["p02-1.png", "p02-2.png", "p02-3.png"],
  "text": "Carousel post copy goes here."
}
```

One image means a single-image post. Two to twenty images means a carousel.

## Setup

1. Import [`workflow.json`](workflow.json) in n8n (**Workflows → Import from file**).
2. Add a **Google Drive** credential and a **LinkedIn** credential.
3. On the LinkedIn credential, set **Allowed HTTP Request Domains** to *Specific Domains* with `api.linkedin.com, www.linkedin.com, *.linkedin.com`, so the HTTP Request nodes in the carousel lane can reuse it.
4. Replace `YOUR_DRIVE_FOLDER_ID` in the four Drive search nodes, and `YOUR_DATA_TABLE_ID` in the five Data Table nodes. Create the Data Table with the columns `post_id, publish_at, local_time, topic, post_text, images, status, posted_on`.
5. Open **Publish To LinkedIn** and pick your profile in the Person dropdown.
6. Activate.

## Maintenance notes

- **API version.** The two REST nodes send `LinkedIn-Version: 202610`. LinkedIn retires versions after about a year; if you start seeing HTTP 426, update both to the current `YYYYMM`.
- **Token lifetime.** LinkedIn access tokens last 60 days and standard apps get no refresh token, so the credential needs reconnecting every couple of months.
- **Legacy toggle.** With the credential's Legacy option on, the author lookup uses `/v2/me` (`id`). With it off, use `/v2/userinfo` (`sub`). The resolver reads either field.

## Stack

n8n · LinkedIn REST API (Images + Posts) · Google Drive · n8n Data Tables · JavaScript Code nodes · built with Claude via the n8n MCP server
