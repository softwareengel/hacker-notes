---
title: Ein Docker-Stolperstein vor dem ersten Request
tags:
  - security
  - KI
  - Agent
  - Diy
date: 2026-12-23
toc: true
toc_sticky: true
---


# Ein Docker-Stolperstein vor dem ersten Request

  

## Ein Erfahrungsbericht über einen vorbereitenden ARTEX-Test von softwareengel.de

  

**Kurzfassung:** Wir wollten die eigene Website in einer kontrollierten Docker-Umgebung prüfen. Noch bevor daraus ein belastbarer Web-Sicherheitstest werden konnte, blockierten zwei Dinge den Ablauf: Für die Task-Sandbox war kein ausgehender Netzwerkzugriff freigegeben, und der Runner konnte eine Capture-CA-Datei im gemounteten Datenbereich nicht mit den erwarteten Rechten anlegen. Wir haben den Runner neu gestartet, den Schreib- und Rechtepfad geprüft und den Test nicht als erfolgreiches Assessment ausgegeben.

  

> **Wichtig:** Dieser Bericht dokumentiert einen Infrastruktur- und Ablauf-Test. Er enthält kein abgeschlossenes Sicherheitsaudit von softwareengel.de und bestätigt keine Schwachstellen auf der Website.

  

## Der Plan

  

Der Anlass war pragmatisch: ARTEX sollte in Docker gegen die eigene Website `www.softwareengel.de` vorbereitet werden. Ziel war, die Umgebung zu starten, die Task sauber anzulegen und zu prüfen, ob der isolierte Runner seine Arbeit unter den vorgesehenen Grenzen aufnehmen kann.

  

Das Setup bestand aus drei zentralen Diensten: der ARTEX-Anwendung, einem separaten Runner und PostgreSQL. Die Anwendung meldete sich gesund, der Runner war erreichbar und die Datenbank wurde als gesund erkannt. Auch der Isolation-Selbsttest der Anwendung war erfolgreich. Damit sah die Basis zunächst vielversprechend aus.

  

Allerdings warnte der Anwendungsstart zugleich, dass die globale Egress-Enforcement-Konfiguration ausgeschaltet war. Die leere Freigabe für diese konkrete Sandbox bedeutete zwar, dass deren Verbindungen abgelehnt werden sollten; sie ersetzt aber keine korrekt konfigurierte globale Egress-Absicherung. Vor einem neuen Lauf müssen beide Ebenen geprüft werden.

  

## Der erste Stopp war die richtige Reaktion

  

Nach dem Anlegen der Task meldete ARTEX, dass für den Task zwar eine Scope-Zeile existierte, daraus aber kein ausgehender Netzwerkzugriff freigegeben war. Die Sandbox sollte deshalb alle Verbindungen ablehnen. Das war kein Hindernis, das wir umgehen wollten: Ohne korrekt genehmigten Scope durfte die Task nicht auf das Ziel zugreifen.

  

Unabhängig davon meldete der Runner einen zweiten Fehler beim Schreiben der Capture-CA-Datei. Der Dateiinhalt ließ sich nicht mit den geforderten Dateirechten setzen; der Vorgang endete mit `operation not permitted`. Weil die Sandbox ausdrücklich erforderlich war, wechselte ARTEX nicht auf einen weniger isolierten lokalen Ersatz, sondern pausierte die Task.

  

Das war die entscheidende Sicherheitsgrenze in diesem Ablauf: Ein fehlender Sandbox-Zugriff führte zum Stopp und nicht zu einem stillen Fallback.

  

## Docker-Stack prüfen, nicht die Grenze lockern

  

Wir starteten den Compose-Stack neu. Dabei wurden der Dateninitialisierungsdienst, PostgreSQL, der Runner und die ARTEX-Anwendung neu erstellt. Anschließend prüften wir den Runner erneut:

  

- Der Runner meldete sich gesund und lauschte auf seinem internen Port.

- Die Anwendung meldete einen erfolgreichen Health-Check.

- Ein gezielter Schreib- und Rechte-Test im gemounteten Datenbereich war erfolgreich.

- Die temporäre Testdatei wurde danach wieder entfernt.

  

Damit war der konkrete Schreibpfad nach dem Neustart funktionsfähig. Die vorhandenen Protokolle reichen jedoch nicht aus, um die ursprüngliche Ursache zweifelsfrei auf eine bestimmte Mount-, Eigentümer- oder Initialisierungsregel zurückzuführen. Deshalb halten wir fest, was verifiziert wurde, statt eine nicht belegte Root Cause zu behaupten.

  

## Was die Screenshots zeigen – und was nicht

  

Die folgenden ARTEX-Aufnahmen zeigen die allgemeinen Aufgaben- und Protokollansichten der Anwendung. Sie stammen aus den vorhandenen Produkt-Demoaufnahmen und sind **keine Bildschirmfotos dieses softwareengel.de-Laufs**. Die Fallbelege für diesen Bericht sind die oben beschriebenen Compose- und Runner-Protokolle.

  


![](../_asset/2026-12-23-ARTEX-test-1798065024784.webp)
  

*Abbildung 1: Allgemeine ARTEX-Aufgabenansicht. Die angezeigten Beispieldaten sind Demo-Daten und nicht Teil dieses Tests.*

  

![](../_asset/2026-12-23-ARTEX-test-1798065066336.webp)
  

*Abbildung 2: Allgemeine ARTEX-Protokollansicht. Sie illustriert die Oberfläche, nicht die tatsächlichen Logs des Falls.*

  

## Kein belastbares Ergebnis über die Website

  

Die Task wurde angelegt und ein Worker nahm sie an. Der protokollierte Ablauf zeigt danach aber eine leere Egress-Freigabe und den Runner-Fehler, woraufhin die Task pausiert wurde. Der Docker-Stack wurde anschließend geprüft; ein vollständiger, nachvollziehbarer Webtest ist in den vorliegenden Logs nicht dokumentiert.

  

In einer später geöffneten Aufgabenansicht wurde die Task weiterhin als laufend angezeigt. Diese Anzeige stimmt nicht eindeutig mit dem zuvor protokollierten Pausieren überein. Den Status müssen wir vor einem weiteren Lauf mit den Runner-Logs abgleichen. Ohne die zugehörigen Einzelnachweise zu prüfen, sind angezeigte Finding-Zähler kein bestätigtes Ergebnis. Wir werten sie daher weder als verifizierte Schwachstellen noch als Entwarnung.

  

Die ehrliche Aussage lautet also: **Dieser Lauf hat die Docker-Ausführung und den Sicherheitsstopp sichtbar gemacht, aber keine belastbare Aussage zur Sicherheit von softwareengel.de geliefert.**

  

## Was wir aus dem Versuch mitnehmen

  

### 1. Isolation muss fehlschlagen dürfen

  

Eine vorgeschriebene Sandbox ist nur dann sinnvoll, wenn ihr Ausfall nicht durch einen unkontrollierten Fallback kaschiert wird. ARTEX pausierte, als der Runner nicht verfügbar war. Genau dieses Verhalten machte den Fehler sichtbar und begrenzte den Test.

  

### 2. Mount-Rechte sind Teil des Laufzeitvertrags

  

Ein Container kann gesund sein und trotzdem an einer konkreten Dateioperation scheitern. Für Dateien, die zur Laufzeit angelegt und mit restriktiven Rechten versehen werden, müssen Mount-Typ, Eigentümer, Benutzer-ID und Initialisierung zusammenpassen. Ein Health-Check allein beweist das nicht.

  

### 3. Netzwerkfreigabe und Anwendungsstatus sind getrennte Dinge

  

Ein erreichbarer Runner bedeutet nicht, dass die Task ausgehenden Netzwerkzugriff hat. Umgekehrt beweist ein gestarteter Task-Eintrag nicht, dass die Website tatsächlich untersucht wurde. Scope-Freigaben, Egress-Kontrollen und Task-Status müssen getrennt geprüft und dokumentiert werden.

  

### 4. Ein grüner Health-Check ist kein Abschlussbericht

  

Nach dem Neustart waren Anwendung, Datenbank und Runner gesund. Das belegt, dass die Dienste wieder verfügbar waren. Es belegt weder, dass die Assessment-Task vollständig durchlief, noch dass das Ziel geprüft wurde.

  

## Nächste Schritte vor einem neuen Lauf

  

Bevor wir einen weiteren Test starten, müssen wir den Task-Status im Dashboard mit den Runner-Logs abgleichen und sicherstellen, dass kein unerwarteter Lauf aktiv bleibt. Danach gehören eine ausdrücklich genehmigte Ziel-Scope, eine passende Egress-Konfiguration und ein erfolgreicher Sandbox-Probe-Run zu den Voraussetzungen. Erst wenn diese Punkte verifiziert sind, ist ein kontrollierter Website-Test sinnvoll.

  

Jede spätere Veröffentlichung von Findings sollte sich auf konkrete, nachvollziehbare Belege stützen und als eigener Assessment-Bericht kenntlich sein. Für diesen Docker-Versuch gibt es solche bestätigten Website-Findings nicht.

  

## Fazit

  

Der wichtigste Erfolg dieses Versuchs war kein spektakulärer Scan, sondern ein sichtbarer und kontrollierter Stopp. Docker zeigte uns, dass ein einzelner Rechtefehler die Runner-Ausführung verhindern kann. Die leere Egress-Freigabe zeigte zugleich, dass ein Task nicht einfach deshalb ins Netz darf, weil sein Ziel bekannt ist.

  

Ein sauber dokumentierter Nicht-Test ist wertvoller als ein übertriebener Erfolgsbericht. Für softwareengel.de bleibt die Sicherheitsbewertung offen, bis ein neuer Lauf vollständig, innerhalb des genehmigten Scopes und mit überprüfbaren Ergebnissen abgeschlossen ist.

## Screens
![](../_asset/2026-12-23-ARTEX-test-1798065123298.webp)

![](../_asset/2026-12-23-ARTEX-test-1798065131142.webp)

![](../_asset/2026-12-23-ARTEX-test-1798065135696.webp)

![](../_asset/2026-12-23-ARTEX-test-1798065141229.webp)

![](../_asset/2026-12-23-ARTEX-test-1798065150599.webp)


![](../_asset/2026-12-23-ARTEX-test-1798065157212.webp)

![](../_asset/2026-12-23-ARTEX-test-1798065162796.webp)
![](../_asset/2026-12-23-ARTEX-test-1798065168259.webp)


![](../_asset/2026-12-23-ARTEX-test-1798065173996.webp)

![](../_asset/2026-12-23-ARTEX-test-1798065177942.webp)

![](../_asset/2026-12-23-ARTEX-test-1798065183736.webp)

![](../_asset/2026-12-23-ARTEX-test-1798065187378.webp)

![](../_asset/2026-12-23-ARTEX-test-1798065224209.webp)

