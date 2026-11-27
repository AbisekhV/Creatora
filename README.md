# CREATORA + TORA (Expo starter)

A first mobile UI prototype for CREATORA, featuring Tora AI home, chat, voice screen, section navigation, and light/dark themes.

## Run locally

1. Install Node.js LTS.
2. Open this folder in a terminal.
3. Run `npm install`.
4. Run `npx expo start`.
5. Scan the QR code with Expo Go, or press `a` for Android / `i` for iOS simulator.

## What's working in this prototype

- Home screen and quick-action navigation.
- Tora chat interface with local demo responses.
- Tora voice screen with text-to-speech introduction (Expo Speech).
- Studio, Insights, Collaborations and Earnings placeholder workspaces.
- Light/dark theme toggle.

## Not connected yet

The chat replies are local demo logic, not live OpenAI responses. Microphone speech-to-text, video upload/analysis, social platform APIs, user authentication, cloud database, brand discovery and payment integrations are not connected yet. Demo metrics are illustrative only.

## Next implementation milestone

Connect Supabase authentication and creator profile data, then connect Tora to a secure backend endpoint that calls the OpenAI API. Keep API keys on the server, never in the mobile app.
