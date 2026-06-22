# Vocab Story AI

AI-powered vocabulary story generator for classroom and learning use. The app lets a user enter vocabulary words manually or upload an Excel workbook, then generates age-appropriate stories with comprehension questions using Anthropic Claude.

This README documents only the `vocab-story-ai` codebase.

## What This App Does

- Generates a vocabulary story from a list of words.
- Bolds each supplied vocabulary word in the generated story.
- Adds 3 comprehension questions after each story.
- Supports short stories, usually 4 to 6 sentences.
- Supports long stories, usually 7 to 12 sentences.
- Lets users choose genre and tone.
- Allows an optional maximum word count.
- Supports Excel batch generation where each workbook sheet becomes one story.
- Provides copy buttons for story text and questions.
- Provides print output for classroom handouts.

## Tech Stack

- Frontend: single static HTML file, `stories.html`
- Excel parsing: SheetJS from CDN
- Backend: Vercel serverless function, `api/story.js`
- AI provider: Anthropic Claude via `@anthropic-ai/sdk`
- Runtime: Node.js 20
- Deployment target: Vercel for the API, with the frontend intended for SiteGround or any static host

## Project Structure

```text
vocab-story-ai/
├── api/
│   └── story.js       # Vercel API endpoint for story generation
├── stories.html       # Complete frontend app
├── package.json       # Node package metadata and scripts
├── vercel.json        # Vercel function configuration
├── .gitignore
└── README.md
```

## Frontend Overview

`stories.html` contains the full user interface, styling, and browser-side logic.

Main frontend flows:

- Manual mode: users type words as tags.
- Excel mode: users upload `.xlsx` or `.xls` files.
- Each Excel sheet is parsed as a separate story request.
- The frontend sends requests to:

```js
https://generatedstories.vercel.app/api/story
```

The response is parsed into:

- title
- story body
- comprehension questions
- metadata pills

## Backend Overview

`api/story.js` exposes a POST endpoint that accepts vocabulary words and story options, builds a prompt, calls Anthropic Claude, and returns the generated story.

The backend includes:

- CORS allowlist for the production frontend and local development
- validation for the `words` array
- a 30-word maximum input list
- age-specific writing guidance
- story type and tone guidance
- short and long sentence count guidance
- optional max word count handling
- Vercel function max duration of 30 seconds

## API Request

Endpoint:

```text
POST /api/story
```

Example body:

```json
{
  "words": ["forest", "brave", "lantern"],
  "genre": "fantasy",
  "tone": "engaging",
  "length": "short",
  "maxWords": 200,
  "ageGroup": "5to8",
  "theme": "forest adventure",
  "storyType": "funny",
  "sentenceCount": 6
}
```

Required field:

- `words`: non-empty array of vocabulary words

Optional fields:

- `genre`
- `tone`
- `length`
- `maxWords`
- `ageGroup`
- `theme`
- `storyType`
- `style`
- `sentenceCount`

## API Response

Example response shape:

```json
{
  "story": "Title: The Lantern Path\n...\n\nQUESTIONS:\n1. ...",
  "genre": "fantasy",
  "tone": "engaging",
  "length": "short",
  "maxWords": 200,
  "ageGroup": "5to8",
  "theme": "forest adventure",
  "storyType": "engaging",
  "sentenceCount": 6,
  "wordsUsed": ["forest", "brave", "lantern"]
}
```

## Environment Variables

The backend requires:

```text
ANTHROPIC_API_KEY=your_anthropic_api_key
```

Optional:

```text
ANTHROPIC_MODEL=claude-sonnet-4-6
```

If `ANTHROPIC_MODEL` is not set, the code uses `claude-sonnet-4-6` as the default model.

## Local Development

Install dependencies:

```bash
npm install
```

Run with Vercel dev:

```bash
npm run dev
```

The frontend can be opened from `stories.html`, but the API call inside the file currently points to the deployed Vercel URL:

```js
const API_URL = "https://generatedstories.vercel.app/api/story";
```

For local API testing, change that value to your local Vercel URL, for example:

```js
const API_URL = "http://localhost:3000/api/story";
```

## Deployment

Deploy the backend to Vercel:

```bash
npm run deploy
```

Required Vercel environment variable:

```text
ANTHROPIC_API_KEY
```

If the frontend is hosted on a different domain, update the `allowedOrigins` list in `api/story.js` so browser requests are allowed by CORS.

Current allowed origins:

```js
https://lizc71.sg-host.com
http://localhost:3000
http://localhost:5173
```

## Notes

- Excel upload reads every cell from each sheet, lowercases words, removes duplicates, and keeps up to 30 words per sheet.
- The frontend uses SheetJS from a CDN, so Excel upload needs browser internet access.
- The API supports extra age-group fields, but the current frontend sends only `words`, `genre`, `tone`, `length`, and `maxWords`.
- Generated story output is expected to include `Title:` and `QUESTIONS:` sections so the frontend can render the story and questions separately.
