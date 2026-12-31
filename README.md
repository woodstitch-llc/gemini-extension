# Woodstitch extension for Gemini CLI

Free text to speech (TTS) in Gemini CLI: have any text read aloud, or make narration and voiceovers in 92 natural stock
voices across 8 languages (English, Spanish, French, Hindi, Italian, Brazilian Portuguese, Japanese, Mandarin). You get a
link to play and download the MP3, or save it straight into your project. Free: 30 minutes of audio a day.

Building with a voice? Woodstitch also runs blinded human listening tests on your TTS audio: vetted US listeners compare
clips in pairs (preference, CMOS) or score them one at a time (MOS naturalness, human or AI?), with 95% confidence intervals.

## Install

```
gemini extensions install https://github.com/woodstitch-llc/gemini-extension
```

Then in Gemini CLI run `/mcp auth woodstitch` to sign in (Google, an emailed link, or "Connect with a key"), and ask:
"read this aloud: …" or "make a documentary-style voiceover of this script".

Nothing runs on your machine: the hosted server at `https://api.woodstitch.com/mcp` does the work. Stock voices only (no
voice cloning). Paid features (more than 30 minutes of audio a day, listening tests) only spend credit after you approve
the price.

Docs: https://woodstitch.com/docs · Support: support@woodstitch.com

MIT © Woodstitch LLC
