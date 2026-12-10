# ITM-Skills: KI-Assistenten für Lehre und Forschung

<img src="assets/rechtsmentor-icon.png" alt="RechtsMentor" width="96" align="right">

Dieses Repository stellt die KI-Assistenten des Instituts für Informations-, Telekommunikations- und Medienrecht (ITM) der Universität Münster als offene **Agent Skills** (`SKILL.md`-Standard, [agentskills.io](https://agentskills.io)) bereit. Sie ersetzen die bisherigen Custom GPTs, die OpenAI zum 11. Dezember 2026 abschaltet.

**Stand:** 12/2026

## Verfügbare Skills

| Skill | Beschreibung | Download |
|---|---|---|
| **RechtsMentor** | Begleitet Lehrende und Studierende in der rechtswissenschaftlichen Ausbildung: Voten zu Seminararbeiten, Prüfung von Literaturverzeichnissen, Zitierhilfe nach ITM-Formalia, Seminarplanung und Themenfindung, Übungsfälle und Vortragsgliederungen. | [`rechtsmentor.zip`](../../releases/latest/download/rechtsmentor.zip) |
| **IT-Verträge-Prüfer** | folgt in Kürze | – |

## Installation

**Weg 1 – Direkter Skill-Import (empfohlen)**

- **Claude (Free und Abo):** Einstellungen → Funktionen → „Codeausführung und Dateierstellung“ aktivieren → Anpassen → Skills → `rechtsmentor.zip` hochladen.
- **Google Gemini (Free und Abo):** Anpassen → Skills → `rechtsmentor.zip` bzw. Ordner hochladen. Aufruf automatisch oder per `/rechtsmentor`.
- **ChatGPT (Edu, Business, Enterprise):** Plugins → Skills → Hochladen. Aufruf per `@rechtsmentor`.

**Weg 2 – ChatGPT Free / Plus (über Projekte)**

Legen Sie ein neues Projekt an, kopieren Sie den Inhalt von [`SKILL.md`](skills/rechtsmentor/SKILL.md) (ohne den Kopfbereich zwischen den `---`-Zeilen) in die Projektanweisungen und laden Sie die Datei [`references/leitlinien.md`](skills/rechtsmentor/references/leitlinien.md) als Projektdatei hoch. Damit bleiben im kostenlosen Tarif vier Plätze für eigene Dokumente frei, etwa die zu prüfende Arbeit.

**Weg 3 – Universell / Uni-KI-Portal**

Kopieren Sie den Inhalt der `SKILL.md` als Startprompt in Ihr KI-Werkzeug und fügen Sie bei Bedarf die Datei `references/leitlinien.md` an.

## Aufbau

```
skills/
└── rechtsmentor/
    ├── SKILL.md          # Anweisungen des Assistenten
    └── references/
        └── leitlinien.md # Leitlinien für Votum, Literaturverzeichnis, Zitation, Seminar, Präsentation
```

## Wichtige Hinweise

- **Keine Rechtsberatung:** Die Skills sind Lehr- und Lernwerkzeuge. Sie erbringen keine Rechtsberatung und keine Rechtsdienstleistung im Sinne des RDG.
- **Fehler möglich:** KI-Modelle können Inhalte, Quellen und Fundstellen erfinden („Halluzinationen“). Prüfen Sie alle Ergebnisse, insbesondere Zitate und Rechtsprechungsnachweise, eigenständig.
- **Prüfungsleistungen:** Voten dienen ausschließlich der Selbstkontrolle. Die Verwendung zur Erstellung oder Korrektur von Prüfungsarbeiten ist ausgeschlossen.
- **Datenschutz:** Beim Import eines Skills hat das ITM keinen Zugriff auf Ihre Eingaben. Es gelten die Bedingungen des jeweiligen KI-Anbieters. Laden Sie keine personenbezogenen Daten Dritter hoch.
- **Gute wissenschaftliche Praxis:** Die Votum-Leitlinien orientieren sich an den Leitlinien der Zivilrechtslehrervereinigung e.V. [„Gute wissenschaftliche Praxis für das Verfassen wissenschaftlicher Qualifikationsarbeiten“](http://www.zlv-info.de/fileadmin/PDF/Leitlinien/Gute_wissenschaftliche_Praxis_fuer_das_Verfassen_wissenschaftlicher_Qualifikationsarbeiten.pdf).

## Lizenz

Die Inhalte stehen unter der Lizenz [Creative Commons Namensnennung 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.de). Namensnennung: ITM, Universität Münster.
