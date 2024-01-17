Delapro kann auf einem Mac installiert werden, allerdings wird dazu eine virtuelle Maschine benötigt.

> Durch die neuen M-Prozessoren funktioniert die Einrichtung mittels VirtualBox nicht mehr! Eine mögliche Alternative ist: https://mac.getutm.app/

Hier wird die Einrichtung am Beispiel von VirtualBox beschrieben.

# VirtualBox herunterladen

https://virtualbox.org

# Oracle Treiber zulassen

Im Terminal 

```Shell
sudo spctl --master-disable
```

ausführen und Systemeinstellungen->Sicherheit öffnen. Im Register Allgemein sollten bei "Apps-Download erlauben von" sollte ein dritter Punkt Überall/Anywhere auftauchen. Ansonsten Mac neu starten, bzw. Systemeinstellungen einmal zwangsbeenden.

[Weitere Beschreibung zum Problem](https://medium.com/@DMeechan/fixing-the-installation-failed-virtualbox-error-on-mac-high-sierra-7c421362b5b5)

# VirtualBox installieren

Wenn diese Überall-Einstellung aktiv ist, dann kann man mit der Installation von Virtualbox beginnen.

Bei weiteren Problemen mit der Installation hier schauen: https://forums.virtualbox.org/viewforum.php?f=8

# Die Änderung für die Oracle-Treiberinstallation wieder rückgängig machen

Im Terminal 

```Shell
sudo spctl --master-enable
```

ausführen und Systemeinstellungen->Sicherheit öffnen. Im Register Allgemein sollten bei "Apps-Download erlauben von" nur noch zwei Punkte auftauchen.

# Windows 10 oder 11 ISO herunterladen

[Windows 10 ISO herunterladen](https://www.microsoft.com/de-de/software-download/windows10ISO)
[Windows 11 ISO herunterladen](https://www.microsoft.com/de-de/software-download/windows11)

# Virtuelle Maschine in VirtualBox anlegen

In VirtualBox legt man ganz normal eine virtuelle Maschine an. Man sollte mind. 3072MB Speicher und mind. 2 Prozessoren zuordnen. Die Festplatte sollte bei normalen Gegebenheiten 100GB groß sein. Es muss dann obige Windows 10 ISO noch zugeordnet werden. Netzwerk sollte von NAT auf Bridged gestellt werden, damit die IP-Adressen vom lokalen Router kommen und Kommunikation mit lokalen Druckern usw. möglich wird.

# Starten der VM und Einrichtung von Windows 10

Die VM startet man und richtet dann Windows 10 Pro ein. Als Benutzer sollter ein lokaler Benutzer angelegt werden. Ist die VM komplett eingerichtet, spielt man die Windows 10 Updates ein. Sinnvoll ist evtl. noch den Namen des Windows 10 Rechner in einen sinnvollen Namen umzuändern.

# Sonstiges

Bei Big Sur benötigt man mindestens Version 6.1.16 von VirtualBox. Die 3D-Unterstützung sollte deaktiviert werden, wegen unnötigen Abstürzen.

# Tastatur

Das @-Zeichen von der Mac-Tastatur aus, bekommt man mittels der rechten ALT-Taste (Option) und Q.

# Bei Netzwerkproblemen Paketmitschnitt aktivieren
Als normaler Nutzer im Terminal ohne Rootrechte, die VMs auflisten

```Shell
VBoxManage list vms
```

dann Paketmitschnitt bei betreffender VM aktivieren

```Shell
VBoxManage modifyvm <VM-Name> --nictrace1 on --nictracefile /Users/<Benutzer>/VMCapture.pcap
VirtualBoxVM -startcm <VM-Name>
```

Mitschneiden wieder ausschalten

```Shell
VBoxManage modifyvm <VM-Name> --nictrace1 off
```
