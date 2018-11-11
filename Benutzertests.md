# Benutzertests

In den Benutzertests sollte festgestellt werden, inwiefern der erstellte [Prototyp](https://github.com/riesendaniel/myFinanceTracker/tree/master/doc/mockup) und die dahinterstehenden Umsetzungsideen den Anforderungen der Benutzenden entsprechen.

Die Benutzertests sind mit [diesem Foto](https://github.com/riesendaniel/myFinanceTracker/blob/master/doc/mockup/20180923_UI_test.jpg) und dem [Issue Benutzertest](https://github.com/riesendaniel/myFinanceTracker/issues/8) dokumentiert.

## Prototyptest 1
**allgemein**
- Das Logo soll als Link zur Home-Seite dienen.     
> Wird mit dem [Issue 56](https://github.com/riesendaniel/myFinanceTracker/issues/56) umgesetzt.

**Registration**
- [mobile] Alle Input-Felder auf einer Seite belassen und ggf. den Benutzernamen weglassen.
> Wird beim Erstellen des [Moduls User](https://github.com/riesendaniel/myFinanceTracker/issues/28) berücksichtigt.

**Menü**
- Den Link zur Übersicht an oberster Stelle führen.
> Wurde bei der Umsetzung bereits berücksichtigt.
- Kann der Link zu den Einstellungen entfernt werden?
> Es sind bei der Umsetzung keine Einstellungen vorgesehen.

**Filter**
- [mobile] Die Filter-Felder müssen optional sein (d.h. kein Input bedeutet kein Filter).
> Das ist so vorgesehen.
- Für den Betrag soll auch die Variante "zwischen" angeboten werden.
> Aktuell wird auf den Betragsfilter verzichtet.
- Filter werden mit "AND" kombiniert.
> Das ist so vorgesehen.

**Einkommen**
- Bis jetzt ist nur ein Einkommen (Lohn) vorgesehen. Ggf. könnte dies erweitert werden, um das Erfassen mehrerer Einkommen zu erlauben.
> Innerhalb dieses Projekts wird nur ein Einkommen berücksichtigt.
- Wie werden einmalige Einkommen erfasst?
> Im Moment ist das nur als negative Ausgabe möglich. Es sind keine Anpassungen vorgesehen.

**Übersicht**
- [Desktop] Kein Link "weitere Ausgaben", da jeweils die Karte angeklickt werden kann.
> Auf Links wird verzichtet.
- Verfügbares Restbudget
> Wurde bereits umgesetzt
- Vergleiche der Ausgaben vergangener Monate (pro Kategorie)
> Wird nicht berücksichtigt.

## Prototyptest 2
**Budget**
- Es ist nicht ganz klar was die Beträge innerhalb der Kategorie sollen, am besten mit Beschriftungen ergänzen.
> Ist bereits so umgesetzt.
- Hauptkategorie hinzufügen sollte ein Button sein, oder anderst dargestellt werden, so ist es nicht ganz klar.
> Ist bereits so umgesetzt.

**Dashboard**
- Sind die Diagramme auf dem Mobile lesbar? Inklusive Beschriftungen und Legende, war auf dem Mockup schwierig zu erkennen.
> Das Mockup bildet nicht das definitive Design und Schrift ab.

**Ausgaben**
- Es sollte viel einfacher sein eine neue Ausgabe zu erfassen, mit wenigen klickts. Vielleicht direkt über der Liste (vielleicht Tagesdatum / Meist genutzte Kategorie vorabgefüllt)
> Wird im [Issue 42](https://github.com/riesendaniel/myFinanceTracker/issues/42) berücksichtigt.
- [Mobile] Neue Ausgabe erfassen auf einem Screen, ohne detail button. Abbrechen button fehlt.
> Wird im [Issue 42](https://github.com/riesendaniel/myFinanceTracker/issues/42) berücksichtigt.

**Allgemein**
- Mehrere Personen ermöglichen. Wenn mehrere Personen in einen Haushalt leben.
> Ist nicht vorgesehen.

**Registrierung**
- [Mobile] Ist kompliziert über 2 Seiten, es sind nicht viel Felder, daher kann man dies auf einer Seite darstellen.
> Wird beim Erstellen des [Moduls User](https://github.com/riesendaniel/myFinanceTracker/issues/28) berücksichtigt.

**Lohn**
- AHV Abzug - Prozentzahl noch anzeigen, einfach damit es vollständig ist.
> Ist bereits so umgesetzt.

