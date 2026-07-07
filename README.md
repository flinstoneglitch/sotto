# SOTTO 👄→💬

**Silent speech input. Say it without saying it.**

SOTTO reads your lip movements through your camera and turns trained phrases
into text — no voice needed, no app install, no cloud. It runs entirely in
your browser: your face never leaves your device.

**Live demo:** [ADD YOUR NETLIFY LINK HERE]

*(from* sotto voce *— "under the voice")*

---

## Who this is for

People with ALS, laryngectomies, vocal cord paralysis, tracheostomies —
anyone with mouth movement but no voice. Also anyone who needs to communicate
silently: loud rooms, quiet rooms, hospital beds at 3am.

Built in the open because accessibility tools shouldn't depend on a
company's business model.

## How it works

1. **TRAIN** — Pick a phrase, mouth it silently at the camera 10–15 times.
   SOTTO tracks 468 facial landmarks (Google MediaPipe) and saves the
   movement pattern of *your* mouth.
2. **Train the model** — One tap builds a small neural network on-device
   (TensorFlow.js) from your samples.
3. **SPEAK** — Mouth a trained phrase. Two recognition engines (neural net +
   dynamic time warping template matching) vote; when they agree, the phrase
   is typed. Copy the text anywhere.

Everything is stored in your browser. The **Export** button downloads your
training data as JSON — yours to keep, share, or contribute.

## Honest limitations (please read)

- This is a **personal phrase recognizer**, not a lip-reading transcriber.
  Reliable vocabulary today: **~10–20 visually distinct phrases** trained by
  the person using it.
- Many sounds are identical on the lips ("pat/bat/mat" — the *viseme*
  problem). No camera-only system escapes this; context and better models
  narrow it, physics caps it.
- Works best with decent lighting, a steady face, and consistent mouthing.
- Trained on *your* mouth means it won't recognize anyone else's — that's a
  feature (privacy, accuracy) and a limitation (no shared models yet).

## Roadmap / where you can help

- [ ] **Better recognition** — smarter features, better small-data models
- [ ] **GRID corpus pretraining** — pipeline to convert the open GRID
      audiovisual dataset into SOTTO features for a shared base model
- [ ] **Community dataset** — opt-in pooling of exported JSON to grow
      vocabulary and cross-user robustness
- [ ] **Sentence context** — predict likely next words to fight viseme
      ambiguity (autocorrect for lips)
- [ ] **Text-to-speech output** — mouth a phrase, device speaks it aloud
- [ ] **Native apps** — Android (Flutter + ML Kit) and iOS (ARKit)
- [ ] **Languages beyond English**
- [ ] **Feedback from AAC users** — the most valuable contribution of all;
      if you use AAC tools, your experience shapes this project

## Running locally

No build step. Clone, then serve the folder over HTTP (camera access
requires it):

```bash
python3 -m http.server 8765
# open http://localhost:8765
```

Or just deploy `index.html` anywhere static (Netlify, GitHub Pages,
Cloudflare Pages).

## Contributing

Issues and pull requests welcome — including "this doesn't work for me
because…" issues, which are as valuable as code. If you're from the
disability/AAC community: nothing about you without you. Tell us what to
build.

## Privacy commitment

No video or biometric data ever leaves the device. No accounts, no
analytics, no cloud inference. Any future shared-dataset features will be
strictly opt-in with explicit consent. This is non-negotiable and any fork
claiming the SOTTO name should honor it.

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, build on it.

---

*A Colin O'Reilly Studios / ARTPHORM project, built in the garage, in the
open.*
