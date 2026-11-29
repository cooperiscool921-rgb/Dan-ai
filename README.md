# DAN AI — real AI chat website

This is a mobile-friendly chat website backed by the OpenAI Responses API. It supports normal AI chat and optional live web search.

## Important
- The website is a real AI client, not an unrestricted or all-powerful AI.
- API usage may cost money. Have a parent/guardian help with any account, billing, and deployment setup.
- **Never put an API key in `index.html`, JavaScript sent to browsers, or a public repository.** The function reads it from Netlify's server-side environment variables.
- The API key is not included in this project.

## Deploy on Netlify
1. Create a new Git repository and upload the contents of this folder, or upload the project to a Git provider.
2. In Netlify, choose **Add new site → Import an existing project** and select that repository.
3. In the site's environment variables, add `OPENAI_API_KEY` with the API key supplied by the account owner. Keep it secret.
4. Optionally add `OPENAI_MODEL` with a model available to that API account. The default is `gpt-6.2-sol`.
5. Deploy the site. Open its Netlify URL and send DAN a message.

## Features
- Responsive iPhone-friendly chat interface
- Real model responses through `/v1/responses`
- Optional web search using the Responses API `web_search` tool
- Recent chat history stored in this browser only
- Quick-start prompts for website creation, recipes, coding, place searches, and security research
- Website help can generate complete HTML/CSS/JavaScript in chat
- Recipe help can provide ingredients, steps, and practical food-safety notes

## Notes
The browser stores the recent conversation locally. This starter does not include user accounts, cloud-synced history, image generation, or interactive map widgets yet. Those can be added in later versions.
