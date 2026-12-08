# Musterlösung – nur für Trainer

> Beispiel einer vertretbaren Lösung, keine einzig zulässige Reihenfolge. **Nicht vor Bearbeitung freigeben.**

## 1. Risikoanalyse
- **K-004** kann wegen Internetzugang und RCE zuerst kommen. Aber „Internetzugang“ belegt noch keine eingehende Erreichbarkeit: Firewallpfade und Exponierung prüfen.
- **K-001** ist wegen SCADA-Funktion und möglicher Versorgungswirkung ebenfalls sofort zu behandeln; ein ungetesteter Patch kann selbst Verfügbarkeit gefährden.
- **K-002/K-003** nach tatsächlicher Ausnutzbarkeit, Privilegien, Zugriffswegen und Betriebsrelevanz einordnen.
- Vor endgültiger Priorisierung: Scan-Evidenz, betroffene Versionen, reale Erreichbarkeit, bekannte Exploits, Netzfluss, Backups, Redundanz, Betriebsfenster, Herstellerfreigaben und Business Impact prüfen.

## 2. Maßnahmen
- Sofort: gemeinsame OT-/Security-Triage, Zugangspfade und Segmentierung prüfen, administrative Zugänge einschränken, Monitoring verstärken, sichere Wiederanlaufplanung abstimmen.
- Kein unkoordinierter aktiver Scan oder Patch in produktiver OT.
- Hersteller/Ersatzlösung und Wartungsfenster mit Betrieb abstimmen; vorab Testumgebung, Backups, Rollback und Notfallverfahren validieren.
- Risk Owner dokumentiert befristete Risikoentscheidung; Security prüft Kontrollen; OT Operations verantwortet freigegebene Umsetzung.
- Verifikation: versions-/konfigurationsbasierter Nachweis und risikoabgestimmter Retest, dokumentierte Freigabe durch Betrieb.

## 3. Rechtliche Einordnung
- §§ 30/31 BSIG: risikoorientierte technische und organisatorische Sicherheitsmaßnahmen sowie besondere Anforderungen an Betreiber kritischer Anlagen prüfen.
- § 39 BSIG: auditierbare Nachweise, Sicherheitsmängel und gegebenenfalls Mängelbeseitigungspläne relevant.
- § 32 BSIG: Eine Schwachstelle ist **nicht automatisch** ein erheblicher Sicherheitsvorfall. Bei Anzeichen eines Vorfalls ist dessen Erheblichkeit unverzüglich zu prüfen; falls meldepflichtig, gelten die gesetzlichen Meldezeitpunkte und Inhalte.
- Dokumentieren: Scan-/Validierungsevidenz, Business Impact, Entscheidungen, Maßnahmen, Freigaben, Kontrollen, Retest, Ausnahmen und Reviewtermine.

## 4. Entscheidungsvorlage
„K-001: Kritische RCE auf SCADA-Server, Betroffenheit noch technisch zu bestätigen. Ungeplanter Patch könnte Überwachung beeinträchtigen. Vorschlag: kontrollierte Zugangsbeschränkung und Monitoring sofort, Hersteller- und OT-Freigabe für Test/Patchplanung binnen definierter interner Frist. Restrisiko bis nach erfolgreichem Retest offen. Befristete Risikoentscheidung durch benannten Risk Owner erforderlich; Wiedervorlage nach 7 Tagen oder bei neuen Exploit-/Incident-Indikatoren.“

## Häufige Fehler
- CVSS mit Geschäftsauswirkung gleichsetzen.
- Segmentierung als nachgewiesenen Schutz behandeln.
- „Patch unavailable“ als unbegrenzte Ausnahme werten.
- Vulnerability-Fund ohne Prüfung automatisch als meldepflichtigen Incident melden.
- Einen erfolgreichen Nessus-Scan ohne OT-Freigabe erzwingen.
