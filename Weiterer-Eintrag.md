Neuer Eintrag

Wie man Tabellen erstellt: https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-tables

Escape-Zeichen ist der Backslash \\, manchmal auch der Backtick \`.

[![Beispielbild](Testbild.png)](Testbild.png "Mein Titel")

[![Beispielbild im Unterverzeichnis](Bilder/TestBild2.png)](Bilder/TestBild2.png "nix")

![Alternativer Text](Bilder/TestBild2.png "Hinweis zum Bild")

Eintrag per Referenz:

![Alternativer Text][Mein Bild]

![Alternativer Text][Mein Bild]


[Mein Bild]: Bilder/TestBild2.png "Hinweis zum Bild per Referenz"

Unicode Character verwenden: &#9658; (Pfeil nach rechts), wird geschrieben als `&#9658;`.

Daneben kann man auch spezielle Zeichen verwenden, wie z. B. :+1:, welches mittels `:+1:` geschrieben wird. Diese speziellen Zeichen werden allerdings in der Vorschau im VSCode nicht umgesetzt! Eine umfassende Liste der möglichen Kürzel gibt es hier: https://gist.github.com/rxaviers/7360908.

Dann gibts natürlich noch SVG:

![Ein alternativer Text zum McEasy Logo und Schriftzug](Bilder/McEasy_und_easy_innovative_software_Schriftzug_Vektoren_2_-_perfekt_-_Kopie.svg "SVG-McEasy Bild")

Zum schnellen Editieren von SVG-Grafiken gibt es diesen Onlineeditor: https://editor.method.ac/, oder wenn per Code direkt was probiert werden soll: https://editsvgcode.com/.
Generelle Infos: https://developer.mozilla.org/en-US/docs/Web/SVG
ein paar Tutorials gibts es hier: https://webplatform.github.io/docs/svg/tutorials/

![Ein alternativer Text zum McEasy Logo und Schriftzug animiert](Bilder/McEasy_und_easy_innovative_software_Schriftzug_Vektoren_2_-_perfekt_-_Kopie-Animiert.svg "SVG-McEasy Bild animiert")


Verschiedene Hinweise, leider nur in Englisch:
```
> [!NOTE]
> Useful information that users should know, even when skimming content.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.
```
> [!NOTE]
> Useful information that users should know, even when skimming content.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.

Links innerhalb eines Dokuments, Umlaute beachten!

```
# Einheitlich für alle Aufträge
...
Link: [einheitliche für alle Aufträge](#einheitlich-f%C3%BCr-alle-auftr%C3%A4ge)
```
ergibt: [einheitliche für alle Aufträge](#einheitlich-f%C3%BCr-alle-auftr%C3%A4ge)

Dabei müssen Leerzeichen durch ein Minus (-) ersetzt werden, Umlaute entsprechend nach Internetkonventionen verwendet werden und alles klein geschrieben sein! Hier ein Beispiel wie ein komplexeres Dokument aussieht: https://github.com/livingsocial/api-design/blob/master/README.md

weitere Infos, siehe: https://stackoverflow.com/questions/27981247/github-markdown-same-page-link


```
In Wikis werden Fußnoten nicht unterstützt!! Schade...

Man kann auch mit Fußnoten arbeiten[^1]. Und damit alles belegen[^2]!

[^1]: Quelle 1:
[^2]: Quelle 2:

```

Test mit Mermaid
```mermaid
  graph TD;
      A-->B;
      A-->C;
      B-->D;
      C-->D;
```

oder wie wärs mit einer Mindmap:
```mermaid
mindmap
  root((mindmap))
    Origins
      Long history
      ::icon(fa fa-book)
      Popularisation
        British popular psychology author Tony Buzan
    Research
      On effectiveness<br/>and features
      On Automatic creation
        Uses
            Creative techniques
            Strategic planning
            Argument mapping
    Tools
      Pen and paper
      Mermaid
```

```mermaid
  graph LR
    a[Win OS SMB Converter]
    b[Win XP SMBv1]
    c[ ]-- SMBv3 -->a
    a-- SMBv1 -->b
```

Mermaid Version ausgeben:
```mermaid
  info
```

und noch weil es so schön ist eine TODO-Liste:

- [ ] TODO1
- [ ] TODO2

Spezielle Zeichen:

Zeichen|Unicode|Link
--|--|--
🟢||https://emojipedia.org/large-green-circle/
🟩||https://emojipedia.org/large-green-square/
✅||https://emojipedia.org/check-mark-button/
🍎||https://emojipedia.org/red-apple/
🔴||https://emojipedia.org/large-red-circle/
🟥||https://emojipedia.org/large-red-square/
🔺||https://emojipedia.org/red-triangle-pointed-up/
🔻||https://emojipedia.org/red-triangle-pointed-down/
🔽||https://emojipedia.org/downwards-button/
🔼||https://emojipedia.org/upwards-button/
🔵||https://emojipedia.org/large-blue-circle/
🔹||https://emojipedia.org/small-blue-diamond/
🔷||https://emojipedia.org/large-blue-diamond/
🟦||https://emojipedia.org/large-blue-square/

Liste kann noch mit den Farben yellow, orange, brown und white ergänzt werden.

Liste nach Formen
🟩🟥🟧🟨🟫🟦⬜⬛🟪
🟢🔴🔵

🦷 https://emojipedia.org/de/zahn/
👩‍⚕️ https://emojipedia.org/de/%C3%A4rztin/
👨‍⚕️ https://emojipedia.org/de/arzt/
🪥 https://emojipedia.org/de/zahnb%C3%BCrste/

Einzeln: 🏳️⬛⬜🟥
Kombiniert: 🏳️‍⬛‍⬜‍🟥


Logos für verschiedene OSes und Programme
Zeichen|Code
--|--
[![p_win]](#-) Windows | `[![p_win]](#-)`
[![p_mac]](#-) Mac | `[![p_mac]](#-)`
[![p_wd]](#-) Word | `[![p_wd]](#-)`
[![p_xl]](#-) Excel | `[![p_xl]](#-)`
[![p_ol]](#-) Outlook | `[![p_ol]](#-)`
[![p_tb]](#-) Thunderbird | `[![p_tb]](#-)`
damit obiges funktioniert benötigt es passende Zuordnungen!
Für p_win sieht das z. B. so aus <Code>`[p_win`]: ./resources/WindowsLogo.svg 'Windows'</Code>
außerdem müssen die passenden svg-Dateien im resources-Unterverzeichnis vorhanden sein!

Wichtig: Fügt man weitere Grafiken hinzu muss bei SVG Height immer auf 18 gesetzt werden, damit die passende Größe rauskommt! Das Thunderbird ist jetzt nicht ganz perfekt aber für den Anfang ok. Hier wird nochmal einiges erklärt: https://github.com/sancarn/awesome-vba/issues/16.

<!-- Linker -->
[p_win]: ./resources/WindowsLogo.svg 'Windows'
[p_mac]: ./resources/AppleLogo.svg 'Mac'
[p_wd]: ./resources/WordLogo.svg 'Word'
[p_xl]: ./resources/ExcelLogo.svg 'Excel'
[p_ol]: ./resources/OutlookLogo.svg 'Outlook'
[p_tb]: ./resources/ThunderbirdLogo.svg 'Thunderbird'