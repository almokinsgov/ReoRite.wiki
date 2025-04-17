# 🗣️ What is SSML?

**SSML** stands for **Speech Synthesis Markup Language** — a special markup language that helps text-to-speech (TTS) systems pronounce words more accurately and naturally.

Just like HTML helps websites display text and images, **SSML tells a digital voice how to say something** — including pronunciation, pauses, emphasis, pitch, and more.

---

## 🧪 Why does Reo Rite use SSML?

Te Reo Māori has a unique and precise sound system. Without guidance, TTS engines can:
- Mispronounce vowel clusters
- Drop glottal stops or lengthen short vowels
- Use incorrect phonemes
- Stress syllables the wrong way

**Reo Rite outputs SSML to help TTS engines pronounce Māori words respectfully and correctly.**

---

## 🧾 Example SSML Output

```xml
<speak>
  <phoneme alphabet="ipa" ph="to.ke.rau">Tokerau</phoneme>
</speak>
