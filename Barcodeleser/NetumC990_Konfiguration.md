# Konfiguration des Netum C990 Barcodelesers

## Reset des Barcodelesers durchführen

![C990 Reset](Bilder/Barcodeleser/Netum/C990/C990-Init-1.svg "SVG-C990 Reset")
&nbsp;

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

### Enter Setup
![C990 EnterSetup](Bilder/Barcodeleser/Netum/C990/C990-Enter-Setup.svg "SVG-C990 Enter-Setup")
&nbsp;

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

### Werkseinstellungen
![C990 FactoryDefault](Bilder/Barcodeleser/Netum/C990/C990-Factory-Default.svg "SVG-C990 Factory Default")
&nbsp;

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

### Serielle Schnittstelle aktivieren
![C990 SerialPort](Bilder/Barcodeleser/Netum/C990/C990-SerialPort-Mode.svg "SVG-C990 SerialPort")
&nbsp;

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

### Baudrate 19200 einstellen
![C990 Baudrate](Bilder/Barcodeleser/Netum/C990/C990-Baudrate-19200.svg "SVG-C990 Baudrate 19200")
&nbsp;

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

### Zeilenende-Zeichen CR setzen
![C990 TerminateCharacter](Bilder/Barcodeleser/Netum/C990/C990-TerminateCharacter-CR.svg "SVG-C990 Terminate Character CR")
&nbsp;

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

### Deutsche Tastatur aktivieren
![C990 DeutscheTastatur](Bilder/Barcodeleser/Netum/C990/C990-Deutsche-Tastatur.svg "SVG-C990 Deutsche-Tastatur")
&nbsp;

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

### AIM aktivieren
![C990 AIMAktivieren](Bilder/Barcodeleser/Netum/C990/C990-AIM-aktivieren.svg "SVG-C990 AIM aktivieren")
&nbsp;

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

### Setup verlassen
![C990 ExitSetup](Bilder/Barcodeleser/Netum/C990/C990-Exit-Setup.svg "SVG-C990 Exit-Setup")
&nbsp;

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

### zusätzliche deutsche Tastatur aktivieren
![C990 GerTastatur](Bilder/Barcodeleser/Netum/C990/C990-Deutsche-Tastatur-Direkt.svg "SVG-C990 deutsche Tastatur")
&nbsp;

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

Notepad öffnen
[Notepad öffnen](file:///c:/windows/notepad.exe)

### Zum Testen der korrekten Tastatureinstellung:
![C990 easyDatamatrixTest](Bilder/Barcodeleser/Netum/C990/EasyTest-Datamatrix-Umlaute.svg "SVG-Easy Datamatrix Umlaute Test")
&nbsp;

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

### USB-VCOM aktivieren
![C990 USBVCOM](Bilder/Barcodeleser/Netum/C990/C990-USB-COM-Port-Emulation.svg "SVG-C990 USB VCom aktivieren")
&nbsp;

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 


### Inventory Mode aktivieren
![C990 InventoryMode](Bilder/Barcodeleser/Netum/C990/C990-Storage-Inventory-Mode.svg "SVG-C990 Inventory Mode aktivieren")
&nbsp;

&nbsp; 

&nbsp; 
> Hinweis: Wenn der Inventory Mode aktiv ist und der Barcodescanner vom USB-Kabel abgezogen wird, blinkt die LED um den Scanknopf grün, wenn der Scanner aktiv ist. Nach zwei oder drei Minuten geht der Scanner in den Stromsparmodus. Dann bleibt die LED aus. Durch druck auf den Scanknopf wird der Scanner wieder aktiviert.

![C990 Scantaste LED grün blinken](Bilder/Barcodeleser/Netum/C990/C990-ScanTaste-LED-gruen-blinken.svg "SVG-C990 Scantaste LED grün blinken")

```SVG
<svg width="170" height="195" xmlns="http://www.w3.org/2000/svg">
 <g id="C990-Barcodescanner-Taste">
  <title>C990-Barcodescanner-Taste</title>
  <rect fill="#000000" stroke="#000" x="0" y="0" width="170" height="195" id="Hintergrund"/>
  <rect fill="#274472" x="80" y="29" width="10" height="20" id="BluetoothLED" rx="6" stroke="#000">
<!--
    <animate
      attributeName="fill"
      values="#0000ff;#5784b2"
      keyTimes="0;0.7"
      dur=".4s"
      calcMode="discrete"
      repeatCount="indefinite" />
-->
  </rect>
    <rect fill="#5784b2" x="38" y="69" width="95" height="100" id="LED" rx="25" stroke="#000">
      <animate
        attributeName="fill"
        values="#00ff00;#5784b2"
        keyTimes="0;0.2"
        dur="2.5s"
        calcMode="discrete"
        repeatCount="indefinite" />
  </rect>
  <rect fill="#000000" x="48" y="79" width="75" height="80" id="Taste" rx="20" stroke="#000"/>
 </g>

</svg>
```

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 

&nbsp; 


## Erstellung der obigen Barcodes

```Powershell
.\zint.exe -o C990-Init-1.svg --barcode=20 -d '%#IFSNO$B'
.\zint.exe -o C990-Enter-Setup.svg --barcode=71 -d '%+$.$'
.\zint.exe -o C990-Factory-Default.svg --barcode=71 -d '%++%'
.\zint.exe -o C990-SerialPort-Mode.svg --barcode=71 -d 'OP01'
.\zint.exe -o C990-Baudrate-19200.svg --barcode=71 -d 'BR02'
.\zint.exe -o C990-Baudrate-115200.svg --barcode=71 -d 'BR05'
.\zint.exe -o C990-TerminateCharacter-CR.svg --barcode=71 -d 'TC03'
.\zint.exe -o C990-Exit-Setup.svg --barcode=71 -d '%$$%'
.\zint.exe -o C990-Deutsche-Tastatur.svg --barcode=71 -d 'KM05'
.\zint.exe -o C990-Storage-Normal-Mode.svg --barcode=20 -d '%#NORMD'
.\zint.exe -o C990-Storage-Inventory-Mode.svg --barcode=20 -d '%#INVMD'
.\zint.exe -o C990-Storage-Transfer-Memory.svg --barcode=20 -d '%#TXMEM'
.\zint.exe -o C990-Storage-Total-Count.svg --barcode=20 -d '%#+TCNT'
.\zint.exe -o C990-Deutsche-Tastatur-Direkt.svg --barcode=20 -d '$LAN#GE'
.\zint.exe -o C990-AIM-aktivieren.svg --barcode=71 -d '$D1'
.\zint.exe -o C990-AIM-deaktivieren.svg --barcode=71 -d '$D0'
.\zint.exe -o C990-TerminateCharacter-CR-LF.svg --barcode=71 -d 'TC02'
.\zint.exe -o C990-USB-COM-Port-Emulation.svg --barcode=20 -d '%#IFSNO$3'
.\zint.exe -o C990-USB-HID-Keyboard.svg --barcode=20 -d '%#IFSNO$2'
.\zint.exe -o C990-SoftwareVersion.svg --barcode=20 -d '$SW#VER'
.\zint.exe -o C990-interneSoftwareInfo.svg --barcode=71 -d '%+RdCID+%'
.\zint.exe -o C990-Internen-Status-ausgeben.svg --barcode=20 -d '%#IFSNO$5'
.\zint.exe -o C990-Power-Off.svg --barcode=20 -d '$POWER#OFF'
.\zint.exe -o C990-Sleep-Mode-Disable.svg --barcode=20 -d '$RF#ST00'
.\zint.exe -o C990-Sleep-Mode-3Min.svg --barcode=20 -d '$RF#ST06' # 01=30 Sekunden, hier: 3Min.
.\zint.exe -o C990-Module-IdleTime-Disable.svg --barcode=20 -d '%#IFSNO$:' # muss vor einem Sleep-Mode Barcode gescannt werden
.\zint.exe -o C990-Volume-Mute.svg --barcode=20 -d '$BUZZ#0'
.\zint.exe -o C990-Volume-High.svg --barcode=20 -d '$BUZZ#1'
.\zint.exe -o C990-Volume-Low.svg --barcode=20 -d '$BUZZ#'  # wirklich?!?!?

# Test Barcodes:
.\zint.exe -o EasyTest-Datamatrix-Umlaute.svg --barcode=71 -d 'Easy#'
.\zint.exe -o HIBC-Ivoclar-Primary-Sample.svg --barcode=98 -d 'DVIV572812AN1'
.\zint.exe -o HIBC-Ivoclar-Secondary-Sample.svg --barcode=98 -d '$$3210830XL2389L'
# spezielle Barcodes:
# DLP-Storno zur Stornierung des vorhergehenden Barcodes
.\zint.exe -o easy-DLP-Storno.svg --barcode=71 -d '.2Y'
#
# Beispielbarcodes aus Dokumentation:
.\zint.exe -o Barcode-Beispiel-Strichcode-easy.svg --barcode=20 -d 'EASY'
.\zint.exe -o Barcode-Beispiel-Strichcode-easy.svg -t
.\zint.exe -o Barcode-Beispiel-Datamatrix-easy.svg --barcode=71 -d 'EASY'
.\zint.exe -o Barcode-Beispiel-QR-Code-easy.svg --barcode=58 -d 'EASY'
.\zint.exe -o Barcode-Beispiel-CodablockF-easy.svg --barcode=74 -d 'EASY'
.\zint.exe -o Barcode-Beispiel-CodablockF-2-easy.svg --barcode=74 -d 'EASYEASYEASYEASYEASY'

```

