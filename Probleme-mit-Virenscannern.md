# Probleme mit Virenscanner

## Bitdefender

### Bitdefender Total Security 202x

Bitdefender mag leider Powershell nicht und sieht fast jede Powershellaktion als Bedrohung und entfernt die Skripte.

Demzufolge muss bei Bitdefender Total Security 2020 easy.PS1 und Powershell bei den Ausnahmen hinterlegt werden. Dazu geht man auf Schutz (link Seite), dann bei erweiterte Gefahrenabwehr auf Einstellungen, dort kann man nun die Ausnahmen für c:\temp\easy.PS1 und C:\Windows\System32\WindowsPowershell\1.0\powershell.exe definieren.

In 2024 bekommt man die Fehlermeldung
> Verdächtige Aktivität blockiert
> jetzt
>
> Funktion:
> Virenschutz
>
> PowerShell hat versucht, eine schädliche Ressource zu laden, die als Heur.BZC.ZFV.Boxter.1054.8E532EF0 erkannt wurde, und wurde blockiert. Ihr Gerät ist sicher.

Trotz definierter Ausnahmen funktioniert es nicht, Bitdefender muss abgestellt werden! Dazu Bitdefender öffnen, links Schutz anklicken, rechts bei Virus öffnen anklicken, oben im Register Erweitert anklicken und dann Bitdefender-Schild ausschalten. Danach kann man die Zeitspanne wählen, wie lange der Bitdefender ausgeschaltet sein soll.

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

Um die Menüs für die Einstellungen zur Definition der Ausschlüsse zu finden geht man einfach über das Suchsymbol und sucht nach Einstellungen. Bei den Einstellungen wählt man dann Antivirus und dann das Register "Scans und Risiken", dort wird man dann fündig:

![image](https://github.com/Delapro/DelaproInstall/assets/16536936/5ecc31de-b12e-467e-aae4-732b6fb2699d)
