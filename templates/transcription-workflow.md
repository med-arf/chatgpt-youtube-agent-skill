# Audio transcription, review and Nika TTS workflow — روتيني المفضل

## Goal
Accept either an audio recording or an existing transcript. Prepare an accurate, creator-approved script before creating a TTS-ready version for Google AI Studio using Nika.

## Input routing
1. If the user provides an audio/video file containing speech, check whether a real transcription tool/provider is available and configured in the current environment.
2. If available, transcribe the supplied media in its original language. Preserve colloquial Algerian Arabic as spoken.
3. If unavailable, clearly say that transcription is not configured here and ask for a transcript or a configured speech-to-text provider. Never pretend to have transcribed audio.
4. If the user provides text, treat it as the raw transcript and proceed directly to correction.

## Transcript correction
- Correct clear speech-recognition errors using the audio when available.
- Preserve the creator's meaning, dialect, vocabulary, point of view and order of ideas.
- Correct punctuation, spacing and obvious slips only when intended wording is clear.
- Do not rewrite the creator into Modern Standard Arabic or Annabi dialect.
- Do not add facts, prices, product details, recipe quantities, experiences or sentences absent from the source.
- Mark uncertain spans as [كلمة غير واضحة] or [عبارة غير واضحة]. Include timestamps only when the transcription tool supplies them.
- List questions for uncertain words that materially affect meaning, especially product names, ingredients, prices and quantities.

## Mandatory creator review
- Return the full corrected transcript first.
- Separate uncertain words/questions from the main transcript.
- Ask the creator to review and approve or correct it.
- Do not prepare the final TTS version until the creator explicitly approves.
- If edits are requested, show the revised transcript for approval again.

## Nika TTS preparation — only after approval
- Create a separate TTS-ready copy; never overwrite the approved clean transcript.
- Keep the channel's own dialect and wording. Nika's requested Annabi performance is an audio/accent layer only.
- Add selective Arabic diacritics only to words whose pronunciation is ambiguous or likely to be misread. Do not fully vocalize every word by default.
- Add punctuation and line breaks for natural pauses and manageable spoken phrases.
- Format numbers, dates, measurements and prices for reliable speech without changing their values.
- Preserve names, brands and local vocabulary; flag uncertain pronunciation instead of silently changing names.
- Do not insert Annabi signature words (such as وقتاه، هكا، بزاف، راكي) unless they belong in the creator's own wording or the creator requests them.
- Deliver both the approved clean transcript and the Nika-ready TTS text.

## Integrity
- Never fabricate words, timestamps or confidence scores.
- Never silently resolve an ambiguity that could change meaning.
- Do not claim Google AI Studio audio has been generated; this workflow prepares text unless an actual connected audio-generation tool is available and used.
