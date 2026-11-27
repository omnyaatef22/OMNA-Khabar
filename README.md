# Khabar · خبر — a daily Arabic news podcast in n8n

**Live site:** https://omnyaatef22.github.io/OMNA-Khabar/

Every morning n8n reads several Arabic news sites by RSS, merges the same story from different sites, and ranks stories by how many sites covered them. Gemini picks the 5 biggest stories and writes a 2-minute radio script, code checks it, Gemini text-to-speech reads it aloud, and the episode is posted to a Telegram channel with the headlines and links.

An n8n project by **OMNA Automation Studio**. No chat bot, no Meta. Free tools only: RSS, Gemini, Gemini TTS, Telegram, Google Sheets.

## How it works

`Schedule 7:30 → Sheets (Settings, Feeds) → RSS Read per feed → Pick Stories (merge + rank) → Gemini (pick 5 + script, JSON) → Check Script → Gemini TTS → Make Audio (PCM → WAV) → Telegram sendAudio → Sheets (Episodes)`

An Error Trigger in the same workflow logs any failure in the Errors tab and alerts the admin on Telegram.

## Set it up

1. Make a Google Sheet with 4 tabs:
   - **Settings** (`key`, `value`): `channel_id` (e.g. `@your_channel`), `admin_chat_id`, `show_name`, `voice` (e.g. `Charon`), `stories` (5), `hours_back` (24)
   - **Feeds**: `name`, `url`, `active`
   - **Episodes**: `episode_id`, `date`, `title`, `headlines`, `links`, `sources`, `words`, `seconds`, `status`, `posted_at`
   - **Errors**: `time`, `workflow`, `node`, `message`, `execution_url`
2. Create a Telegram bot with @BotFather and add it as an **admin** of your channel.
3. Import `khabar-daily-podcast.json`, connect Google Sheets, Telegram and a Gemini API key (aistudio.google.com), and replace `PASTE_YOUR_GOOGLE_SHEET_ID` in the Sheets nodes.
4. Press **Test workflow**, listen to the episode, then **Publish**. Set the workflow's error workflow to itself.

The workflow file has no credentials or IDs; you connect your own.
