# AI video autoposter

**Veo3 video generation + publishing to 9 social platforms, fully automated in n8n.**

Every day this workflow invents a short, scroll-stopping video idea, writes a cinematic prompt for Google Veo3, renders the clip, logs it to Google Sheets and publishes it everywhere at once: Instagram, YouTube, TikTok, Facebook, Threads, X, LinkedIn, Bluesky and Pinterest.

## Architecture

```mermaid
flowchart LR
    A[Schedule trigger<br/>daily] --> B[AI agent<br/>concept + caption<br/>GPT-4.1 + structured output]
    B --> C[(Google Sheets<br/>content log)]
    C --> D[AI agent<br/>Veo3 prompt writer<br/>GPT-4.1]
    D --> E[fal.ai Veo3<br/>queue request]
    E --> F[Wait 5 min]
    F --> G[Fetch rendered<br/>video URL]
    G --> H[(Sheets: log output)]
    H --> I[Blotato<br/>media upload]
    I --> J1[Instagram]
    I --> J2[YouTube]
    I --> J3[TikTok]
    I --> J4[Facebook]
    I --> J5[Threads]
    I --> J6[X]
    I --> J7[LinkedIn]
    I --> J8[Bluesky]
    I --> J9[Pinterest]
```

## How it works

| Stage | Nodes | What happens |
|-------|-------|--------------|
| 1. Ideation | Schedule trigger → AI Agent (GPT-4.1) with a Think tool and a structured output parser | Generates one viral-ready concept, a scene description and a caption with 12 hashtags, returned as strict JSON |
| 2. Prompt engineering | Second AI Agent with a dedicated Veo3 system prompt | Turns the concept into a 750–1,500 character cinematic prompt: character, one line of dialogue, lens, time of day, ambient audio, background |
| 3. Rendering | HTTP Request to `queue.fal.run/fal-ai/veo3` → Wait → status fetch | Submits the job to fal.ai's async queue, waits, then retrieves the finished video URL |
| 4. Logging | Google Sheets append and update | Every idea, prompt and output URL is recorded, so the sheet doubles as a content calendar and audit trail |
| 5. Distribution | Blotato media upload → 9 parallel HTTP posts | One upload, fanned out to every platform with platform-specific settings (YouTube privacy, TikTok AI-generated flag, Facebook page, Pinterest board) |

## Design choices

- **Two agents, not one.** Ideation and prompt-writing are separate steps with separate system prompts, so each can be tuned or swapped without breaking the other.
- **Structured output.** The ideation agent is forced into a JSON schema, so downstream nodes never parse free text.
- **Async rendering.** Video generation takes minutes, so the workflow uses fal.ai's queue API plus a Wait node rather than holding a request open.
- **Honest labelling.** TikTok posts are sent with `isAiGenerated: true`.

## Setup

1. In n8n, go to **Workflows → Import from file** and choose [`workflow.json`](workflow.json).
2. Add credentials:
   - **OpenAI** for both GPT-4.1 model nodes
   - **fal.ai**: a Header Auth credential with `Authorization: Key <your-fal-key>`, used by both Veo3 nodes
   - **Google Sheets** for the four Sheets nodes
3. Replace `YOUR_BLOTATO_API_KEY` in the Blotato nodes (or move it into a Header Auth credential).
4. Put your Blotato account IDs into the **Assign Social Media IDs** node, and delete any platforms you don't use.
5. Select your spreadsheet and sheet in every Google Sheets node, then set the topic in the first AI Agent's prompt.

## Changes from the original template

This workflow started from n8n community template #5035 and was adapted and extended:

- Bluesky and Pinterest now post the generated video instead of a hard-coded placeholder image
- The Wait node is set to the 5 minutes its name promises
- Clearer node names, a setup sticky note on the canvas, and all credential IDs, instance IDs and keys removed

## Stack

n8n · OpenAI GPT-4.1 · LangChain agent nodes · Google Veo3 via fal.ai · Blotato · Google Sheets
