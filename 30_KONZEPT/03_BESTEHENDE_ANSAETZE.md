# Bestehende Ansätze

> **Entwurf V1.0 durch KI, basierend auf ersten Vorgaben durch HUMAN. Die HUMAN-Version
> wird folgen.** Geschrieben von Anthropic `claude-opus-5-5`, geprüft von OpenAI
> `gpt-6.2-sol`. HUMAN ist der Mensch hinter diesem Repo. Siehe [README](../README.md).

Phase 3 des Konzepts BULLSHIT. Stand 03.12.2026 01:58, überarbeitet 03.12.2026 02:42,
03:15 und 03:33 nach drei Fremdprüfungen (`40_REVIEWS/`, nicht veröffentlicht).

Die Frage dieser Phase lautet: Gibt es schon ein Konzept, eine Regel, ein Werkzeug oder
einen Standard, der den Bedarf deckt? Wenn ja, nutzen statt neu bauen.

Abschnitt 1 legt fest, woran die Funde gemessen werden. Abschnitte 2 bis 6 beschreiben die
Funde. Abschnitt 7 bewertet sie in einer Tabelle. Abschnitt 8 gibt die Empfehlung und ist
Deutung.

## 1. Woran gemessen wird

Die Kriterien folgen aus den Fällen (`21_EVIDENZ_WEITERE_FAELLE/UEBERSICHT.md`), dem
Forschungsstand (`01`) und der Community (`02`).

| Nr | Kriterium | Warum |
| --- | --- | --- |
| K1 | HUMAN löst aus, ohne Fachwissen und ohne Begründung | Das Bauchgefühl meldet Reibung, findet aber den Fehler nicht (`01`, Abschnitt 5) |
| K2 | Eine unabhängige Instanz prüft, nicht das Modell selbst | Selbstkorrektur scheitert, Modelle bevorzugen eigene Texte (`01`, Abschnitt 6) |
| K3 | Geprüft wird an der Wirklichkeit: Datei, Ausgabe, Diff | Ein Prüfagent ohne Wirklichkeit bestätigt falsches Grün (`02`, Codex #59490) |
| K4 | Deckt Agentenaussagen ab: "fertig", "getestet", "HUMAN hat entschieden" | Das sind die teuren Aussagen in den Fällen, nicht Weltwissen |
| K5 | Benennt Ursache (auch HUMAN, SPEC, WERKZEUG) und Zeitverlust | Ohne Ursache keine Lehre |
| K6 | Wirkt auch, wenn das Modell die Regel nicht befolgt | Regeln werden gelesen, bestätigt und gebrochen (`02`, Abschnitt 2.3) |

## 2. Automatische Faktenprüfung

**FActScore** (Min und andere, EMNLP 2023). Zerlegt einen langen Text in atomare Fakten und
prüft jeden gegen eine verlässliche Wissensquelle. ChatGPT erreichte bei Biografien nur
58 %. Der automatische Schätzer liegt unter 2 % Fehler.

**SAFE** (Wei und andere, NeurIPS 2024). Ein Sprachmodell zerlegt die Antwort in Fakten und
prüft jeden mit einer Google-Suche. Es stimmte in 72 % der Fälle mit menschlichen Prüfern
überein. In einer Stichprobe von 100 Streitfällen lag es in 76 % richtig. Es ist mehr als
20-mal billiger als Menschen.

**Chain-of-Verification** (Dhuliawala und andere, 2023). Das Modell entwirft eine Antwort,
plant Prüffragen, beantwortet sie unabhängig vom Entwurf und schreibt dann die geprüfte
Antwort. Das senkt Halluzinationen über mehrere Aufgaben.

**SelfCheckGPT** (Manakul, Liusie, Gales, EMNLP 2023). Stellt dieselbe Frage mehrmals und
prüft, ob die Antworten übereinstimmen. Braucht keine externe Datenbank.

**Citations-API** (Anthropic). Das Modell nennt zu jeder Aussage die genaue Stelle in den
mitgegebenen Dokumenten, bei Text auf Zeichen genau, bei PDF auf die Seite.

Bewertung: Alle fünf prüfen Weltwissen oder Dokumentinhalt. Keiner prüft, ob ein Test
wirklich lief, ob eine Datei gelesen wurde oder ob HUMAN etwas entschieden hat (K4).
SAFE, Chain-of-Verification und SelfCheckGPT lassen wieder ein Sprachmodell prüfen.
SelfCheckGPT prüft das Modell sogar an sich selbst. Das widerspricht K2. Brauchbar ist die
Idee der Zerlegung in einzelne Behauptungen. Der Regelvorschlag in `10_VORSCHLAG` macht in
Abschnitt 3.1 dasselbe, ohne es so zu nennen.

## 3. Menschliche Prüfung anstossen

**Cognitive forcing functions** (Buçinca, Malaya, Gajos, 2021, N=199). Gestaltungen, die
den Menschen zwingen, selbst nachzudenken, bevor er die KI-Empfehlung sieht. Sie senkten
das blinde Vertrauen deutlicher als Erklärungen der KI. Die Teilnehmenden mochten genau
die wirksamsten Varianten am wenigsten. Menschen mit Freude am Denken profitierten mehr.

**Unsicherheit in der Ich-Form** (Kim und andere, FAccT 2024, siehe `01`). Senkt das
blinde Vertrauen, beseitigt es aber nicht.

Bewertung: Diese Ansätze setzen beim Menschen an (K1). Sie wirken vor der Entscheidung,
nicht nachher. Sie verlangen, dass das System sie einbaut. HUMAN kann sie in einem
Chatfenster nicht einschalten. Und der Befund von Buçinca zeigt eine Falle: Was wirkt, ist
unbequem. Ein "kleiner" HUMAN mit wenig Zeit wird es abschalten.

## 4. Technische Sperren

**Hooks in Claude Code** (Dokumentation "Hooks reference"). Vom Nutzer definierte Befehle,
die an festen Punkten laufen, zum Beispiel vor jedem Werkzeugaufruf (`PreToolUse`). Ein
Hook kann den Aufruf sperren. Die Dokumentation schränkt ein: Für eine harte Erlaubnis oder
Sperre soll man das Berechtigungssystem nehmen, weil ein bestimmter Filter in Hooks nur
"best effort" ist.

**Ein Beispiel aus der Praxis.** Ein Hook kann Schreibversuche des Agenten in einen
bestimmten Bereich sperren und den Inhalt stattdessen auf eine Liste zur Prüfung durch den
Menschen umleiten. HUMAN nutzt eine solche Sperre. Belegt ist dazu nur ein berichteter
Test. Wie zuverlässig sie in allen Lagen sperrt, habe ich nicht geprüft. Die Idee ist die
Art Handgriff, die die Community beschreibt: keine Bitte an das Modell, sondern eine
Sperre im Werkzeug.

**OWASP LLM06:2025 Excessive Agency.** Nennt als Ursachen zu viele Funktionen, zu viele
Rechte und zu viel Autonomie. Eine Gegenmassnahme: Ein Mensch muss Handlungen mit grosser
Wirkung freigeben, bevor sie geschehen.

Bewertung: Technische Sperren erfüllen K6. Sie wirken, auch wenn das Modell die Regel
ignoriert, soweit das Werkzeug den Aufruf wirklich abfängt. (In der Tabelle unten erfüllt
auch Cognitive forcing K6, weil es beim Menschen ansetzt.) Sie verhindern aber nur Handlungen. Gegen eine falsche Aussage
im Text helfen sie nicht. Und sie verlangen jemanden, der sie einrichtet. Ein Laie im
Chatfenster hat keine Hooks.

## 5. Normen und Rahmenwerke

**NIST AI 600-1, Generative AI Profile** (26.07.2024, PDF-Seiten 8 und 13). Führt
"Confabulation" als Risiko: überzeugt vorgetragene, aber falsche Inhalte, durch die
Nutzer getäuscht werden können. Führt "Human-AI Configuration" als Risiko, mit
Automatisierungsbias und übermässigem Vertrauen. Ein Satz ist für dieses Konzept wichtig:
Weil generative KI komplexer und verlässlicher wird, können Menschen sich mit der Zeit
übermässig auf sie verlassen. Das passt zur Vermutung aus `01`, Schluss 4, dass bessere
Modelle das Problem für HUMAN verschärfen können. NIST beschreibt ein Risiko, keine
Messung.

**OWASP LLM09:2025 Misinformation.** Nennt Halluzination und übermässiges Vertrauen als
Ursachen. Gegenmassnahmen: Ausgaben mit vertrauenswürdigen externen Quellen abgleichen,
menschliche Aufsicht und Faktenprüfung bei kritischen Inhalten.

**EU AI Act, Artikel 14 (menschliche Aufsicht).** Hochrisiko-Systeme müssen so gebaut sein,
dass Menschen sie wirksam beaufsichtigen können. Die Aufsicht soll sich des
Automatisierungsbias bewusst bleiben und die Ausgabe missachten, übersteuern oder rückgängig
machen können. Gilt nur für Hochrisiko-Systeme, laut Seite ab 02.12.2027 bzw. 02.08.2028.

**EU AI Act, Artikel 4 (KI-Kompetenz).** Anbieter und Betreiber sollen für ausreichende
KI-Kompetenz ihres Personals sorgen. Ein bestimmtes Niveau müssen sie nicht garantieren.

Bewertung: Die Normen benennen das Problem genau, mit denselben Begriffen wie dieses
Konzept. Sie richten sich an Hersteller und Betreiber, nicht an den einzelnen Nutzer. Ein
privater HUMAN mit einem Chat-Abo ist weder Betreiber eines Hochrisiko-Systems noch hat er
Personal. Für ihn sagen die Normen: Prüfe nach. Wie, sagen sie nicht.

## 6. Vorfallmeldung und Rückmeldung an Hersteller

**AI Incident Database** (Responsible AI Collaborative). Sammelt Schäden und Beinahe-Schäden
durch KI im Einsatz. Die neueste Meldung am 03.12.2026 trägt die Nummer 1857, vom
28.11.2026. Replit, Cursor und Gemini CLI aus `02` sind dort laut Suchergebnissen erfasst. Die
Einträge selbst habe ich nicht geöffnet.

**Datenbank von Charlotin** (siehe `02`). 2390 Gerichtsfälle mit erfundenen Inhalten.

**Meldewege der Hersteller.** Anthropic: Daumen runter im Client, `/bug` in Claude Code
(die gelesenen Issues tragen eine "Feedback ID"), GitHub-Issues. OpenAI: Feedback in
ChatGPT, hochgeladene Threads in Codex (die Issues nennen "Uploaded thread"),
GitHub-Issues.

Bewertung: Diese Wege sammeln Vorfälle (K5 teilweise), aber sie prüfen nichts. Die
Datenbanken nehmen, soweit ich sie gesehen habe, grosse, öffentliche Fälle auf. Die
einzelnen Einträge habe ich nicht geöffnet. Zwei Stunden für eine Versionsnummer kommen
dort vermutlich nicht an. Die Meldewege der Hersteller sind offen, aber es ist nicht sichtbar,
was mit einer Meldung geschieht. Sechs der 21 in `02` gelesenen Issues
tragen die Labels `autoclose` oder `stale`.

## 7. Bewertung

`ja` = deckt ab, `teils` = deckt teilweise ab, `nein` = deckt nicht ab.

| Ansatz | K1 Auslöser HUMAN | K2 unabhängig | K3 Wirklichkeit | K4 Agentenaussagen | K5 Ursache, Zeit | K6 wirkt trotz Modell |
| --- | --- | --- | --- | --- | --- | --- |
| FActScore, SAFE | nein | teils | teils (Wissensquelle, Suche) | nein | nein | nein |
| Chain-of-Verification | nein | nein | nein | nein | nein | nein |
| SelfCheckGPT | nein | nein | nein | nein | nein | nein |
| Citations-API | nein | nein | ja (Dokument) | nein | nein | teils |
| Cognitive forcing | teils | ja (Mensch) | teils | nein | nein | ja |
| Hooks, Berechtigungen | nein | ja | ja | teils (nur Handlungen) | nein | ja |
| OWASP LLM06, LLM09 | nein | teils | teils | teils | nein | nein |
| NIST AI 600-1 | nein | nein | nein | nein | teils | nein |
| EU AI Act Art. 14 | teils | ja | nein | nein | nein | nein |
| Incident-Datenbanken | teils | ja | teils | teils | teils | nein |
| Meldewege der Hersteller | ja | nein | nein | teils | nein | nein |

## 8. Ergebnis und Empfehlung (Deutung)

**Unter den untersuchten Ansätzen deckt keiner den Bedarf.** Keiner erfüllt mehr als drei
der sechs Kriterien. Ich habe nicht systematisch gesucht. Ein passendes Konzept, das ich
nicht gefunden habe, ist möglich. Die Lücke ist immer dieselbe: Die Ansätze prüfen Weltwissen
automatisch, oder sie verlangen Aufsicht, ohne zu sagen wie. Keiner gibt einem Laien einen
Auslöser in die Hand, der eine unabhängige Prüfung an der Wirklichkeit startet und
Aussagen eines Agenten über seine eigene Arbeit abdeckt.

**Was ich übernehmen würde statt neu zu bauen.**

1. Die Zerlegung in einzelne Behauptungen aus FActScore und SAFE. Der Regelvorschlag hat
   sie schon. Neu wäre nur die Ausdehnung auf Agentenaussagen.
2. Die Trennung von Entwurf und Prüfung aus Chain-of-Verification. Die Prüffragen werden
   ohne Kenntnis des Entwurfs beantwortet. Das passt zur Spezialtruppe aus dem
   Regelvorschlag.
3. Technische Sperren statt Textregeln, wo das Werkzeug sie anbietet. Für den Regelvorschlag heisst das: Die "Sofortwirkung" in Abschnitt 2 (Modell
   stoppt, ändert nichts mehr) verlässt sich auf das Modell. Nach `02` ist das genau die
   Art Regel, die gebrochen wird. Sie sollte, wo möglich, ein Hook erzwingen.
4. Die Begriffe aus NIST AI 600-1 ("Confabulation", "Human-AI Configuration") für eine
   spätere Veröffentlichung. Dann spricht das Konzept dieselbe Sprache wie die Normen.
5. Die bestehenden Meldewege der Hersteller. Kein eigener Meldeweg.

**Was neu gebaut werden muss.**

- Der Auslöser für HUMAN und die feste Reihenfolge danach. Das ist der Kern des
  Regelvorschlags und in keinem der untersuchten Ansätze beschrieben.
- Die Prüfung von Agentenaussagen über die eigene Arbeit (K4), an Dateien und Ausgaben.
- Die Ursachenzuordnung mit HUMAN, SPEC und WERKZEUG als möglichen Ursachen, nicht nur
  dem Modell.

**Eine Warnung an das eigene Konzept.** Die Spezialtruppe ist wieder ein Sprachmodell.
Codex #59490 zeigt einen Prüfagenten, der falsches Grün bestätigt. Ein anderer Anbieter
senkt das Risiko der Selbstbevorzugung (Panickssery 2024), beseitigt Bullshit aber nicht.
Die Prüfung taugt nur, wenn jede Klasse `BELEGT` auf eine Stelle zeigt, die HUMAN selbst
öffnen kann. Sonst prüft ein Modell das andere, und HUMAN glaubt wieder einem Grün, das er
nicht gesehen hat.

## 9. Quellen

Abgerufen am 03.12.2026.

| Quelle | Geprüft über | Status |
| --- | --- | --- |
| Min, S. und 8 weitere: FActScore. EMNLP 2023, arXiv:2305.14251 | https://arxiv.org/abs/2305.14251 | Abstract |
| Wei, J. und 11 weitere: Long-form factuality in large language models. NeurIPS 2024, arXiv:2403.18802 | https://arxiv.org/abs/2403.18802 | Abstract |
| Dhuliawala, S. und 6 weitere: Chain-of-Verification Reduces Hallucination in Large Language Models. arXiv:2309.11495, 2023 | https://arxiv.org/abs/2309.11495 | Abstract |
| Manakul, P., Liusie, A., Gales, M. J. F.: SelfCheckGPT. EMNLP 2023, arXiv:2303.08896 | https://arxiv.org/abs/2303.08896 | Abstract |
| Buçinca, Z., Malaya, M. B., Gajos, K. Z.: To Trust or to Think. arXiv:2102.09692, 2021, doi:10.1145/3449287 | https://arxiv.org/abs/2102.09692 | Abstract; Konferenz CSCW 2021 nicht auf der Seite bestätigt |
| Anthropic: Citations | https://platform.claude.com/docs/en/build-with-claude/citations | Seite |
| Anthropic: Hooks reference (Claude Code) | https://code.claude.com/docs/en/hooks | grösstenteils gelesen |
| OWASP Gen AI Security Project: LLM06:2025 Excessive Agency | https://genai.owasp.org/llmrisk/llm062025-excessive-agency/ | Seite |
| OWASP Gen AI Security Project: LLM09:2025 Misinformation | https://genai.owasp.org/llmrisk/llm092025-misinformation/ | Seite |
| NIST: AI 600-1, Generative Artificial Intelligence Profile, 26.07.2024, doi:10.6028/NIST.AI.600-1 | https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf | PDF, Risikoliste und Abschnitt Human-AI Configuration gelesen |
| EU AI Act, Artikel 14 und Artikel 4 | https://artificialintelligenceact.eu/article/14/ , https://artificialintelligenceact.eu/article/4/ | Seite |
| Responsible AI Collaborative: AI Incident Database | https://incidentdatabase.ai/ | Startseite |
| Meldewege der Hersteller | aus den gelesenen Issues in `02` | indirekt |
