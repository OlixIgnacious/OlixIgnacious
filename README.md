<h1 align="center">Ashwini Sharma</h1>

<p align="center">
  Independent researcher &nbsp;·&nbsp; <b>quant finance × AI systems</b>
</p>

<p align="center">
  <sub>I build econometric models, multi-agent pipelines, and regulatory platforms.<br>Usually from scratch, usually on GCP.</sub>
</p>

<p align="center">
  <a href="https://ssrn.com/abstract=7089359"><img src="https://img.shields.io/badge/SSRN-Working_Paper-B31B1B?style=for-the-badge&labelColor=1f1f1f" alt="SSRN working paper"></a>
  <a href="https://apps.apple.com/app/id6789253781"><img src="https://img.shields.io/badge/Keyholdr-Mac_App_Store-0D96F6?style=for-the-badge&logo=apple&logoColor=white&labelColor=1f1f1f" alt="Keyholdr on the Mac App Store"></a>
  <a href="https://sectr.one"><img src="https://img.shields.io/badge/Sectr-sectr.one-4A5568?style=for-the-badge&logo=apple&logoColor=white&labelColor=1f1f1f" alt="Sectr disk analyzer for Mac"></a>
  <img src="https://img.shields.io/badge/Bengaluru-India-2E7D32?style=for-the-badge&labelColor=1f1f1f" alt="Based in Bengaluru, India">
</p>

<br>

## Research & builds

<table>
<tr>
<td width="34%" valign="top">

**Import duty pass-through in India's gold market**

`econometrics` `policy`

[Paper&nbsp;→](https://ssrn.com/abstract=7089359) &nbsp;·&nbsp; [Code&nbsp;→](https://github.com/OlixIgnacious/gold-policy-project)

</td>
<td valign="top">

How much of the May 2026 duty hike — 6% to 15% — actually reached domestic prices. Interrupted time series on a sharp, unanticipated policy change. Revised after referee review.

</td>
</tr>

<tr>
<td width="34%" valign="top">

**data.gov.in catalog**

`sqlite` `fts5` `civic`

[Code&nbsp;→](https://github.com/OlixIgnacious/data-gov-catalog)

</td>
<td valign="top">

A searchable index of **269,621 Indian government data files** — the official portal paginates through thousands of pages with no useful filtering and no way to search inside a dataset. Harvested into SQLite with **FTS5 + BM25** ranking over titles, descriptions and column names, which makes *which datasets have a district column?* answerable. The portal's two APIs disagree about what exists: only **2,147** of 12,519 catalogues appear in both.

</td>
</tr>

<tr>
<td width="34%" valign="top">

**Keyholdr**

`swift` `macos` `security`

[Mac App Store&nbsp;→](https://apps.apple.com/app/id6789253781)

</td>
<td valign="top">

Native macOS API key vault with a CLI companion. Touch ID, Keychain-backed, zero network access. Reached **top 100 in Developer Tools**.

</td>
</tr>

<tr>
<td width="34%" valign="top">

**Sectr**

`swift` `macos` `apfs`

[Website&nbsp;→](https://sectr.one) &nbsp;·&nbsp; [Code&nbsp;→](https://github.com/OlixIgnacious/sectr)

</td>
<td valign="top">

See what's filling up your Mac, and safely clear it out. A native disk analyzer for Apple Silicon that scans **3.2 million files in about 34 seconds**, draws the disk as a sunburst you can click into, tracks what grew week to week, and finds developer and AI leftovers that are safe to remove. Files that share space are counted once, so sizes match Finder. **Nothing leaves the Mac.**

</td>
</tr>

<tr>
<td width="34%" valign="top">

**F1 AI Orchestrator**

`multi-agent` `rag` `gcp`

[Code&nbsp;→](https://github.com/OlixIgnacious/f1-ai-orchestrator)

</td>
<td valign="top">

A two-tier, six-agent system for Formula 1 analysis — telemetry, pit strategy, FIA regulation lookup, steward precedent. Google ADK for routing, AlloyDB **pgvector** for retrieval, FastF1 for race data, on Cloud Run and Vertex AI.

</td>
</tr>

<tr>
<td width="34%" valign="top">

**Boxi**

`on-device` `android` `llm`

[Code&nbsp;→](https://github.com/OlixIgnacious/boxi-ai) &nbsp;·&nbsp; [APK&nbsp;→](https://github.com/OlixIgnacious/boxi-ai/releases/latest)

</td>
<td valign="top">

A fully offline AI assistant for Android. Gemma&nbsp;4 through LiteRT, on-device speech and Kokoro TTS, vision and document Q&amp;A. Conversations live in local SQLite — **nothing leaves the phone**.

</td>
</tr>

<tr>
<td width="34%" valign="top">

**Cubie-X**

`react` `firebase` `game`

[Play&nbsp;→](https://cubiex.web.app) &nbsp;·&nbsp; [Code&nbsp;→](https://github.com/OlixIgnacious/cubie-x)

</td>
<td valign="top">

A physics-based minimalist vector runner on the web. Frame-rate-independent deterministic physics so competition stays fair across devices, real-time Firestore leaderboards with rate limiting enforced in `firestore.rules`, and procedurally synthesised audio through the Web Audio API.

</td>
</tr>

<tr>
<td width="34%" valign="top">

**scribe**

`whisper` `cli` `fastapi`

[Code&nbsp;→](https://github.com/OlixIgnacious/scribe)

</td>
<td valign="top">

Local audio and video transcription — anything ffmpeg can open, out as text, SRT, WebVTT, JSON, or Markdown. Pluggable Whisper backends (portable CPU, or the Apple Silicon GPU), a CLI and an HTTP API. **No API keys, nothing uploaded.**

</td>
</tr>
</table>

<br>

## Currently

> Polymarket microstructure &nbsp;·&nbsp; a multi-agent content-critique swarm &nbsp;·&nbsp; Google Trends as a signal for Indian retail flows<br>
> GDP nowcasting from GST filings (MIDAS, bridge equations) &nbsp;·&nbsp; LLM annotation quality on financial sentiment

## Previously

Seven years in software engineering — regulatory reporting platforms, cloud migration, Java.

<br>

## Toolkit

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL">
  <img src="https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Google Cloud">
  <img src="https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white" alt="Snowflake">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
</p>

---

<p align="center">
  <sub>
    <a href="https://apps.apple.com/app/id6789253781">Keyholdr</a> &nbsp;·&nbsp;
    <a href="https://sectr.one">Sectr</a> &nbsp;·&nbsp;
    <a href="https://ssrn.com/abstract=7089359">SSRN</a> &nbsp;·&nbsp;
    <a href="https://github.com/OlixIgnacious?tab=repositories">Repositories</a>
  </sub>
</p>
