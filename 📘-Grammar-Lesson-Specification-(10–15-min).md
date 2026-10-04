# 📘 Grammar Lesson Specification (10–15 min)

> **Milestone 2 · Course Roadmap & Lessons Architecture**  
> *Target Duration: 10–15 minutes | Level: CEFR A1–B1 | Status: Approved Specification*

---

## 1. Overview & Pedagogical Strategy

Grammar lessons follow an **inductive, bite-sized cycle of explanation and immediate application**, avoiding cognitive overload. Instead of delivering a long lecture upfront, rules are broken into **2 to 4 micro-blocks**, followed by dynamic personalized feedback and a final written exam.

### Core Architecture
1. **2 to 4 Modular Teaching Blocks**:
   * **Part A (Explanation)**: A concise micro-rule (1–2 sentences) with 2–4 targeted example sentences. Complex topics are split across blocks (e.g., singular pronouns first, plural pronouns next). One block can be dedicated to **pitfalls, common errors, or irregular forms**.
   * **Part B (Targeted Exercise)**: Immediate practice reinforcing the exact micro-rule just taught, drawn from a versatile grammar exercise bank.
2. **Personalized Weakness Feedback**:
   * Evaluates learner errors made during the 2–4 teaching blocks.
   * Generates a tailored diagnostic explanation highlighting the specific rule, ending, or pronoun where the learner struggled.
3. **Final Exam**:
   * Comprehensive assessment covering all blocks.
   * Prioritizes **active written production** (typing verb forms or completing sentences in context).

---

## 2. Lesson Flowchart

```mermaid
flowchart TD
    Start(["Start Grammar Lesson<br/>(10–15 min)"]) --> LoopStart{"Teaching Block Cycle<br/>(Repeated 2 to 4 times)"}

    subgraph Block["Modular Concept Block (Iterated 2–4x)"]
        Expl["Part A: Micro-Explanation<br/>• 1 bite-sized grammar rule / conjugation table<br/>• Split across blocks or dedicated to pitfalls/irregularities<br/>• 2–4 highlighted example sentences"]
        Practice["Part B: Targeted Exercise<br/>• Selected from Grammar Exercise Bank<br/>• Immediate validation & corrective feedback"]
        Expl --> Practice
    end

    LoopStart --> Block
    Block --> CheckLoop{"More blocks needed?<br/>(Max 4 blocks total)"}
    CheckLoop -- "Yes" --> LoopStart
    CheckLoop -- "No" --> Feedback["Step C: Personalized Weakness Feedback<br/>• Analyzes incorrect attempts from Blocks 1–4<br/>• Custom diagnostic tip targeted to user mistakes"]
    
    Feedback --> Exam["Step D: Final Exam<br/>• Highest-stakes production step<br/>• Active typing in context (e.g., sentence gap fill or full paradigm)"]
    Exam --> Finish(["Lesson Complete<br/>Score & XP Saved"])

    classDef blockStyle fill:#ede7f6,stroke:#512da8,stroke-width:2px;
    classDef feedbackStyle fill:#e0f7fa,stroke:#00838f,stroke-width:2px;
    classDef examStyle fill:#fbe9e7,stroke:#d84315,stroke-width:2px;
    class Expl,Practice blockStyle;
    class Feedback feedbackStyle;
    class Exam examStyle;
```

---

## 3. Step-by-Step Breakdown & Exercise Bank

### 3.1 Lesson Progression

| Phase | Screen | Activity / Interaction | Target Time |
| :---: | :--- | :--- | :---: |
| **Block 1** | Explanation 1 + Exercise 1 | Core concept introduction (e.g., singular forms: *je, tu, il/elle*). | 2–3 min |
| **Block 2** | Explanation 2 + Exercise 2 | Extension of concept (e.g., plural forms: *nous, vous, ils/elles*). | 2–3 min |
| **Block 3** | Explanation 3 + Exercise 3 *(Optional)* | Irregularities, silent letters, or common confusion pitfalls. | 2–3 min |
| **Block 4** | Explanation 4 + Exercise 4 *(Optional)* | Full paradigm synthesis or complex sentence positioning. | 2–3 min |
| **Review** | **Personalized Feedback** | Algorithmic diagnosis: displays custom tips based on errors in Blocks 1–4. | 1–2 min |
| **Exam** | **Final Written Exam** | Unassisted active typing in full sentence context. | 2–3 min |

---

### 3.2 Supported Exercise Types in the Grammar Bank

The generator assigns one of the following 5 exercise formats to each block:

#### 1. Fill in the Gaps (Multiple Choice · 4 Options)
* **Mechanics**: Sentence with one missing grammatical item (e.g., *"Vous ______ français ?"*). 4 clickable chips are shown (`êtes`, `suis`, `sont`, `es`).
* **Usage**: Best for Block 1 or when introducing brand-new morphological patterns.

#### 2. Drag & Drop Word Order (Syntax Builder)
* **Mechanics**: Source container holds scrambled word tiles. Learner drags tiles into the designated target zone to build a syntactically correct sentence.
* **Usage**: Ideal for negation placement (`ne... pas`), question inversion, adverb placement, or adjective position.

#### 3. Drag & Drop Form to Personal Pronoun
* **Mechanics**: Pronouns are listed vertically (`je`, `tu`, `il/elle`, `nous`, `vous`, `ils/elles`). Conjugated forms appear as draggable pills. Learner drags each form to its corresponding subject pronoun.
* **Usage**: High-retention tactile drill for verb morphology and pronoun systems.

#### 4. Write Form to Personal Pronoun
* **Mechanics**: Pronoun list is displayed with empty text inputs beside each subject. Learner must manually **type** the corresponding conjugated form or pronoun.
* **Usage**: Active recall benchmark before moving to full sentence production.

#### 5. Sentence Gap-Fill with Exact Typing
* **Mechanics**: Contextual sentence with an input field inside the text.
  * **With Hint**: A prompt badge shows the target base form: *"Demain, nous [partir] ______ à Paris."*
  * **Without Hint**: The context dictates the answer without prompting: *"Je parle anglais, mais elle ______ espagnol."*
* **Usage**: Standard format for Step D (Final Exam).

---

## 4. Technical Data Schema

### 4.1 Brief Schema (`LessonBrief` for Grammar)

```typescript
import { z } from 'zod';

const TrimmedString = (max: number) =>
  z.string()
    .min(1)
    .max(max)
    .refine((s) => s.trim() === s, { message: 'Must be trimmed without leading/trailing whitespace' });

export const GrammarExerciseTypeSchema = z.enum([
  'gap_fill_multiple_choice',
  'drag_drop_word_order',
  'drag_drop_pronoun_match',
  'write_pronoun_form',
  'gap_fill_typing_with_hint',
  'gap_fill_typing_no_hint',
]);

export const GrammarTeachingBlockSchema = z.object({
  subTopic: TrimmedString(100),                // e.g., "Singular forms: je, tu, il/elle"
  explanation: TrimmedString(300),             // Concise rule explanation
  examples: z.array(TrimmedString(300)).min(2).max(4), // Highlighted example sentences
  recommendedExercise: GrammarExerciseTypeSchema,
  isIrregularOrPitfall: z.boolean().default(false), // True if block covers exceptions
});

export const GrammarLessonBriefSchema = z.object({
  kind: z.literal('grammar'),
  objective: TrimmedString(300),
  topic: TrimmedString(60),                    // Topic enum string from Milestone 1
  blocks: z.array(GrammarTeachingBlockSchema).min(2).max(4), // Exactly 2 to 4 blocks
  commonErrors: z.array(TrimmedString(300)).min(1).max(4),   // Diagnostic templates for feedback
  finalExamType: z.literal('write_pronoun_form').or(z.literal('gap_fill_typing_no_hint')),
});

export type GrammarLessonBrief = z.infer<typeof GrammarLessonBriefSchema>;
```

---

### 4.2 Example JSON Payload (`fr-verb-etre-present`)

```json
{
  "kind": "grammar",
  "objective": "Conjuguer le verbe être au présent de l'indicatif pour tous les pronoms.",
  "topic": "verbs_morphology",
  "blocks": [
    {
      "subTopic": "Les formes du singulier (je, tu, il/elle)",
      "explanation": "Au singulier, le verbe être change complètement de forme : je suis, tu es, il/elle est.",
      "examples": [
        "Je suis étudiant.",
        "Tu es en retard.",
        "Elle est française."
      ],
      "recommendedExercise": "drag_drop_pronoun_match",
      "isIrregularOrPitfall": false
    },
    {
      "subTopic": "Les formes du pluriel (nous, vous, ils/elles)",
      "explanation": "Au pluriel, attention à la liaison avec 'nous' et 'vous' : nous sommes, vous êtes, ils/elles sont.",
      "examples": [
        "Nous sommes à Paris.",
        "Vous êtes prêts ?",
        "Ils sont espagnols."
      ],
      "recommendedExercise": "gap_fill_multiple_choice",
      "isIrregularOrPitfall": false
    },
    {
      "subTopic": "Piège fréquent : 'es' vs 'est' vs 'sont'",
      "explanation": "Ne confondez pas 'tu es' (avec un s) et 'il est' (avec un t). Avec 'ils' au pluriel, utilisez 'sont'.",
      "examples": [
        "Tu es ici. (2e pers. singulier)",
        "Il est ici. (3e pers. singulier)",
        "Ils sont ici. (3e pers. pluriel)"
      ],
      "recommendedExercise": "write_pronoun_form",
      "isIrregularOrPitfall": true
    }
  ],
  "commonErrors": [
    "Confusion entre 'tu es' et 'il est' : rappelez-vous que 'tu' prend toujours un 's'.",
    "Oubli de la consonne muette : 'es' et 'est' se prononcent de la même façon mais s'écrivent différemment.",
    "Confusion entre 'sont' (verbe être) et 'ont' (verbe avoir)."
  ],
  "finalExamType": "gap_fill_typing_no_hint"
}
```

---

## 5. UI/UX Rules & Interaction Details

1. **Weakness Feedback Algorithm**:
   * During Blocks 1–4, every wrong answer records the associated `subTopic` tag.
   * If error count $> 0$, the screen displays:
     > *"Review Tip: You made a mistake with [subTopic]. Remember: [matching commonErrors item]"*
   * If error count $= 0$, the screen displays:
     > *"Excellent mastery! You completed all practice blocks with zero errors. Let's finish with the final exam."*
2. **Mobile Drag & Drop Ergonomics**:
   * Draggable tiles feature generous touch targets (minimum $48 \times 48\text{ px}$).
   * Alternative tap-to-place is supported: tapping a source tile, then tapping a slot places the tile without requiring drag gestures.
3. **Accents & Typing Normalization**:
   * On mobile, an accents toolbar (`é`, `è`, `ê`, `à`, `ç`, `ù`, `œ`) is docked above the software keyboard.
   * Casing and surrounding whitespace are trimmed and ignored. Missing accents produce a warning toast rather than an outright fail when testing non-accent-critical stems.