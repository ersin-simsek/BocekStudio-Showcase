[English](README.md) | [Türkçe](README.tr.md) | [Deutsch](README.de.md)

# BocekStudio

Bei der Erstellung von Lernvideos für ein türkisches Prüfungsvorbereitungsprojekt auf Instagram habe ich verschiedene Programme zum Schneiden von Videos, zur Bildverbesserung und zur Erstellung von Untertiteln verwendet.

Ich wollte diese Aufgaben in einer Anwendung zusammenführen und meinen Arbeitsablauf vereinfachen. So entstand BocekStudio, eine Windows-Desktopanwendung zur Videobearbeitung, Bildverbesserung, automatischen Untertitelerstellung und Verarbeitung mehrerer Videos.

![BocekStudio-Warteschlange mit einem synthetischen Testclip](screenshots/studio.jpg)

*Screenshot aus v2.1.1 mit einem synthetischen Testclip. [Bildvergleich nebeneinander](screenshots/comparison.jpg)*

## So funktioniert es

1. Clips in die Warteschlange aufnehmen und Schnittbereich, Ausgabeformat und Bildverbesserung wählen.
2. Ein Einzelbild oder einen kurzen Ausschnitt ansehen, die erzeugten Untertitel prüfen und bei Bedarf anpassen.
3. Die Warteschlange verarbeiten und die exportierten Videos und Untertiteldateien kontrollieren.

## Funktionen

- Mehrere Clips in eine Warteschlange aufnehmen, Schnittbereiche festlegen und Einzelbilder nebeneinander vergleichen.
- Standard-Skalierung oder optionale GPU-gestützte Bildverbesserung mit Real-ESRGAN.
- Untertitelentwürfe durch lokale türkische Spracherkennung; nach der Prüfung Export als SRT oder ASS.
- Bearbeitete Videos als MP4 exportieren und die gesamte Warteschlange in einem Durchlauf verarbeiten.

## Technologien

**C# · WinForms · JavaScript (Node.js) · FFmpeg / FFprobe · Real-ESRGAN · whisper.cpp**

Die WinForms-Oberfläche verwaltet Warteschlange und Prüfansichten. Eine JavaScript-Schicht koordiniert Medienanalyse, Bildverbesserung, Untertitel und Export über diese Werkzeuge.

## Mein Beitrag und Projektstatus

Ich habe die Anforderungen und Designentscheidungen festgelegt, bei der Entwicklung KI-gestützte Werkzeuge genutzt und die Anwendung getestet und verbessert. Zu meinem Beitrag gehörten Produktanforderungen, Designentscheidungen, Tests und die iterative Weiterentwicklung; bei der Umsetzung wurde OpenAI Codex eingesetzt.

Dieses Repository ist nur eine öffentliche Projektvorstellung. Quellcode und Installationspakete der Anwendung sind privat; hier steht nichts zum Herunterladen bereit.
