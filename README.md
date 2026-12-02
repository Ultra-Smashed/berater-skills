# Berater-Skills

Drei Skills für Claude. Der **Wolf-of-Wall-Street-Skill** bereitet dein Verkaufsgespräch vor: Eröffnung, Fragen, Antworten auf Einwände und Abschluss, nach den bekannten Verkaufsprinzipien von Jordan Belfort. Der **Alex-Hormozi-Skill** hilft bei Preisen und Angeboten: Preiserhöhung, Garantie, Boni, nach den bekannten Ideen von Alex Hormozi. Mit **Berater bauen** baust du deinen eigenen Berater nach dem Vorbild einer Person, die du bewunderst. Kostenlos, MIT-Lizenz.

Inoffiziell: Die Skills fassen öffentlich bekannte Prinzipien in eigenen Worten zusammen. Sie sind nicht mit Jordan Belfort oder Alex Hormozi verbunden und geben sich nie als diese Personen aus.

| Skill | Was er macht |
| --- | --- |
| **wolf-of-wall-street** | Spickzettel fürs Verkaufsgespräch und Übungs-Rollenspiel mit Einwänden. Verkauft ehrlich: keine erfundenen Fristen, keine falschen Versprechen. |
| **alex-hormozi** | Klare Empfehlung zu deinem Preis mit Rechnung, ein neues Angebot mit Garantie und Boni, und die Sätze, mit denen du es sagst. |
| **berater-bauen** | Sammelt öffentliche Quellen zu einer Person, verdichtet ihre Prinzipien und schreibt dir daraus einen eigenen Skill. |

## Installation

### Claude-App (Web, Desktop)

Am schnellsten: den Link in einen neuen Chat einfügen und Claude bitten, die Skills zu installieren:

```
https://github.com/Ultra-Smashed/berater-skills

Installier diese Skills für mich.
```

Oder von Hand, je Skill:

1. Die ZIP-Datei herunterladen (nicht entpacken): [`wolf-of-wall-street.zip`](https://github.com/Ultra-Smashed/berater-skills/raw/main/wolf-of-wall-street.zip), [`alex-hormozi.zip`](https://github.com/Ultra-Smashed/berater-skills/raw/main/alex-hormozi.zip), [`berater-bauen.zip`](https://github.com/Ultra-Smashed/berater-skills/raw/main/berater-bauen.zip).
2. In Claude unter **Settings → Capabilities** den Schalter **Code execution and file creation** einschalten. In der neueren Ansicht heißt er **Create and edit files**.
3. **Customize → Skills** öffnen, auf **+** klicken, dann **Create skill → Upload a skill** und die ZIP-Datei wählen.

Als Plugin: **Customize → Plugins**, bei den persönlichen Plugins auf **+**, dann **Add from a repository** und `Ultra-Smashed/berater-skills` eintragen.

### Claude Code

```
/plugin marketplace add Ultra-Smashed/berater-skills
/plugin install berater@berater
```

Oder die Ordner kopieren:

```bash
git clone https://github.com/Ultra-Smashed/berater-skills.git
cp -r berater-skills/skills/* ~/.claude/skills/
```

## So nutzt du sie

- „Morgen 10 Uhr Erstgespräch mit einer Zahnarztpraxis, Social-Media-Paket für 1.800 € im Monat. Was sage ich?“
- „Soll ich mein Coaching von 1.500 € auf 2.500 € erhöhen? Ich bin bis März ausgebucht.“
- „Bau mir einen Berater nach dem Vorbild von [Person] für [Zweck].“

Anleitung mit Beispielen: [thanisch.co/wissen/guides/berater-skills-claude](https://thanisch.co/wissen/guides/berater-skills-claude)

## Lizenz

MIT. Die Namen Jordan Belfort, „The Wolf of Wall Street“ und Alex Hormozi gehören ihren jeweiligen Inhabern und werden nur zur Beschreibung verwendet.
