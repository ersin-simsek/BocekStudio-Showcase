[English](README.md) | [Türkçe](README.tr.md) | [Deutsch](README.de.md)

# BocekStudio

## Projektüberblick

BocekStudio ist eine Windows-Desktopanwendung zur Vorbereitung von Lernvideos. Sie verbindet Schnitt, Bildverbesserung, Untertitelprüfung und Stapelexport in einem Ablauf.

## Projekthintergrund

BocekStudio entstand mit dem Ziel, die Videoproduktion für mein Bildungsprojekt KPSS Böcek auf Instagram zu vereinfachen.

Bei der regelmäßigen Erstellung von Lernvideos fallen wiederkehrende Aufgaben an, beispielsweise Videoschnitt, Verbesserung der Bildqualität, Erstellung von Untertiteln und Export in geeignete Formate.

Statt mehrere separate Programme zu verwenden, wollte ich die benötigten Funktionen in einer einzigen Desktop-Anwendung zusammenführen.

BocekStudio kombiniert Videoverarbeitung, optionale GPU-gestützte Bildverbesserung, automatische Untertitel und Stapelverarbeitung. Das Projekt zeigt, wie ich Technologie und KI-gestützte Entwicklungswerkzeuge zur Lösung konkreter Anforderungen meines eigenen Arbeitsablaufs einsetze.

## Hauptfunktionen

- Mehrere Clips in die Warteschlange aufnehmen, Schnittbereiche festlegen und kurze Ausschnitte oder Einzelbilder vergleichen.
- Standard-Skalierung oder optionale GPU-gestützte Bildverbesserung mit Real-ESRGAN verwenden.
- Untertitelentwürfe mit lokaler türkischer Spracherkennung erstellen, prüfen und als SRT oder ASS exportieren.
- Bearbeitete Videos als MP4 exportieren und die Warteschlange stapelweise verarbeiten.

## Screenshots

Bildschirmaufnahmen aus v2.1.1 mit einem synthetischen Testclip.

![Warteschlange mit synthetischem Testclip](screenshots/studio.jpg)

[Direkter Bildvergleich mit synthetischem Testmuster](screenshots/comparison.jpg)

## Typischer Ablauf

1. Clips in die Warteschlange aufnehmen und Schnittbereich, Ausgabeformat und Bildverbesserung wählen.
2. Ein Einzelbild oder einen kurzen Ausschnitt prüfen und bei Bedarf die erzeugten Untertitel durchsehen.
3. Die Warteschlange verarbeiten und die exportierten Videos und Untertitel prüfen.

## Technologien

- C# und WinForms für die Windows-Desktopoberfläche.
- JavaScript unter Node.js zur Koordination der Medienverarbeitung.
- FFmpeg und FFprobe zur Medienanalyse, zum Schneiden, Skalieren, Rendern von Untertiteln und Kodieren.
- Real-ESRGAN mit Vulkan für optionale GPU-gestützte Bildverbesserung. whisper.cpp für lokale Spracherkennung.

## Architekturüberblick

Die WinForms-Oberfläche verwaltet die Warteschlange und die Prüfoberflächen. Eine JavaScript-Verarbeitungsschicht koordiniert mithilfe spezialisierter Werkzeuge die Medienanalyse, Bildverbesserung, Untertitel und den Export.

## Meine Beiträge

Meine Beiträge umfassen die Produktkonzeption, Anforderungsdefinition, Designentscheidungen, Abnahmetests und iterative Verbesserungen. Bei der Softwareimplementierung wurde OpenAI Codex eingesetzt.

## Projektstatus

Diese Portfolio-Dokumentation enthält Informationen zum Projekt und synthetische Beispiele. Quellcode und Installationspakete der Anwendung sind privat.
