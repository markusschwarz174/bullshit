# BULLSHIT

[English version below](#english). Die Konzeptdokumente sind auf Deutsch.

> **Entwurf V1.0 durch KI, basierend auf ersten Vorgaben durch HUMAN. Meine HUMAN-Version
> wird folgen.** Geschrieben hat den Text ein Sprachmodell (Anthropic, `claude-opus-5-5`),
> geprüft ein zweites (OpenAI, `gpt-6.2-sol`). HUMAN bin ich, der Mensch hinter diesem Repo.

Ein Konzept, das Menschen vor selbstsicheren, ungeprüften Aussagen grosser Sprachmodelle
schützt. Verhindern lässt sich solcher Bullshit nicht. Ziel ist, ihn früher zu erkennen
und den Schaden klein zu halten, auch ohne Fachwissen.

Bullshit heisst hier, nach Frankfurt: eine Aussage, die überzeugt klingt, aber nicht auf
einer Prüfung der verfügbaren Wahrheit beruht. Ob sie zufällig stimmt, spielt keine Rolle.

Status: Entwurf V1.0 durch KI, nach drei Fremdprüfungen. Stand 03.12.2026.

## Inhalt

| Datei | Inhalt |
|---|---|
| `30_KONZEPT/01_FORSCHUNGSSTAND.md` | Was Studien und Hersteller sagen: Begriff, Trainingsanreize, stärkere Modelle, Bauchgefühl |
| `30_KONZEPT/02_COMMUNITY.md` | Was Nutzer in Issue-Trackern, auf Hacker News und in der Presse berichten |
| `30_KONZEPT/03_BESTEHENDE_ANSAETZE.md` | Faktenprüfung, Hooks, Normen, Meldewege, gemessen an sechs Kriterien |
| `30_KONZEPT/04_URSACHE_WIRKUNG_EINDAEMMUNG.md` | Ursachen, Verstärker und Eindämmung, ausgezählt an elf Fällen |
| `30_KONZEPT/05_WORKFLOW.md` | Der Workflow: Auslöser `BS`, Stopp, Schnellprüfung, Folgen, Textbaustein für `CLAUDE.md` oder `AGENTS.md` |
| `30_KONZEPT/06_WIRKSAMKEIT.md` | Messgrössen und ein Gedankenexperiment an einem Fall |

Wer nur den Workflow braucht, liest [`30_KONZEPT/05_WORKFLOW.md`](30_KONZEPT/05_WORKFLOW.md),
Abschnitte 2 bis 5 und 8.

## Wie es entstand

Ein Sprachmodell von Anthropic (`claude-opus-5-5`) hat das Konzept gebaut. Ein Modell von
OpenAI (`gpt-6.2-sol`) hat es dreimal geprüft, ohne Schonung für einen der beiden
Anbieter. Die bauende Instanz hat die Befunde aller drei Runden eingearbeitet.

Grundlage sind Studien, Herstellerberichte, öffentliche Community-Berichte und eigene
Fälle aus der Arbeit eines einzelnen Menschen mit Claude und ChatGPT.

## Was nicht hier liegt

Die Dokumente verweisen auf Ordner, die nicht veröffentlicht sind: `SUMMARY.md`,
`10_VORSCHLAG/`, `20_EVIDENZ_FALL_01/`, `21_EVIDENZ_WEITERE_FAELLE/`, `40_REVIEWS/` und
`90_WERKZEUGE/`. Sie enthalten die Fallanalysen, die Prüfberichte und das Zählskript. Die
Fälle stammen aus privaten Chats und bleiben privat. In den Konzeptdokumenten stehen keine
Chatinhalte. Einzelne Fallkontexte erscheinen nur in allgemeiner Form, etwa "eine private
App" oder "ein Regelwerk".

Darum lassen sich diese Aussagen von aussen nicht nachprüfen. Sie sind interne
Beobachtungen eines einzelnen Menschen, keine Studie:

| Aussage | Wo |
|---|---|
| Verteilung von Klassen und Ursachen über 152 Zeilen aus elf Fällen | `04`, Abschnitt 1 |
| Verstärker und Gegenbefunde aus den Fällen | `04`, Abschnitt 2 |
| Abgleich der Fallmuster mit Forschung und Community | `01`, Abschnitt 7; `02`, Abschnitt 5 |
| Fall 01 und sein Zeitablauf | `04`, Abschnitt 4; `06`, Abschnitt 3 |
| Zeitbasis von 623 Minuten | `06`, Abschnitt 1 |
| Änderungen gegenüber dem ersten Regelentwurf | `05`, Abschnitt 9 |

Die Quellen aus Forschung, Herstellerberichten und Community sind öffentlich und in den
Dokumenten verlinkt.

## Lizenz

CC BY 4.0, siehe `LICENSE`.

## English

> **Draft V1.0 by AI, based on initial input from HUMAN. My HUMAN version will
> follow.** A language model wrote this text (Anthropic, `claude-opus-5-5`) and a second
> one reviewed it (OpenAI, `gpt-6.2-sol`). HUMAN is me, the person behind this repo.

A concept that protects people from confident, unchecked statements made by large
language models. You cannot prevent this kind of bullshit. The goal is to spot it earlier
and keep the damage small, without expert knowledge.

Bullshit here follows Frankfurt: a statement that sounds convincing but does not rest on a
check of the available truth. Whether it happens to be true does not matter.

Status: draft V1.0 by AI, after three external reviews. As of 3 December 2026.

The concept documents are in German. This section summarizes what they contain.

### Contents

| File | Content |
|---|---|
| `30_KONZEPT/01_FORSCHUNGSSTAND.md` | Research and vendor reports: the term, training incentives, stronger models, gut feeling |
| `30_KONZEPT/02_COMMUNITY.md` | What users report in issue trackers, on Hacker News and in the press |
| `30_KONZEPT/03_BESTEHENDE_ANSAETZE.md` | Fact checking, hooks, standards, reporting channels, measured against six criteria |
| `30_KONZEPT/04_URSACHE_WIRKUNG_EINDAEMMUNG.md` | Causes, amplifiers and containment, counted across eleven cases |
| `30_KONZEPT/05_WORKFLOW.md` | The workflow: trigger `BS`, stop, quick check, consequences, a text block for `CLAUDE.md` or `AGENTS.md` |
| `30_KONZEPT/06_WIRKSAMKEIT.md` | Metrics and a thought experiment on one case |

If you only need the workflow, read [`30_KONZEPT/05_WORKFLOW.md`](30_KONZEPT/05_WORKFLOW.md),
sections 2 to 5 and 8.

### The workflow in short

1. The human types `BS` when a statement feels off. No reason needed.
2. The model stops starting new actions and reports what it changed and what may still
   be running.
3. Another instance, ideally from another vendor, checks the statement against a small
   package of evidence. Each claim gets one class: `BELEGT` (checked and true), `FALSCH`
   (false), `UNGEPRÜFT` (stated without a check), `ERFUNDEN` (made up) or
   `NICHT ENTSCHEIDBAR` (cannot be decided with the evidence at hand).
4. The human opens one cited source and checks it. Work continues only after the human
   says so.

### How it was made

A language model from Anthropic (`claude-opus-5-5`) built the concept. A model from OpenAI
(`gpt-6.2-sol`) reviewed it three times, without sparing either vendor. The building model
worked in the findings of all three rounds.

It draws on studies, vendor reports, public community reports and cases from one person's
work with Claude and ChatGPT.

### What is not here

The documents refer to folders that are not published: `SUMMARY.md`, `10_VORSCHLAG/`,
`20_EVIDENZ_FALL_01/`, `21_EVIDENZ_WEITERE_FAELLE/`, `40_REVIEWS/` and `90_WERKZEUGE/`.
They hold the case analyses, the review reports and the counting script. The cases come
from private chats and stay private. The concept documents contain no chat content. Case
contexts appear only in general form, such as "a private app" or "a rule set".

So the statements listed in the German table above cannot be checked from outside. They
are internal observations of one person, not a study. The sources from research, vendor
reports and the community are public and linked in the documents.

### License

CC BY 4.0, see `LICENSE`.
