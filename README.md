# Meeting Agenda Builder

A browser tool that turns a list of topics, typed or spoken, into a timed meeting agenda with discussion prompts.

**Live demo:** https://meeting-agenda-builder.vercel.app

## What it does

- Takes your topics by typing or by voice dictation and produces an agenda with start and end times for each item.
- Adds discussion prompts to each agenda item.
- Lets you choose the total length (15, 30, 45, 60 or 90 minutes), the meeting type (team stand-up, strategy session, client call, brainstorm, one-on-one, custom) and the output language (English, German, French, Spanish, Italian, Portuguese).
- Exports the agenda as Markdown, Word (.docx) or PDF, or copies it to the clipboard.

## How it works and where your data goes

The app is a static front end. There is no server of ours and no database.

- Your topics, duration, meeting type and language are sent from your browser directly to the Anthropic API (`api.anthropic.com`) with your own API key. Anthropic processes that request under your account and its own terms.
- Your API key is stored in your browser's `localStorage` (key `agenticsis_agenda_builder_api_key`) and is sent only to Anthropic. Anyone with access to your browser profile can read it, so use a key with a spend limit and remove it on shared computers.
- The agenda is held in memory in the open tab. It is not saved: refreshing or closing the tab erases it, so export what you want to keep.
- Voice input uses the browser's Web Speech API. In Chrome and Edge the audio is processed by the browser vendor's speech service, not by this app. Typing the topics avoids that.
- The page loads its fonts from Google Fonts, so Google sees an ordinary page request from your browser.
- The repository contains no analytics code.

## Run it locally

```bash
npm install
npm run dev      # development server
npm run build    # type-check and production build into dist/
npm run preview  # serve the production build
```

No environment variables are needed: the key is entered in the app. Node.js 18 or newer is recommended.

## Stack

React 19, TypeScript, Vite, Tailwind CSS, jsPDF, docx, file-saver, lucide-react. Calls the Anthropic Messages API directly from the browser.

## Limitations

- Needs your own Anthropic API key; each agenda costs tokens on your account. The model (`claude-sonnet-4-6`) is hard-coded.
- Voice input depends on browser support for the Web Speech API (best in Chrome and Edge) and may need an internet connection.
- The model's reply is parsed as JSON; if it is malformed, the app shows an error and you need to regenerate.
- There are no automated tests.

## Status

Stable free tool. Issues are welcome; there is no feature roadmap.

## License

The code in this repository is licensed under [Apache-2.0](LICENSE). You may use, copy and change it.

Built by Sofía Salazar Mora with Claude Code as pair programmer. A free tool by [Agenticsis](https://agenticsis.ch).
