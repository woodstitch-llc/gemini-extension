# Woodstitch extension for Gemini CLI

Blinded human listening tests on your text-to-speech audio, from inside Gemini CLI. Vetted US listeners compare clips in
pairs (preference, CMOS) or score them one at a time (MOS naturalness, human or AI?), and you get results with 95%
confidence intervals.

## Install

```
gemini extensions install https://github.com/woodstitch-llc/gemini-extension
```

Then in Gemini CLI run `/mcp auth woodstitch` to sign in (Google, an emailed link, or "Connect with a key").
The templates and pricing tools work before you sign in. Nothing runs on your machine: the hosted server at
`https://api.woodstitch.com/mcp` does the work, and your audio goes only to your own study.
Starting a study spends account credit, and only after you approve its quote.

Docs: https://woodstitch.com/docs · Methodology: https://woodstitch.com/research/methodology · Support: support@woodstitch.com

MIT © Woodstitch LLC
