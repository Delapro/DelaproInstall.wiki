# Konfiguration des Netum C990 Barcodelesers


![Ein alternativer Text zum McEasy Logo und Schriftzug](Bilder/McEasy_und_easy_innovative_software_Schriftzug_Vektoren_2_-_perfekt_-_Kopie.svg "SVG-McEasy Bild")


## Erstellung der obigen Barcodes

```Powershell
.\zint.exe -o C990-Init-1.svg --barcode=20 -d '%#IFSNO$B'
.\zint.exe -o C990-Enter-Setup.svg --barcode=71 -d '%+$.$'
.\zint.exe -o C990-Factory-Default.svg --barcode=71 -d '%++%'
.\zint.exe -o C990-SerialPort-Mode.svg --barcode=71 -d 'OP01'
.\zint.exe -o C990-Baudrate-19200.svg --barcode=71 -d 'BR02'
.\zint.exe -o C990-TerminateCharacter-CR.svg --barcode=71 -d 'TC03'
.\zint.exe -o C990-Exit-Setup.svg --barcode=71 -d '%$$%'
.\zint.exe -o C990-Deutsche-Tastatur.svg --barcode=71 -d 'KM05'
.\zint.exe -o C990-Storage-Normal-Mode.svg --barcode=20 -d '%#NORMD'
.\zint.exe -o C990-Storage-Inventory-Mode.svg --barcode=20 -d '%#INVMD'
.\zint.exe -o C990-Storage-Transfer-Memory.svg --barcode=20 -d '%#TXMEM'
.\zint.exe -o C990-Storage-Total-Count.svg --barcode=20 -d '%#+TCNT'
.\zint.exe -o C990-Deutsche-Tastatur-Direkt.svg --barcode=20 -d '$LAN#GE'
```

