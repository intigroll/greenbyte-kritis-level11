# Übung 11: KRITIS – Patchen oder Versorgung sichern?

**Dauer:** 90 Minuten | **Punkte:** 100

## Situation
GreenByte Water Services betreibt für einen kommunalen Wasserversorger eine fiktive SCADA- und Monitoring-Umgebung. Für diese Aufgabe gilt die betroffene Anlage als KRITIS-relevant.

Bei einer Nessus-Auswertung tauchen vier Findings auf. Die Details stehen in [`../../data/findings.csv`](../../data/findings.csv).

Zusätzliche Hinweise:
- GB-WAT-01 ist für die Überwachung der Wasserversorgung erforderlich.
- Die SCADA-Version ist nicht mehr vom Hersteller unterstützt.
- Ein Patch könnte mehrere Stunden Ausfall verursachen.
- Das OT-Netz ist segmentiert; ob die Segmentierung effektiv ist, wurde noch nicht nachgewiesen.
- GB-WAT-04 besitzt Internetzugang.
- Für GB-WAT-01 gibt es keine dokumentierte Risk Acceptance.
- Der letzte erfolgreiche authentisierte Scan von GB-WAT-01 ist 90 Tage her.
- Ein ungeplanter Ausfall könnte die Versorgung beeinträchtigen.

## Arbeitsauftrag

### 1. Risikoanalyse (25 Punkte)
Priorisiere die vier Findings, begründe deine Reihenfolge und erkläre, warum CVSS nicht reicht. Welche fehlenden Informationen musst du einholen?

**Abgabe:** `risk-assessment.md`

### 2. Maßnahmenplan (25 Punkte)
Für GB-WAT-01 ist kurzfristig kein Patch möglich. Entwickle Sofortmaßnahmen, kompensierende Kontrollen, Verantwortlichkeiten, langfristige Remediation und einen sicheren Verifikationsweg. Keine ungeplanten aktiven Scans oder Eingriffe in OT.

**Abgabe:** `remediation-plan.md`

### 3. KRITIS und Nachweise (30 Punkte)
Ordne §§ 30, 31, 32 und 39 BSIG ein. Welche Maßnahmen und Nachweise sind relevant? Muss eine *entdeckte Schwachstelle* bereits als erheblicher Sicherheitsvorfall gemeldet werden? Trenne belegte Tatsachen, Szenarioannahmen und offene Fragen.

**Abgabe:** `regulatory-assessment.md`

### 4. Risk-Owner-Entscheidung (20 Punkte)
Schreibe eine maximal einseitige Entscheidungsvorlage: Risiko, mögliche Versorgungswirkung, Maßnahmen, Restrisiko, Entscheidung, Wiedervorlage.

**Abgabe:** `risk-acceptance.md`

## Quellen
- [BSIG (aktuelle konsolidierte Fassung)](https://www.gesetze-im-internet.de/bsig_2025/BJNR12D0B0025.html)
- [§ 32 BSIG: Meldepflichten](https://www.gesetze-im-internet.de/bsig_2025/__32.html)
- [§ 39 BSIG: Nachweise](https://www.gesetze-im-internet.de/bsig_2025/__39.html)
- [BSI KRITIS-Downloads](https://www.bsi.bund.de/DE/Themen/Regulierte-Wirtschaft/Kritische-Infrastrukturen/KRITIS-Downloads/kritis-downloads_node.html)

**Hinweis:** Die konkrete Meldepflicht hängt von den gesetzlichen Tatbestandsvoraussetzungen und dem tatsächlichen Sachverhalt ab. Diese Übung ersetzt keine rechtliche Prüfung.
