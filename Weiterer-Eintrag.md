Neuer Eintrag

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

Test mit Mermaid
```mermaid
  graph TD;
      A-->B;
      A-->C;
      B-->D;
      C-->D;
```

und noch weil es so schön ist eine TODO-Liste:

- [ ] TODO1
- [ ] TODO2
