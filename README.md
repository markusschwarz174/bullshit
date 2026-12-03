# BULLSHIT

Ein Konzept, das Menschen vor selbstsicheren, ungeprüften Aussagen grosser Sprachmodelle
schützt. Verhindern lässt sich solcher Bullshit nicht. Ziel ist, ihn früher zu erkennen
und den Schaden klein zu halten, auch ohne Fachwissen.

Bullshit heisst hier, nach Frankfurt: eine Aussage, die überzeugt klingt, aber nicht auf
einer Prüfung der verfügbaren Wahrheit beruht. Ob sie zufällig stimmt, spielt keine Rolle.

Status: Entwurf nach drei Fremdprüfungen. Stand 03.12.2026.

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
