# 📖 Vocabulary Lesson Specification (10–15 min)

> **Milestone 2 · Course Roadmap & Lessons Architecture**  
> *Target Duration: 10–15 minutes | Level: CEFR A1–B1 | Status: Approved Specification*

---

## 1. Overview & Pedagogical Strategy

Vocabulary lessons are designed for **active lexical acquisition and gender retention**. Rather than passive flashcard swiping, the lesson transitions smoothly from receptive familiarity to recognition, guided production, and finally unassisted written production.

### Core Principles
1. **Systematic Gender Anchor**: Every noun in the target language (e.g., French/German) displays its gender indicator `(m)`, `(f)`, or `(n)` alongside the definite article (`la table (f)`) in all learning phases.
2. **Production-First Gap Filling**: In the sentence practice phase, multiple options are visible as reference, but learners **cannot click to select**—they are required to physically type the word.
3. **Gender Testing Exam**: In the final exam, gender hints are removed. The learner must actively produce the word **with its indefinite article** (`un` / `une`), verifying both spelling and gender acquisition.

---

## 2. Interactive Lesson Flowchart

```mermaid
flowchart TD
    Start(["Start Vocabulary Lesson<br/>(8–12 Words · 10–15 min)"]) --> S1

    subgraph Phase1["Phase 1: Receptive Acquisition"]
        S1["Step 1: Introduction<br/>• Target language presentation with audio<br/>• Mother tongue translation<br/>• Gender indicator visible: e.g., 'la table (f)'"]
        S2["Step 2: Flipping Flashcards<br/>• Front: Mother tongue<br/>• Back: Target word + audio + gender '(f)'<br/>• Self-paced audio reinforcement"]
        S1 --> S2
    end

    subgraph Phase2["Phase 2: Recognition & Consolidation"]
        S3["Step 3: Matching Pairs on One Page<br/>• Column A: Mother tongue words<br/>• Column B: Target words + gender '(f)'<br/>• Interactive tap-to-pair"]
        S4["Step 4: Vocabulary Overview<br/>• Comprehensive consolidation board<br/>• Displays all lesson words with articles & gender"]
        S2 --> S3 --> S4
    end

    subgraph Phase3["Phase 3: Active Production & Assessment"]
        S5["Step 5: Fill-in-the-Blank with Active Typing<br/>• Sentence with gap<br/>• 4 reference choices shown (non-clickable)<br/>• Learner MUST type the root word (no article)<br/>• Gender indicator visible: (f)"]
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