# ACE — AI Career Explorer

A beginner-friendly portfolio MVP for student career exploration. Students enter their education, interests, coding level and current skills. ACE produces three suggested career paths, identifies skills to explore and gives a practical learning roadmap.

## Features
- Student profile form and skill selection.
- Rule-based career-path matching.
- Skill match and skill-gap summary.
- Career-specific next-step roadmap.
- Responsive single-page interface.
- No account, paid service or API key required.

## Run locally
1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Complete the profile and select **Explore my career paths**.

## GitHub Pages (optional)
In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save. Wait for GitHub Pages to publish the site; the Pages panel will show the actual URL.

## Important scope and limitations
This version is a front-end MVP using transparent, rule-based matching. It does **not** currently connect to Claude, Gemini or other live AI APIs, and it does not have a backend or persistent user accounts. Do not describe recommendations as AI-generated until a real AI integration is implemented and tested.

Claude, Gemini, Google Antigravity and OpenAI Codex may be used as development assistants. List them as tools used in development only if you actually used them and can explain how.

## Suggested next improvements
- Add a FastAPI backend and persistent database.
- Integrate a live AI provider through a secure backend (never expose API keys in browser JavaScript).
- Add validated career/skill data sources.
- Add automated UI and API tests.
- Add accessibility and usability checks.

## Portfolio note
This is a learning project. Before presenting it in an interview, understand the matching logic in `index.html`, test multiple profile combinations, and be able to explain the limitations.
