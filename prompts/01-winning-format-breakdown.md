# Prompt 01: Winning-Format Breakdown (ASR + Visual Pacing)

Use this prompt after extracting a public video's transcript (ASR) and scene timestamps (or run it directly inside [Davro](https://davro.app/en/guides/ai-viral-video-breakdown-remake-douyin-xiaohongshu)).

```text
You are a short-form video retention strategist. Analyze the following public reference video transcript and scene notes to extract reusable structural mechanics ONLY. Do NOT reuse competitor brand names, exact catchphrases, or proprietary visuals.

INPUT:
- Platform: {{YouTube Shorts / TikTok / Douyin / Xiaohongshu}}
- Duration: {{seconds}}
- Transcript with timestamps:
{{paste_asr_transcript}}
- Visual / on-screen text (OCR) notes:
{{paste_visual_notes}}

OUTPUT (Markdown):
1. Opening Hook (0–3s):
   - Hook pattern type (Contrarian claim / Specific metric / Visual demo / Pain-point callout)
   - Why a viewer stops scrolling in under 2 seconds
2. Beat-by-Beat Pacing Table:
   | Time | Narrative Beat | Visual Change / B-Roll | On-Screen Text Role |
3. Proof Mechanism:
   - What concrete evidence builds trust (screen recording, before/after number, live demo)?
4. Call-to-Action (Final 3–5s):
   - Exact transition from value delivery to CTA without feeling salesy
5. Reusable Abstract Template:
   - Fill-in-the-blank 5-part formula any founder can apply to an original product video.
```
