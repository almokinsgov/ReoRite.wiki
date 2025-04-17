Welcome to the ReoRite wiki!

# Website address

Reo Rite website [Reo Rite](https://reorite.nz)

# 📖 Reo Rite – Frequently asked questions

---

## 🧠 General questions (For non-technical users)

### ❓ What is Reo Rite?
**Reo Rite** is a pronunciation and segmentation framework that helps computers pronounce Te Reo Māori more accurately. It’s designed to support respectful, natural-sounding speech in automated systems like text-to-speech engines, maps, and chatbots.

---

### ❓ Why is pronunciation important for Te Reo Māori?
Because every sound matters. Mispronunciation (like splitting up "ngā" or shortening long vowels like "ā") can change the meaning of a word—or lose its mana. Reo Rite protects these important features.

---

### ❓ Can I use Reo Rite to learn how to pronounce Māori words?
Yes! Reo Rite’s upcoming features include:
- **Phonetic breakdowns**
- **IPA (International Phonetic Alphabet)**
- **English sound comparisons**  
These will help you say Māori words more confidently and respectfully.

---

### ❓ Is this free to use?
Yes—for individuals, learners, and community projects, the core features are open and free.  
Future versions may include premium features or licensing for commercial use (e.g., for voice assistants or organisations).

---

### ❓ Is this an official government or university project?
No. It was created independently by **Amorangi Mathews**, a developer from Ahipara affiliated with **Te Rarawa iwi**. The kaupapa is grounded in Māori values, community insight, and academic research.

---

### ❓ Can schools or kura kaupapa use this?
Absolutely. The system is being developed with **revitalisation and education** in mind. A toolkit for educators is in the works.

---

---

## 👩‍💻 Technical Questions (For Developers, Linguists, and Partners)

### ❓ What exactly does Reo Rite do under the hood?
Reo Rite uses a **phonotactic segmentation algorithm** to break Māori words into syllable-like chunks. These are mapped to **IPA phonemes**, and optionally transformed into **SSML `<phoneme>` tags** for voice engines like Azure and AWS Polly.

---

### ❓ Does it rely on a dictionary or machine learning?
No—it is a **fully rule-based system**. The framework uses linguistic rules grounded in Māori phonology and doesn't depend on prebuilt lexicons or machine-learned models.

---

### ❓ What APIs will be available?
The public API (currently under development) will include:
- `POST /word-to-segments`
- `POST /word-to-ipa`
- `POST /word-to-phonetics`
- `POST /detect-maori-word`
- `POST /detect-maori-phrase`
- `POST /visual-assist`

Responses are returned in structured JSON. Future versions will support dialect selection and batch processing.

---

### ❓ Is Reo Rite open source?
Yes, under a **custom license** that:
- Allows non-commercial use
- Encourages Māori-led development
- Protects cultural integrity

For commercial applications, a **separate partnership agreement** is required.  
➡️ [View the license](../LICENSE)

---

### ❓ How do I contribute or raise an issue?
- 💬 Feedback is welcomed from developers, linguists, and whānau
- 🛠️ You can contribute via [GitHub Issues](../../issues) or submit a pull request
- 📧 For deeper collaboration, contact: [amorangim@hotmail.com]

---

### ❓ How is cultural safety maintained?
Reo Rite is guided by:
- **Kaitiakitanga** (guardianship)
- **Mana motuhake** (self-determination)
- **Mātauranga Māori** principles  
It is not a system to be exploited—but a taonga to be nurtured. Commercial or automated uses must be respectful and approved.

---

🧵 Want to learn more?  
Read the full paper → [Reo Rite – A Modular Phonotactic Segmentation Framework for Te Reo Māori](https://drive.google.com/drive/folders/1eWqhweSHGdlaSAIIxqr0xQ9kK-32VJzN)

