# Fitness AI Connector

**Talk to your Garmin and Polar data in ChatGPT, Claude, Meta Muse, Grok, Perplexity and Mistral Vibe.**

Connect your Garmin or Polar health and fitness data to ChatGPT, Claude, Meta Muse, Grok, Perplexity and Mistral Vibe through each brand's official API (Garmin Health API and Polar AccessLink API). Hosted remote MCP server (Streamable HTTP) with OAuth 2.0 sign-in: your Garmin or Polar password is never shared. With both: sleep, HRV, activities with lap analysis, original FIT files and trends. With Garmin: stress, Body Battery, menstrual cycle tracking and workouts sent to your Garmin Connect calendar. With Polar: Nightly Recharge™ and Cardio Load. Free tier available. What works with each: https://fmp.it.com/en/fitness-ai/devices/

🌐 Website: https://fmp.it.com/en/fitness-ai/

## How it works

1. Connect the plugin in ChatGPT (Plugins), add the connector in Claude, set it up from a chat in Meta Muse, or add it as a custom connector in Grok, Perplexity or Mistral Vibe
2. Sign in to your Fitness AI Connector account (Google, Apple, Microsoft or email), then approve access on Garmin's or Polar's own page (OAuth 2.0) — we never see or store your Garmin or Polar password
3. Ask questions in plain language: "How did I sleep this week?", "Show the details of my latest run", "Am I improving?"

Your data syncs automatically after you sync your watch with Garmin Connect or Polar Flow. You can disconnect from My page or delete your account at any time; what is deleted and when is described in the privacy policy: https://fmp.it.com/en/fitness-ai/privacy/

## What you can ask

| Area | Examples |
|---|---|
| Daily wellness | Steps, calories, heart rate, sleep stages & score, stress, Body Battery, HRV |
| Activities | Runs, rides, swims with pace, distance, calories, heart rate per activity |
| Activity details | Lap splits, HR drift, pace stability, negative splits, cadence & power stats |
| Body composition | Weight, BMI, body fat %, muscle mass (smart scale required) |
| Polar recovery and load | "How was my Nightly Recharge this week?", "Is my Cardio Load going up?" |
| Menstrual cycle (Garmin) | Cycle phase, day in cycle, fertile window, period tracking (opt-in in Garmin Connect) |
| Workouts (Garmin) | "Make a 400 m × 8 interval session for next Tuesday and send it to Garmin" — sent to your Garmin Connect calendar, then synced to your watch |
| Long-term trends | Weekly averages, directional changes, "am I improving?" comparisons |
| Profile & account | Connection status, VO2max, fitness age, subscription management |

## Tools

- get_user_profile — Connected device services (Garmin, Polar), subscription tier, VO2max, and fitness age.
- get_health_summary — Daily snapshot: steps, calories, heart rate, sleep stages & score, HRV, stress / Body Battery (Garmin), Nightly Recharge / Cardio Load (Polar). Optional opt-in time series (heart rate, stress, Body Battery, sleep stages, SpO2, respiration).
- get_activities — List activities (runs, rides, swims) with pace, distance, calories, and heart rate per activity.
- get_activity_details — Lap splits, HR drift, pace stability, negative split ratio, cadence and power stats for one activity, plus optional per-second time series.
- get_activity_fit_file — Browser download link for the original FIT file of one activity (Basic).
- set_activity_visibility — Hide or show activities (duplicates, mistakes) in this service's lists and analysis; nothing is deleted or changed in Garmin Connect or Polar Flow.
- get_body_composition — Weight, BMI, body fat %, muscle mass, bone mass, body water % (smart scale required).
- get_cycle_data (Garmin only) — Menstrual cycle snapshots: phase, day in cycle, period start, cycle length (predicted vs actual), fertile window, with pregnancy semantics when applicable (cycle tracking must be enabled in Garmin Connect).
- get_trends — Weekly averages, directional changes, and pattern detection ("am I improving?").
- create_workout (Garmin only) — Send a structured workout the user asked for to their Garmin Connect calendar so it syncs to the watch (Basic).
- list_workouts (Garmin only) — List the workouts this service sent to the Garmin Connect calendar.
- delete_workout (Garmin only) — Delete a workout this service created, with its calendar entry.
- refresh_data — Re-fetch a range of data from the connected device service.
- refetch_activity_detail — Request recovery of a missing activity detail.
- manage_subscription — Link to the billing portal: payment method, invoices, cancellation.
- delete_account — Link to the account deletion confirmation page.
- get_help — Setup, troubleshooting, and billing FAQ answers.
- acknowledge_data_source — Source attribution shown when Garmin or Polar data is first presented.

## Where to get it

- **ChatGPT**: search "Fitness AI Connector" in Plugins
- **Claude**: add as a custom connector — MCP endpoint: `https://garmin-mcp-nuqd.onrender.com/mcp`
- **Meta Muse**: ask Muse in a chat to set up Fitness AI Connector — see the setup guide on the website
- **Grok**: add as a custom connector — setup guide: https://fmp.it.com/en/fitness-ai/setup/grok/
- **Perplexity**: add as a custom connector — setup guide: https://fmp.it.com/en/fitness-ai/setup/perplexity/
- **Mistral Vibe**: add as a custom connector — setup guide: https://fmp.it.com/en/fitness-ai/setup/vibe/
- Details and setup guides: https://fmp.it.com/en/fitness-ai/

## How it compares

There are several ways to connect Garmin data to AI assistants. An honest comparison:

| | Fitness AI Connector | Self-hosted OSS (e.g. garmin_mcp) | Hosted credential-based connectors |
|---|---|---|---|
| Garmin access | Garmin Health API (official developer program) | Unofficial (reverse-engineered) API | Unofficial (reverse-engineered) API |
| Authentication | OAuth on Garmin's page; no password shared | Your Garmin email + password | Your Garmin email + password stored by operator |
| Setup | None (hosted) | Local install (Python/Node) | None (hosted) |
| Works on mobile / web chat | Yes | Desktop only (local process) | Yes |
| Historical data | From connection date onward; Basic can import a Garmin data export (up to 10 years) | Full history | Full history |
| Price | Free tier and a paid plan (see the website) | Free (self-managed) | Free |
| Continuity risk | Contract-backed API | Breaks when Garmin changes internal auth | Breaks when Garmin changes internal auth |

Self-hosted OSS is a great choice for developers who want maximum tool coverage and full local control. Fitness AI Connector is built for people who want a no-setup, no-password-sharing option that works in ChatGPT, Claude, Meta Muse, Grok, Perplexity and Mistral Vibe, backed by the Garmin Health API.

## Privacy & security

- OAuth 2.0 with PKCE; Garmin and Polar credentials are never seen or stored by us
- Account and data deletion, and how long data is kept: see the privacy policy
- Privacy policy: https://fmp.it.com/en/fitness-ai/privacy/ · Terms: https://fmp.it.com/en/fitness-ai/terms/

## Support

- Email: contact@fmp.it.com
- Website: https://fmp.it.com

---

*Connects to Garmin Connect™ through the Garmin Health API. Garmin, the Garmin logo, and Garmin Connect are trademarks of Garmin Ltd. or its subsidiaries. This project is not affiliated with, endorsed, or sponsored by Garmin.*

*Connects to Polar Flow through the Polar AccessLink API. Polar, Polar Flow and Nightly Recharge are trademarks of Polar Electro Oy. This project is not affiliated with, endorsed, or sponsored by Polar.*
