# Probleme mit Virenscanner

## Bitdefender

### Bitdefender Total Security 2020

Bitdefender mag leider Powershell nicht und sieht fast jede Powershellaktion als Bedrohung und entfernt die Skripte.

Demzufolge muss bei Bitdefender Total Security 2020 easy.PS1 und Powershell bei den Ausnahmen hinterlegt werden. Dazu geht man auf Schutz (link Seite), dann bei erweiterte Gefahrenabwehr auf Einstellungen, dort kann man nun die Ausnahmen für c:\temp\easy.PS1 und C:\Windows\System32\WindowsPowershell\1.0\powershell.exe definieren.

## Norton

### Norton 360 Protection

Bei Problemen im Netz auf Netzlaufwerken beim Erzeugen der PDF-Dateien, wenn KZBVEXP.EXE mit Fehler 75 aussteigt muss der Dataprotect ausgeschaltet werden, oder wenn möglich eine Ausnahme auf das Netzlaufwerk gesetzt werden. Wahrscheinlich ein Norton Bug.

```
...
06.02.2021 18:49:07>   Anlagen festlegen
06.02.2021 18:49:07>     Dateien umbenennen: 1
06.02.2021 18:49:07>     Kopieren von: C:\delacdx\Export\PDF\Delapro.PDF => C:\delacdx\Export\PDF\Rechnung - 040-2013-08037 - .PDF
```

Die LOG-Datei bei KZBVExp /DEBUG steigt einfach bei der Kopieren-Zeile mit der Fehlermeldung 75 aus.