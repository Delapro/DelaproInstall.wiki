# Probleme mit Virenscanner

## Bitdefender

### Bitdefender Total Security 2020

Bitdefender mag leider Powershell nicht uns sieht fast jede Powershellaktion als Bedrohung und entfernt die Skripte.

Demzufolge muss bei Bitdefender Total Security 2020 easy.PS1 und Powershell bei den Ausnahmen hinterlegt werden. Dazu geht man auf Schutz (link Seite), dann bei erweiterte Gefahrenabwehr auf Einstellungen, dort kann man nun die Ausnahmen für c:\temp\easy.PS1 und C:\Windows\System32\WindowsPowershell\1.0\powershell.exe definieren.

