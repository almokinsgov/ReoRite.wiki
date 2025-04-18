# 🔍 What is the Segmentation Framework?

**Reo Rite’s Segmentation Framework** helps people and machines pronounce *Te Reo Māori* accurately and respectfully. It works by breaking words into smaller parts that reflect natural Māori pronunciation — based on syllables, digraphs, and diphthongs.

Think of it as a pronunciation map for both humans and neural voices.

---

## 🧠 Why Are Māori Words Broken Into Parts?

Te Reo Māori follows consistent sound patterns:

- **Consonant + Vowel** (e.g. *ma*, *ti*)
- **Digraphs** like `wh`, `ng`
- **Diphthongs** like `ai`, `au`, `ou`

By breaking up words along these natural boundaries, we preserve their rhythm and flow. For example:

mangataiore → ma | nga | tai + o + re


Each part matches how the word would naturally be spoken.

---

## 🎯 What’s the Purpose?

### 1. For Machines (TTS & AI)

Most text-to-speech systems mispronounce Māori words. Our framework helps:

- Segment words into phonetic units
- Feed correct syllables to neural voices
- Add **IPA** (International Phonetic Alphabet) guidance
- Preserve Māori digraphs and long vowels

This improves pronunciation in:
- Digital assistants
- Council alerts
- Learning apps
- Audio-based public services

### 2. For People (Learning & Speaking)

Even confident English speakers may mispronounce Māori. Our system helps learners:

- See where to pause or stress
- Understand syllable groupings
- Build fluency and confidence

We also include:
- IPA pronunciation
- English sound approximations
- Audio playback (coming soon)

---

## 🧬 How It Works

The segmentation has **three parts**:

1. **Prefix**
   - Extracts the first unit
   - Handles digraphs (`wh`, `ng`) carefully

2. **Middle**
   - Breaks into CV units, diphthongs, or long vowels
   - Preserves natural rhythm

3. **Suffix**
   - Ends the word smoothly
   - Avoids splitting digraphs or vowel clusters

Each step uses **phonotactic rules** — the rules that define legal sound patterns in Māori.

---

## ✅ Why This Matters

- ✅ Enables respectful Māori pronunciation in AI
- ✅ Supports Te Reo revitalisation
- ✅ Avoids awkward or offensive mispronunciations
- ✅ Makes language learning easier

---

## 💬 Example Comparison

| Word             | Without Segmentation       | With Segmentation        |
|------------------|----------------------------|---------------------------|
| whanaungatanga   | wha-nau-nga-tanga (wrong) | **wha | nau | nga + ta + nga** |
| rangatira        | ra-na-gi-ta-ra (wrong)     | **ra | nga + ti + ra**         |

---

## 🌱 Part of a Bigger Vision

This framework is part of **Reo Rite** — a kaupapa Māori project to embed pronunciation integrity into digital tools and AI. It’s grounded in **whakapapa**, guided by **iwi**, and designed to uphold the **mana** of *Te Reo Māori* in modern technology.

---
