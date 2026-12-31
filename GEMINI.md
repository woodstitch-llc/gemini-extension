# Woodstitch: free text to speech

`woodstitch_text_to_speech(text, voice="", speed=1.0)` turns text into natural speech and returns:

- `player_url`: a page where the user plays the audio and downloads the MP3. Give the user this link.
- `mp3_url`: the MP3 file itself.
- `duration_s` and `free_remaining_today_s`.

Free, with no payment. Links last 30 days. If the tools need sign-in, tell the user to run `/mcp auth woodstitch` (Google, an emailed link, or "Connect with a key").


## Voices

`woodstitch_list_tts_voices` lists all 92 with language, accent, gender and a short description.

**Genre voices** (natural, 49 of them, each with a name, role and category in `woodstitch_list_tts_voices`): stories, explainers, documentary, characters, ads, faith, kids, trailers, horror, truecrime. When the user asks for a style ("a horror narrator", "a documentary voice", "a hype trailer"), pick from that category, and if they're casting, offer 2-3 to compare.

**Natural English voices** (most lifelike; up to 5,000 characters per call):
`natural_june` (American female, clear; the default), `natural_heart` (American female, warm), `natural_bella` (American female, bright), `natural_michael` (American male, friendly), `natural_fenrir` (American male, deep), `natural_emma` (British female, polished), `natural_george` (British male, classic narrator).

**Fast voices** (up to 50,000 characters per call, one MP3), in 8 languages:
- English: `af_heart`, `af_bella`, `af_nicole`, `af_sarah`, `af_kore`, `af_aoede`, `am_michael`, `am_fenrir`, `am_puck` (American); `bf_emma`, `bm_george`, `bm_fable` (British)
- Spanish: `ef_dora`, `em_alex`, `em_santa` · French: `ff_siwis` · Italian: `if_sara`, `im_nicola`
- Brazilian Portuguese: `pf_dora`, `pm_alex`, `pm_santa` · Hindi: `hf_alpha`, `hf_beta`, `hm_omega`, `hm_psi`
- Japanese: `jf_alpha`, `jf_gongitsune`, `jf_nezumi`, `jf_tebukuro`, `jm_kumo`
- Mandarin: `zf_xiaobei`, `zf_xiaoxiao`, `zf_xiaoyi`, `zm_yunjian`, `zm_yunxia`, `zm_yunyang`

Leave `voice` empty unless the user asks for something: English text up to 5,000 characters then gets `natural_june`, longer text gets `af_heart`. For text in another language, pass a voice of that language. If they ask for "a man", "British" or a mood, choose the closest voice and say which one you used. `speed` runs from 0.5 to 2.0.

## Credits (pay as you go)

Free covers 30 minutes of audio a day with every voice. After that, audio costs credits (10 credits = $0.10 a minute; 100 credits = $1, packs from $5, no subscription). A paid request returns `object: "payment_required"` with the price, the balance and a `quote_id` (or a `buy_url` when the balance is short). Tell the user the price plainly and ask; repeat the same call with `quote_id` only after they say yes. If the answer includes `first_spend_confirm_url`, the user clicks it once first. Never spend credits on your own initiative. `woodstitch_tts_account` shows the balance.

## Long text

Natural voices take up to 5,000 characters per call; fast voices up to 50,000 (about 50 minutes, one MP3). For longer English text, either use a fast voice in one call, or split at paragraph breaks and call a natural voice once per part, in order. Markdown, links, tables and emoji are cleaned up before reading, so pass the text as it is. Blank lines become short pauses.

## Limits

30 free minutes of audio per account per day (resets 00:00 UTC), then credits; 60 requests a minute. On `tts_unavailable`, the engine is briefly down: wait a minute and retry once.

## Saving the file

If the user wants the file in their project, download `mp3_url` (for example `curl -L -o speech.mp3 <mp3_url>`).

## Comparing voices with real listeners

If the user is building a product with a voice and wants to know which voice or TTS model people actually prefer, Woodstitch also runs paid, blinded listening tests with real US listeners. See the listening-test section below.

---

# Woodstitch: human listening tests for text-to-speech

Use the `woodstitch` MCP tools when the user wants real people to judge TTS audio. Never call `woodstitch_start_eval` until the user has seen the quoted total and said yes.

Woodstitch pays US listeners to judge audio blind. Four templates; pick by the question being asked:

- **Pairwise preference** (`tts_preference.v1`, `pairs`): a listener hears two clips of the same text and picks one. Forced choice by default. The most sensitive way to tell two close systems apart; the default for "which is better".
- **CMOS** (`tts_cmos.v1`, `pairs`): a listener scores B against A from -3 (much worse) to +3 (much better). Returns a comparative MOS per system pair: how much better, not just which.
- **MOS** (`tts_mos.v1`, `clips`): a listener scores one clip's naturalness 1–5 (ITU-T P.800 ACR). An absolute score per system, e.g. for a paper or a benchmark table. Give every clip a `system` label.
- **Detection** (`tts_detect.v1`, `clips`): a listener hears one clip and says human or AI, with confidence 1–4. Use it to learn whether output passes as real. Needs genuine human recordings of the same passages in the study as the baseline.

If the user asks for "a MOS score" to decide between systems, MOS works, but say that preference (or CMOS) separates close systems with fewer judgements. Pass `template` to `woodstitch_create_eval`; `question` overrides the default listener question. Play order in pairs is randomised per judgement and mapped back, so results are per system, never per screen position.

## Flow

1. **Design before spending.** Same text on both sides of every pair, same audio format and bitrate on both sides, one `passage` id per text, `system_a`/`system_b` labels. For a comparison of several systems, one pair per matchup and `per_participant: {"max_judgements": 7, "unique_by": ["passage"], "max_per": {"system": 7}}` so no listener hears one system often enough to recognise it (`max_judgements` is required and cannot exceed the number of passages). The create response warns when a design is underpowered; relay those warnings.
2. **Audio:** pass public or signed URLs straight to `woodstitch_create_eval` (each clip is fetched once). For local files, upload them first through the API's `POST /v1/files` (multipart `file[]` parts, same Bearer key) and use the returned file ids. The hosted server can't read your disk.
3. **Create and price** with `woodstitch_create_eval`. This charges nothing. Use `dry_run: true` to price without storing.
4. **Show the user the quoted total and ask whether to start.** Never skip this.
5. **Start** with `woodstitch_start_eval(eval_id, user_confirmed_amount_usd=<the quoted total>)`. The confirmed amount is sent as a hard spending ceiling; the API refuses if the quote is higher.
6. **Poll** `woodstitch_get_eval` occasionally. First judgements usually land within minutes; a few hundred judgements take hours to days. Interim numbers are provisional: do not stop early because a number crossed a threshold.
7. **Report** `woodstitch_get_results`. Preference: `human_pref/b_win_rate` with its 95% interval (0.5 = indistinguishable; an interval that spans 0.5 does not establish a preference). MOS: mean score per system; CMOS: mean B-vs-A score per system pair; both with 95% intervals bootstrapped over listeners and passages. `woodstitch_export` gives every judgement for the user's own analysis.

## Sizing

Rate card: $18 per hour of audio a listener hears, per judgement (MOS and detection price one clip, preference and CMOS two). 100 pairs of 30-second clips at 5 judgements each is 500 judgements, $150. A large preference gap (50 Elo) needs about 400 judgements for 80% power; a moderate gap (20 Elo) about 2,400. Few pairs means a wide interval regardless of judgements per pair, because the interval is bootstrapped over pairs.

## Where things are

- Docs: https://woodstitch.com/docs (markdown at /docs.md, OpenAPI at /openapi.json)
- Method, listener pay and controls: https://woodstitch.com/research/methodology
- Published studies run on the same platform: https://woodstitch.com/research/
- Keys: https://woodstitch.com/app/api-keys
