# Scrambly

Ihre Stellensuche in der Schweiz, gemeinsam mit Claude. Dieses Plugin gibt Claude Zugang zu offenen Stellen von den Websites der Arbeitgeber und zeigt ihm, wie es Sie Schritt für Schritt unterstützt: vom ersten Überlegen bis zum Vorstellungsgespräch.

*[English version below](#english)*

## Womit Scrambly hilft

Erzählen Sie einfach, worum es geht. Claude wählt den passenden Ablauf selbst.

| Sie möchten … | Zum Beispiel | Skill |
| --- | --- | --- |
| herausfinden, was Sie mitbringen | «Ich brauche einen neuen Job. Wo fange ich an?» | `profil-klaeren` |
| passende Stellen finden | «Ich suche eine Stelle als Köchin in der Region Bern, 60 %.» | `stellen-finden` |
| ein Inserat verstehen | «Erklär mir dieses Inserat. Was macht man da genau?» | `stelle-verstehen` |
| wissen, ob Sie passen | «Erfülle ich die Anforderungen für diese Stelle?» | `passung-pruefen` |
| sich bewerben | «Hilf mir beim Motivationsschreiben für diese Stelle.» | `bewerbung-vorbereiten` |
| sicher ins Gespräch gehen | «Ich habe morgen ein Vorstellungsgespräch. Übe mit mir.» | `gespraech-ueben` |
| einen Arbeitgeber anschauen | «Ich möchte bei der Post arbeiten. Suchen sie jemanden wie mich?» | `arbeitgeber-kennenlernen` |
| etwas Neues beginnen | «Ich will nicht mehr im Verkauf arbeiten. Was könnte ich sonst machen?» | `neue-richtung` |
| das Richtige lernen | «Welche Weiterbildung lohnt sich für mich als Buchhalter?» | `weiterkommen` |
| etwas anderes wissen | «Was kann Scrambly, und wie viele Abfragen habe ich noch?» | `scrambly-fragen` |

## Einrichten

1. Fügen Sie das Plugin «Scrambly» in Claude unter «Plugins» hinzu.
2. Öffnen Sie die Seite des Plugins und verbinden Sie unter «Konnektoren» Scrambly. Beim ersten Mal erstellen Sie dabei mit Ihrer E-Mail-Adresse ein kostenloses Konto.
3. Stellen Sie Ihre erste Frage. Fragt Claude, ob es auf Scrambly zugreifen darf, stimmen Sie zu.

Haben Sie den Konnektor Scrambly schon verbunden, verwendet das Plugin dieselbe Adresse und dasselbe Konto.

Das Konto ist kostenlos und enthält 500 Abfragen pro Tag. Eine Frage braucht meistens drei bis zehn davon.

## Was Sie wissen sollten

- Scrambly verschickt keine Bewerbungen. Sie entscheiden, was Sie abschicken, und tun es selbst.
- Scrambly sagt Ihnen, was für Sie spricht und was offen ist. Eine Prognose zu Ihren Chancen gibt es nicht.
- Löhne kennt Scrambly nur, wenn sie im Inserat stehen.
- Es sind nicht alle Stellen der Schweiz enthalten. Massgebend ist immer das Original, deshalb ist jede Stelle verlinkt.

## Welche Daten übertragen werden

Das Plugin besteht aus Anleitungen in Textform (den Skills) und der Verbindung zu einem einzigen Server: [js.mcp.scrambl.org](https://js.mcp.scrambl.org), betrieben von der Scrambl. AG. Es führt keine Programme auf Ihrem Gerät aus und sendet nichts an andere Dienste.

- **An Scrambl. gehen** die Abfragen, die Claude für Sie stellt, also Beruf, Fähigkeiten, Ausbildung, Sprachen, Ort, Pensum oder Firma, und die Angaben Ihres Kontos bei der Anmeldung.
- **Nicht übertragen werden** Ihr Gespräch mit Claude, Ihr Lebenslauf und Ihre Bewerbungen. Die Skills weisen Claude an, keine Namen und keine Angaben zu Gesundheit oder Familie in Abfragen zu schreiben.
- **Ihr Profil** speichert Scrambly nicht. Für den Vergleich mit einer Stelle schickt Claude die nötigen Angaben jedes Mal neu.
- **Feedback ist freiwillig.** Claude zeigt Ihnen zuerst den genauen Text und sendet ihn erst, wenn Sie zustimmen.

Wie Scrambl. mit Ihren Daten umgeht, steht in der [Datenschutzerklärung](https://www.scrambl.org/datenschutz.php) im Abschnitt «KI-Services». Für die Nutzung gelten die [AGB der KI-Services](https://scrambl.org/skills-intelligence/agb-ki-services.pdf).

## Hilfe

Ihr Konto, die Anleitungen und Antworten auf häufige Fragen finden Sie auf der [Seite von Scrambly](https://scrambl.org/scrambly/). Für alles andere schreiben Sie an [support@scrambl.org](mailto:support@scrambl.org).

Arbeiten Sie im HR oder in der Rekrutierung? Dafür gibt es ein eigenes Angebot, [Scrambl. Skills Intelligence](https://scrambl.org/skills-intelligence/).

---

## English

Your job search in Switzerland, together with Claude. The plugin connects Claude to open positions taken from employers' own websites and adds ten skills that guide you from your first thoughts to the interview.

The skills are written in German because the plugin is made for the Swiss market. Claude answers in the language you write in.

**What you can ask**

- "I need a new job. Where do I start?" (`profil-klaeren`)
- "I am looking for a job as a cook around Bern, 60%." (`stellen-finden`)
- "Explain this job ad to me." (`stelle-verstehen`)
- "Do I meet the requirements for this job?" (`passung-pruefen`)
- "Help me write my application for this job." (`bewerbung-vorbereiten`)
- "I have an interview tomorrow. Practise with me." (`gespraech-ueben`)
- "I would like to work for Swiss Post. Are they looking for someone like me?" (`arbeitgeber-kennenlernen`)
- "I want to leave retail. What else could I do?" (`neue-richtung`)
- "Which training is worth it for me as an accountant?" (`weiterkommen`)
- "What can Scrambly do?" (`scrambly-fragen`)

**Setup.** In Claude, add the plugin "Scrambly" under "Plugins". Then open its page and connect Scrambly under "Connectors". You create a free account with your email address the first time. It includes 500 queries per day.

**Data the plugin sends.** The plugin consists of written instructions and a connection to one server, [js.mcp.scrambl.org](https://js.mcp.scrambl.org), run by Scrambl. AG. It runs no programs on your device and contacts no other service. Scrambl. receives the queries Claude makes for you (such as occupation, skills, education, languages, place or company) and your account details when you sign in. Your conversation, your CV and your applications are not sent, and your profile is not stored. Feedback is optional and only sent after you have seen the exact text and agreed. See the [privacy policy](https://www.scrambl.org/datenschutz.php).

**Support.** [support@scrambl.org](mailto:support@scrambl.org)

## Lizenz

Der Inhalt dieses Repositorys steht unter der [MIT-Lizenz](LICENSE). Sie gilt für das Plugin und nicht für die Daten und Dienste von Scrambl. The MIT licence covers this plugin, not the data and services of Scrambl.
