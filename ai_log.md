# AI Usage Log

| Datum | Tool | Wofür | Was gut war | Was nicht funktioniert hat |
|---|---|---|---|---|
| 21.10.–19.12.2026 | Claude | Themenwahl, Konzeptfolien, Speaker Notes, Projektplan | Gute Struktur, Feedback zu Folien | Konnte keine echten Daten sammeln |
| 19.12.2026 | Claude | Code: Test der YouTube-Kanäle | Schnelle Prüfung, ob Kommentare erlaubt sind | Geschätzte Kanal-Handles teils falsch (Blick, 20 Minuten) → manuelle Korrektur über Kanalsuche; SRF hat Kommentare meist deaktiviert → Kanalauswahl angepasst |
| 19.12.2026 | Claude | Code: Themenzuordnung über Stichwörter | Einfache, nachvollziehbare Methode | Fehltreffer («ski» in «riskieren», Kassensturz-Tests als Sport) → Wortgrenzen (Regex) und manuelle Kontrolle |
| 25.12.2026 | Claude | Code: Abstimmungsdaten (opendata.swiss) und Zuordnung Videos ↔ Abstimmungen | Automatische Suche über alle Abstimmungssonntage | «Stichfrage» musste ausgeschlossen werden; RQ3 wird von wenigen Vorlagen dominiert |
| 25.12.2026 | Claude | Code: Kommentarsammlung, Weltwoche-Stichprobe, SQLite-Datenbank | Hinweis, dass Sortierung nach Relevanz die Likes verzerrt → Zufallsstichprobe | – |
| 25.12.2026 | Claude | Code: Spracherkennung und Toxizitäts-Modell (Hugging Face) | Modell lief ohne Anpassungen | Spracherkennung entfernte teils deutsche Kommentare (Mundart, Grossbuchstaben); Paket openpyxl fehlte; Laufzeit 76 Min. |
| 25.12.2026 | Claude | Code und Erklärung: EDA, negativ-binomiale Regression, Chi², ANOVA, k-means | Code lief fehlerfrei, gute Erklärung der IRR | Ergebnisse widerlegten unsere Hypothesen → Interpretation mussten wir selbst verstehen und prüfen |
| 25.12.2026 | Claude | Interpretationstexte (Markdown) für Notebook 06 und 07 | Hilfreich als Grundlage, IRR und Modellgüte verständlich erklärt | Texte mussten wir prüfen und selbst verstehen; Ausgaben teilweise noch auf Deutsch |
| 26.12.2026 | Claude | Vorschläge für die 128 strittigen Validierungs-Labels | Schnelle, begründete Vorschläge nach unserer Regel (inkl. Kennzeichnung grenzwertiger Fälle) | Erste Übereinstimmung zwischen uns nur κ = 0.23; Vorschläge gemeinsam geprüft und übernommen |
| 26.12.2026 | Claude | Code und Interpretation Notebook 08 (Validierung, Schwellenwert) | Precision/Recall/F1 und Schwellenwert-Kurve schnell umgesetzt | Modell unterschätzt Toxizität (Recall 0.37); Paket openpyxl fehlte erneut |
| 26.12.2026 | Claude | Markdown-Dokumentation in Notebook 01–05 und README | Einheitliche, vollständige Dokumentation (inkl. Integrationsbericht) | Texte mussten wir prüfen und an unser Verständnis anpassen |
| 26.12.2026 | Claude | Finale Präsentation (Folien, Speaker Notes, Anhang mit Nachweisen) | Struktur nach Vorgabe, Zahlen direkt aus den Notebooks übernommen | Inhalte und Zahlen mussten wir prüfen; Notizen zum freien Sprechen selbst anpassen |
| 26.12.2026 | Claude | Code Notebook 09: Kantonsresultate und Karten (Geodaten) | Kantonsgrenzen (GeoJSON) und Abstimmungsresultate schnell verknüpft; Schlüssel = BFS-Kantonsnummer | GeoJSON hat nur Kantonsnamen → Zuordnung zur BFS-Nummer nötig; Kommentare haben keinen Ort, darum nur Kontext zu RQ3 |

## Fazit (für die Folie «Reflection on AI usage»)

**Vorteile**
- Schneller Einstieg in neue Tools (YouTube API, SQLite, Hugging Face, statsmodels)
- Fertiger, lauffähiger Code spart viel Zeit
- Methodische Hinweise, die wir selbst übersehen hätten (Verzerrung durch Sortierung, geclusterte Standardfehler)

**Nachteile**
- KI kann Fakten falsch schätzen (z. B. Kanalnamen) → alles muss überprüft werden
- Ohne eigenes Verständnis kann man die Ergebnisse nicht erklären
- KI hat keinen Zugriff auf unsere Daten oder Systeme → Code musste lokal getestet und angepasst werden

**Was nicht funktioniert hat**
- Datensammlung durch die KI selbst (kein API-Zugriff)
- Automatische Erkennung von Schweizerdeutsch (Spracherkennung und Toxizitäts-Modell)
- KI-Vorschläge beim Labeln können das eigene Urteil beeinflussen → nur als Vorschlag genutzt und gemeinsam geprüft
