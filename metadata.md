# Corpus Metadata

## 1. Corpus overview

| Field | Value |
|---|---|
| Corpus title | Negotiating a Shared Memory in Dutch Conversation (Africa vacation) |
| Compiled by | Zoë Langelaan (student number: [To be filled in]) |
| Course | Language as Data, VU Amsterdam, 2026 |
| Version / last updated | v3, [18 December 2026] |
| Repository | https://github.com/Z-Langelaan/LanguageAsData |

## 2. Recording

| Field | Value |
|---|---|
| Date | 3 November 2026 |
| Location | Lisse, the Netherlands |
| Setting | Informal conversation between granddaughter and grandmother |
| Device / format | Iphone 16 |
| Total duration | 10:25 |
| Transcribed portion | 3:00 |
| Topic | Jointly recalling a shared vacation to Africa |
| Prompt given | "Tell me about your vacation to Africa" |

## 3. Participants

| | Speaker A | Speaker B |
|---|---|---|
| Name / pseudonym | Joël | Anneke |
| Age | 25 | 69 |
| Gender  | Female | Female |
| First language(s) | Dutch | Dutch |
| Other languages | None |
| Language of recording | Dutch | Dutch |
| Regional variety / accent | ABN | ABN |
| Role in the conversation | Granddaughter; mostly narrative recall | Grandmother; mostly short reactive turns |

**Relationship:** Granddaughter and grandmother. 

## 4. Consent and data protection

- Written informed consent was obtained from both participants on [3/11/2026] .
- The data are used only for the Language as Data course.

## 5. Transcription

| Field | Value |
|---|---|
| Tool | ELAN |
| Tiers | Speaker A (`Joël`), Speaker B (`Anneke`) |
| Conventions | Jefferson (2004); see the list of symbols below |
| Utterance definition | A new utterance begins when the topic of what is being said changes, whether by the same speaker or by the other participant. Unfinished thoughts abandoned at a topic change are treated as separate utterances. |
| Number of utterances | 96 (Joël 46, Anneke 50) |
| Tokens / types | TTR = 0.380; function words 56.2%, content words 43.8% |
| Gold-standard transcript | [To be filled in, e.g., revised after A1/A2 feedback] |

**Jefferson symbols used:** [To be filled in based on your ELAN file, e.g. `(.)` `(0.5)` `[ ]` `=` `:` `↑ ↓` `°quiet°` `CAPS` `.hhh` `(word)`]

## 6. Annotation layers

### 6.1 Dialogue acts – first scheme (A2 Part 1, Bunt et al. 2012)

| Field | Value |
|---|---|
| Tiers | `DialogueAct_S1`, `DialogueAct_S2` |
| Scheme | Provided schema based on Bunt et al. (2012): ACKNOWLEDGEMENT, ANSWER, DIRECTIVE, EXPRESSIVE, OTHER, QUESTION, REPAIR, STATEMENT |
| Unit | Utterance (single label) |
| Annotators | Roos Lindeboom, Zoë Langelaan |
| Agreement | Cohen's κ = 0.421, raw agreement = 56.2%, N = 96 (Joël κ = 0.412; Anneke κ = 0.420) |

### 6.2 Dialogue acts – created scheme (A2 Part 2 / Squib)

| Field | Value |
|---|---|
| Tiers | `DialogueAct_S1`, `DialogueAct_S2` |
| Scheme | Custom scheme: AGREEMENT, ANSWER, CLARIFICATION, DISAGREEMENT, OPINION, OTHER, QUESTION, RESPONSE, STATEMENT |
| Unit | Utterance (single label; most dominant label where unsure; `OTHER` if none applies) |
| Annotators | Roos Lindeboom, Zoë Langelaan |
| Agreement | Cohen's κ = 0.462, raw agreement = 53.1%, N = 96 (Joël κ = 0.373, 45.7%; Anneke κ = 0.543, 60.0%) |

### 6.3 Linguistic phenomenon (squib)

| Field | Value |
|---|---|
| Phenomenon | Speakers' positioning towards recalled content in shared memory co-construction (stating, agreeing, disagreeing, opinion, clarifying) |
| Tiers | `[To be filled in, e.g. DA_Joël, DA_Anneke or dedicated squib tiers]` |
| Labels | AGREEMENT, ANSWER, CLARIFICATION, DISAGREEMENT, OPINION, OTHER, QUESTION, RESPONSE, STATEMENT |
| Unit / span | Utterance |
| Guidelines | `[To be filled in, e.g. guidelines/annotation_guidelines_v3.pdf]` |
| Pilot | [To be filled in] |
| Annotators | Roos Lindeboom, Zoë Langelaan |
| Agreement | Cohen's κ = 0.462 overall (see 6.2) |
| Gold labels | [To be filled in] |
| LLM annotation | Still to be added (missing in current draft of squib) |

## 7. Files in the repository

| File / Folder | Description |
|---|---|
| `A1/` | Assignment 1 materials: ELAN files, metadata, `A1_notebook.ipynb`, `Data/` (full audio recording, 3-minute audio, transcription in 3 different exports) |
| `A2/` | Assignment 2 materials: `A2_part1.ipynb`, `A2_part2_Labels.ipynb`, `A2_part3_LLM.ipynb` |
| `A2/data/RoosA2_Part1.txt` | Utterances labelled using the provided schema (Roos) |
| `A2/data/RoosA2_Part2.txt` | Utterances labelled using the newly implemented schema (Roos) |
| `A2/data/LangelaanA2_Part1.txt` | Utterances labelled using the provided schema (Langelaan) |
| `A2/data/LangelaanA2_Part2.txt` | Utterances labelled using the newly implemented schema (Langelaan) |
| `Squib/` (main page) | Final squib materials: `Squib_Part1.ipynb` (agreement analysis, confusion matrices, per-label F1-scores, speaker-based distributions) |
| `README.md` | Overview of the repository and how to run the code |

## 8. Known issues and limitations

- Moderate inter-annotator agreement for both schemes (κ = 0.421 and κ = 0.462); scheme can be improved.
- Speaker asymmetry in agreement (Joël κ = 0.373 vs. Anneke κ = 0.543 in the created scheme): narrative-recall turns are harder to classify than short reactive moves.
- Functional ambiguity: single-label annotation forces a choice among several applicable labels.

## 9. Change log

| Date | Change |
|---|---|
| [3 Nov 2026] | v1: recording  |
| [22 Nov 2026] | v2:  A1 transcript / corpus preparation |
| [1 Dec 2026] | v3: Dialogue label tiers added |
| [10 Dec 2026] | v4: A2 inter-annotator agreement and LLM annotation materials added |
| [20 Dec 2026] | v5: Squib final analysis |