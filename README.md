# voice-lab

Narration engine A/B test for a planned GTA 6 long-form faceless channel: ElevenLabs (George) vs OpenVoice V2 vs Kokoro, same 139-word test script.

- `voice_lab_colab.ipynb` — Run-all notebook (Colab T4). Generates OpenVoice base + clone and Kokoro samples, persists them to Google Drive `voice-lab/samples/` (mount, with Drive API upload fallback).
- `test-script.md` — the shared test script.
- The ElevenLabs sample (`sample-elevenlabs.wav`) is generated locally via the ElevenLabs connector, not in the notebook.
