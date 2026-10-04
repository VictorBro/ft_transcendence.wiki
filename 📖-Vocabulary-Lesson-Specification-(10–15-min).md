```markdown
# 📖 Vocabulary Lesson Specification (10–15 min)

> **Milestone 2 · Course Roadmap & Lessons Architecture**  
> *Target Duration: 10–15 minutes | Level: CEFR A1–B1 | Status: Approved Specification*

---

## 1. Overview & Pedagogical Strategy

Vocabulary lessons are designed for **active lexical acquisition and grammatical gender retention**. The sequence guides the learner from receptive listening to recognition, guided typing, and unassisted production with indefinite articles.

### Core Rules
* **Systematic Gender Anchor**: Every noun in the learning language displays its gender indicator `(m)` or `(f)` alongside the article (e.g., `la table (f)`) in **Steps 1 through 5**.
* **Production-First Gap Filling (Step 5)**: 4 word choices are displayed on screen as reference, but the learner **cannot click or tap to select** them—they must physically **type** the word (without the article).
* **Final Exam Gender Assessment (Step 6)**: Gender indicators are removed. The learner must actively produce the word **with its indefinite article** (e.g., `une table`), testing both spelling and gender acquisition.

---

## 2. Lesson Flowchart

```mermaid
flowchart TD
    Start(["Start Vocabulary Lesson<br/>(8–12 Words · 10–15 min)"]) --> S1

    subgraph Phase1["Phase 1: Receptive Acquisition"]
        S1["Step 1: Introduction<br/>• Native audio presentation<br/>• Target word + mother tongue translation<br/>• Gender indicator visible: e.g., 'la table (f)'"]
        S2["Step 2: Flipping Flashcards<br/>• Front: Mother tongue<br/>• Back: Target word + audio + gender '(f)'<br/>• Self-paced audio reinforcement"]
        S1 --> S2
    end

    subgraph Phase2["Phase 2: Recognition & Consolidation"]
        S3["Step 3: Matching Pairs on One Page<br/>• Column A: Mother tongue words<br/>• Column B: Target words + gender '(f)'<br/>• Interactive tap-to-pair"]
        S4["Step 4: Vocabulary Overview<br/>• Full summary table before testing<br/>• Displays all items with articles & gender"]
        S2 --> S3 --> S4
    end

    subgraph Phase3["Phase 3: Active Production & Assessment"]
        S5["Step 5: Fill-in Gap with Active Typing<br/>• Context sentence with blank<br/>• 4 reference choices shown (non-clickable)<br/>• Learner MUST type the root word (no article)<br/>• Gender indicator visible: (f)"]
        S6["Step 6: Final Exam (Gender Mastery)<br/>• Mother tongue prompt only<br/>• Learner types: Indefinite Article + Word<br/>• NO gender indicator shown (tests gender recall)"]
        S4 --> S5 --> S6
    end

    S6 --> Finish(["Lesson Complete<br/>Score & XP Saved"])

    classDef phase1 fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    classDef phase2 fill:#e8f5e9,stroke:#388e3c,stroke-width:2px;
    classDef phase3 fill:#fff3e0,stroke:#f57c00,stroke-width:2px;
    class S1,S2 phase1;
    class S3,S4 phase2;
    class S5,S6 phase3;
```

---

## 3. Step-by-Step UI/UX Breakdown

| Step | Screen Name | Learner Interaction | Gender Flag Visible? | Target Time |
| :---: | :--- | :--- | :---: | :---: |
| **1** | **Introduction** | Audio auto-plays; introduces spelling, picture/gloss, article, and gender tag. | **Yes** `(f)` / `(m)` | 1–2 min |
| **2** | **Flipping Cards** | Tap card to flip (Mother Tongue $\to$ Target Language). Audio triggers on reveal. | **Yes** `(f)` / `(m)` | 2–3 min |
| **3** | **Connect Pairs** | Single-screen matching game. Tap mother tongue item, then tap target equivalent. | **Yes** `(f)` / `(m)` | 2–3 min |
| **4** | **Word Overview** | Consolidated reference list showing all 8–12 items before entering testing phase. | **Yes** `(f)` / `(m)` | 1 min |
| **5** | **Fill-in Gap (Typing)** | Sentence gap context. 4 choices are displayed on screen, but tapping is disabled; learner must **type** the word. | **Yes** `(f)` / `(m)` | 3–4 min |
| **6** | **Final Exam** | Mother-tongue prompt shown. Learner must write **indefinite article + word** (e.g., `une table`). | ❌ **No** *(Tested)* | 2–3 min |

### Detailed Interaction Rules

* **Step 1 (Introduction)**: Individual cards with native audio playback. Format: `la table (f)`.
* **Step 2 (Flipping Flashcards)**: Front shows mother tongue. Flip reveals target word, audio, and gender indicator.
* **Step 3 (Connect Pairs)**: Both columns shown simultaneously on one page. Matching turns green; errors turn red and reset.
* **Step 4 (Overview)**: Summary table of all 8–12 items to allow mental consolidation before active typing.
* **Step 5 (Fill-in-the-Blank Typing)**:
  * Sentence prompt with gap: e.g., *"Le livre est sur la ______."*
  * Below the input, 4 reference choices are displayed (1 target + 3 distractors).
  * **Non-clickable restriction**: Tapping the choices does nothing. The user must type into the input field.
  * The article is already present in the sentence; the user only types the noun.
  * Gender hint `(f)` is displayed next to the field.
* **Step 6 (Final Exam)**:
  * Displays only the mother tongue term (e.g., *a table* / *ein Tisch*).
  * Learner must type the **indefinite article + noun** (e.g., `une table`).
  * Gender flag is hidden. Both spelling and gender are evaluated.

---

## 4. Technical Data Schema

### 4.1 Brief Schema (`LessonBrief` for Vocabulary)

```typescript
import { z } from 'zod';

const TrimmedString = (max: number) =>
  z.string()
    .min(1)
    .max(max)
    .refine((s) => s.trim() === s, { message: 'Must be trimmed without leading/trailing whitespace' });

export const VocabularyItemSchema = z.object({
  term: TrimmedString(60),                    // Root word, e.g., "table"
  definiteArticle: TrimmedString(10).nullable(),     // e.g., "la" or "l'"
  indefiniteArticle: TrimmedString(10).nullable(),   // e.g., "une"
  gender: z.enum(['m', 'f', 'n']).nullable(),        // 'm' | 'f' | 'n' | null (verbs/adjectives)
  translation: TrimmedString(120),            // Mother tongue gloss
  exampleSentence: TrimmedString(300),        // Sentence used in Step 5
});

export const VocabularyLessonBriefSchema = z.object({
  kind: z.literal('vocabulary'),
  objective: TrimmedString(300),
  theme: TrimmedString(60),
  items: z.array(VocabularyItemSchema).min(6).max(15), // 6 to 15 vocabulary entries
  pitfalls: z.array(TrimmedString(300)).min(1).max(4),
});

export type VocabularyLessonBrief = z.infer<typeof VocabularyLessonBriefSchema>;
```

### 4.2 Example JSON Payload

```json
{
  "kind": "vocabulary",
  "objective": "Nommer les objets de la classe avec leur article défini et indéfini.",
  "theme": "education",
  "items": [
    {
      "term": "table",
      "definiteArticle": "la",
      "indefiniteArticle": "une",
      "gender": "f",
      "translation": "table",
      "exampleSentence": "Le livre est posé sur la table."
    },
    {
      "term": "livre",
      "definiteArticle": "le",
      "indefiniteArticle": "un",
      "gender": "m",
      "translation": "book",
      "exampleSentence": "J'ouvre mon livre à la page dix."
    },
    {
      "term": "stylo",
      "definiteArticle": "le",
      "indefiniteArticle": "un",
      "gender": "m",
      "translation": "pen",
      "exampleSentence": "J'écris avec un stylo bleu."
    },
    {
      "term": "chaise",
      "definiteArticle": "la",
      "indefiniteArticle": "une",
      "gender": "f",
      "translation": "chair",
      "exampleSentence": "Il s'assoit sur une chaise."
    },
    {
      "term": "cahier",
      "definiteArticle": "le",
      "indefiniteArticle": "un",
      "gender": "m",
      "translation": "notebook",
      "exampleSentence": "J'écris dans mon cahier d'exercices."
    },
    {
      "term": "tableau",
      "definiteArticle": "le",
      "indefiniteArticle": "un",
      "gender": "m",
      "translation": "board",
      "exampleSentence": "Le professeur écrit sur le tableau."
    }
  ],
  "pitfalls": [
    "Ne pas confondre 'un cahier' (masculin) et 'une feuille' (féminin).",
    "Attention à l'élision avec 'l'' devant les voyelles : 'l'ardoise'."
  ]
}
```

---

## 5. UI/UX Rules & Edge Cases

* **Mobile Input Behavior**: Input fields in Step 5 and Step 6 set `autocorrect="off"`, `autocapitalize="none"`, and `spellcheck="false"`.
* **Accent Helper Bar**: A horizontal strip containing accented characters (`é`, `è`, `ê`, `à`, `ç`, `ù`, `œ`) is rendered directly above the keyboard.
* **Typing Evaluation**:
  * Letter casing and leading/trailing whitespace are ignored.
  * In Step 6, both the correct indefinite article and the noun are required (e.g., `une table` is correct, `table` alone is marked incomplete).
* **Gender Badges**:
  * `(m)`: Blue badge (`var(--color-gender-masculine)`)
  * `(f)`: Coral/Pink badge (`var(--color-gender-feminine)`)
  * `(n)`: Amber badge (`var(--color-gender-neuter)`)
```