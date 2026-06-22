# Vocab Story AI Knowledge Transfer

This document explains the `vocab-story-ai` codebase, how the application works, and how the frontend and backend interact.

## 1. Project Purpose

`vocab-story-ai` is an AI-powered vocabulary story generator. It helps a user create short or long stories from a list of vocabulary words.

The generated output includes:

- a story title
- a coherent story using all supplied vocabulary words
- bolded vocabulary words inside the story
- 3 comprehension questions

The app supports two input workflows:

- Manual word entry
- Excel upload, where each sheet becomes one story

## 2. High-Level Architecture

The project is intentionally small and split into two main parts:

```text
stories.html      Browser frontend
api/story.js      Vercel serverless backend
```

The frontend collects words and story settings, then sends a JSON request to the backend API.

The backend validates the request, builds a Claude prompt, calls Anthropic, and returns the generated story text plus metadata.

Workflow:

```text
User enters words or uploads Excel
        ↓
stories.html prepares word list and settings
        ↓
Frontend sends POST request to /api/story
        ↓
api/story.js builds prompt
        ↓
Anthropic Claude generates story
        ↓
Backend returns JSON response
        ↓
Frontend parses title, story, and questions
        ↓
User can copy, print, or regenerate
```

## 3. File Overview

```text
vocab-story-ai/
├── api/
│   └── story.js
├── stories.html
├── package.json
├── vercel.json
├── README.md
├── KT.md
└── .gitignore
```

### `stories.html`

This is the complete frontend application.

It contains:

- HTML structure
- CSS styling
- JavaScript state management
- manual word tag input
- Excel upload handling
- API calls
- response parsing
- story rendering
- copy and print actions

There is no frontend framework. Everything is plain HTML, CSS, and JavaScript.

### `api/story.js`

This is the Vercel serverless API route.

It contains:

- CORS handling
- request validation
- story prompt construction
- reader-age guidance
- tone/story-type guidance
- Anthropic Claude API call
- JSON response formatting
- error handling

### `package.json`

Defines the package name, Node version, scripts, and dependency on the Anthropic SDK.

Important scripts:

```bash
npm run dev
npm run deploy
```

### `vercel.json`

Configures Vercel function behavior.

Current setting:

```json
{
  "version": 2,
  "functions": {
    "api/story.js": {
      "maxDuration": 30
    }
  }
}
```

The API function is allowed to run for up to 30 seconds.

## 4. Frontend Workflow

The frontend is in `stories.html`.

### 4.1 App State

The main state variables are:

```js
let currentMode  = 'manual';
let currentType  = 'short';
let tags         = [];
let sheets       = [];
let storyResults = {};
let activeTab    = null;
let busy         = false;
```

Meaning:

- `currentMode`: either `manual` or `excel`
- `currentType`: either `short` or `long`
- `tags`: words entered manually by the user
- `sheets`: parsed Excel sheets and their words
- `storyResults`: generated story results for Excel batch mode
- `activeTab`: selected story tab in Excel mode
- `busy`: prevents duplicate generation requests

### 4.2 Manual Entry Mode

Manual entry lets users type words as tags.

Relevant functions:

```js
addTag(raw)
removeTag(i)
renderTags()
generateSingle()
```

Manual behavior:

- User types a word.
- Pressing Enter, comma, or Tab creates a tag.
- Duplicate words are ignored.
- Tags are lowercased.
- Maximum 30 words are allowed.
- Backspace removes the previous tag when the input is empty.

When the user clicks Generate:

```js
generateSingle()
```

This function:

1. Adds any pending typed word.
2. Validates that at least one word exists.
3. Calls the backend API.
4. Renders the returned story.

### 4.3 Excel Upload Mode

Excel mode lets the user upload `.xlsx` or `.xls` files.

Relevant functions:

```js
parseExcel(file)
renderSheetPreview()
generateBatch()
setSheetStatus(i, s)
```

Excel behavior:

- The frontend uses SheetJS from CDN.
- Each workbook sheet becomes one story.
- All cells in a sheet are flattened into one word list.
- Empty values are ignored.
- Words are lowercased.
- Duplicates are removed.
- Only values beginning with a letter are kept.
- Maximum 30 words are used per sheet.

Batch generation runs sequentially:

```js
for (let i = 0; i < sheets.length; i++) {
  const result = await callAPI(s.words, currentType, maxWords);
}
```

This avoids sending all sheet requests at once.

### 4.4 Story Settings

The frontend currently sends these fields:

```js
{
  words,
  genre,
  tone,
  length,
  maxWords
}
```

The backend supports additional fields, but the current UI does not send them:

- `ageGroup`
- `theme`
- `storyType`
- `style`
- `sentenceCount`

### 4.5 API URL

The frontend currently calls:

```js
const API_URL = "https://generatedstories.vercel.app/api/story";
```

For local backend testing, change this to:

```js
const API_URL = "http://localhost:3000/api/story";
```

### 4.6 Response Rendering

Relevant functions:

```js
renderSingle(data)
renderBatch()
switchTab(name)
renderOutputPanel(data)
parseStory(raw)
markdownBoldToHtml(text)
```

The API returns story text as one string. The frontend expects this structure:

```text
Title: Example Title
Story sentence with **word**.
Another sentence.

QUESTIONS:
1. First question?
2. Second question?
3. Third question?
```

`parseStory()` separates:

- title
- story body
- questions

`markdownBoldToHtml()` safely converts:

```text
**word**
```

into:

```html
<strong>word</strong>
```

The story box uses rendered HTML, but user/API text is escaped first to reduce injection risk.

### 4.7 Copy and Print

Relevant functions:

```js
copyText(what)
printOutput()
```

Copy behavior:

- `copyText('story')` copies story text.
- `copyText('questions')` copies numbered questions.

Print behavior:

- Opens a new print window.
- Writes story and question HTML.
- Calls browser print.

## 5. Backend Workflow

The backend is in `api/story.js`.

### 5.1 Runtime and Model

The default model is:

```js
const DEFAULT_MODEL = "claude-sonnet-4-6";
```

The deployed function can override this with:

```text
ANTHROPIC_MODEL
```

The API key must be configured as:

```text
ANTHROPIC_API_KEY
```

### 5.2 CORS

Allowed origins:

```js
const allowedOrigins = new Set([
  "https://lizc71.sg-host.com",
  "http://localhost:3000",
  "http://localhost:5173"
]);
```

`setCorsHeaders(req, res)` checks the request origin.

If the origin is in the allowlist, the response uses that origin. Otherwise, it falls back to:

```text
https://lizc71.sg-host.com
```

If the frontend domain changes, this list must be updated.

### 5.3 HTTP Methods

The API supports:

- `OPTIONS` for CORS preflight
- `POST` for story generation

Any other method returns:

```json
{ "error": "Method not allowed" }
```

### 5.4 Request Validation

The backend requires:

```js
words
```

`words` must be a non-empty array.

The code cleans the words with:

```js
const cleanWords = words
  .map((word) => String(word).trim())
  .filter(Boolean)
  .slice(0, 30);
```

This means:

- values are converted to strings
- leading/trailing spaces are removed
- empty values are removed
- only the first 30 words are used

If no valid words remain, the API returns:

```json
{ "error": "Words list is required" }
```

### 5.5 Story Length Logic

Relevant functions:

```js
sentenceRangeForLength(length)
sentenceInstruction(sentenceCount, length)
```

Rules:

- `long` means 7 to 12 sentences.
- anything else defaults to 4 to 6 sentences.
- if `sentenceCount` is provided and valid, the prompt asks for exactly that number.

### 5.6 Age Guidance

Relevant function:

```js
ageGuidanceFor(ageGroup)
```

Supported age groups:

- `under4`
- `4to5`
- `5to8`
- `9to11`
- `12to14`
- `15to17`
- `18plus`

Each age group defines:

- a human-readable label
- reading-level instructions
- question style instructions

The current frontend does not expose age selection, so most requests use the fallback guidance unless another client sends `ageGroup`.

### 5.7 Story Type Guidance

Relevant function:

```js
storyTypeGuidanceFor(storyType, tone, style)
```

This determines whether the story should be funny, silly, or generally match the selected tone/style.

Special behavior exists for:

- funny
- silly

For older age groups, the prompt asks for more mature humor instead of childish randomness.

### 5.8 Theme Guidance

Relevant function:

```js
themeGuidanceFor(theme)
```

The API uses either:

- explicit `theme`
- or `genre` as fallback

The prompt asks Claude to make the place, objects, and events connected to that theme.

### 5.9 Prompt Construction

The backend builds a prompt containing:

- story type
- reader age label
- reading level guidance
- genre/style
- theme/setting
- vocabulary words
- bolding requirement
- coherent-story requirement
- sentence count requirement
- title requirement
- questions requirement
- age-appropriate safety instruction
- max word instruction

Important prompt requirements:

```text
Include every vocabulary word exactly as provided.
Bold each vocabulary word in the story using markdown, like **word**.
Use the vocabulary words naturally inside one coherent story.
Add a short title using this format: Title: <title>
After the story, include a QUESTIONS section with 3 comprehension questions.
```

The frontend depends on `Title:` and `QUESTIONS:` to parse the response.

### 5.10 Anthropic API Call

The API client is created with:

```js
const anthropic = new Anthropic({
  apiKey: process.env.ANTHROPIC_API_KEY
});
```

The message call uses:

```js
const response = await anthropic.messages.create({
  model: process.env.ANTHROPIC_MODEL || DEFAULT_MODEL,
  max_tokens,
  messages: [
    {
      role: "user",
      content: prompt
    }
  ]
});
```

Token behavior:

- If `maxWords` exists, `max_tokens` is calculated from it.
- The calculated token value is clamped between 500 and 1800.
- Without `maxWords`, `max_tokens` is 1200.

### 5.11 API Response

The successful response includes:

```js
{
  story,
  genre,
  tone,
  length,
  maxWords,
  ageGroup,
  theme,
  storyType,
  sentenceCount,
  wordsUsed
}
```

The frontend mainly uses:

- `story`
- `genre`
- `tone`
- `length`
- `maxWords`
- `wordsUsed`

## 6. Local Development

Install dependencies:

```bash
npm install
```

Run local Vercel dev server:

```bash
npm run dev
```

Set the required environment variable:

```text
ANTHROPIC_API_KEY=your_key_here
```

For local frontend-to-backend testing, update `API_URL` in `stories.html` to the local API URL.

## 7. Deployment Workflow

The backend is designed for Vercel.

Deploy with:

```bash
npm run deploy
```

Required production environment variable:

```text
ANTHROPIC_API_KEY
```

Optional production environment variable:

```text
ANTHROPIC_MODEL
```

The frontend is a static HTML file and can be hosted separately, such as on SiteGround.

If the frontend host changes, update CORS in `api/story.js`.

## 8. Important Integration Points

### Frontend depends on backend output format

The frontend parser expects:

- `Title:` line
- `QUESTIONS:` section
- numbered questions
- markdown bold syntax around vocabulary words

If the prompt changes, test parsing carefully.

### Backend supports more options than frontend sends

The API already supports `ageGroup`, `theme`, `storyType`, `style`, and `sentenceCount`.

The current UI does not expose these fields. They can be added later without major backend changes.

### Excel mode is browser-side only

Excel parsing happens entirely in the browser using SheetJS.

The backend never receives the Excel file. It only receives parsed word arrays.

### Batch generation is sequential

Excel stories are generated one by one. This is slower, but it reduces the risk of rate limits and makes progress tracking simpler.

## 9. Common Changes and Where to Make Them

### Change the deployed API URL

Edit:

```text
stories.html
```

Change:

```js
const API_URL = "https://generatedstories.vercel.app/api/story";
```

### Add a new frontend setting

Edit:

```text
stories.html
```

Add the UI control, then include the value in `callAPI()`.

### Allow a new frontend domain

Edit:

```text
api/story.js
```

Add the domain to:

```js
allowedOrigins
```

### Change story prompt behavior

Edit:

```text
api/story.js
```

Most changes will happen inside:

- `ageGuidanceFor()`
- `storyTypeGuidanceFor()`
- `themeGuidanceFor()`
- the prompt template inside `handler()`

### Change story length rules

Edit:

```js
sentenceRangeForLength(length)
sentenceInstruction(sentenceCount, length)
```

### Change maximum accepted words

Frontend:

```js
tags.length >= 30
```

Backend:

```js
.slice(0, 30)
```

Excel parsing:

```js
.slice(0, 30)
```

Update all three places if the limit changes.

## 10. Testing Checklist

Before deploying changes, test:

- manual word entry
- duplicate word handling
- short story generation
- long story generation
- max word limit toggle
- Excel upload with one sheet
- Excel upload with multiple sheets
- Excel sheet with empty cells
- copy story button
- copy questions button
- print output
- CORS from the production frontend domain
- API behavior when `words` is missing
- API behavior when Anthropic returns an error

## 11. Known Limitations

- The frontend API URL is hardcoded.
- There is no build step or frontend environment variable system.
- The UI does not currently expose all backend-supported options.
- Excel parsing depends on a CDN-hosted SheetJS script.
- The generated response format depends on the model following prompt instructions.
- There are no automated tests in the current codebase.

## 12. Quick Handoff Summary

`stories.html` is the user-facing app. It collects words, parses Excel, sends API requests, and renders story output.

`api/story.js` is the AI backend. It validates input, builds a detailed Claude prompt, and returns the generated story.

The most important contract between frontend and backend is the generated story format:

```text
Title: <title>
<story with **bold vocabulary words**>

QUESTIONS:
1. <question>
2. <question>
3. <question>
```

Preserve that format unless the frontend parser is updated at the same time.
