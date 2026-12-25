# Häufige Fragen

Alle Code-Beispiele beziehen sich auf die Datei [`thesis_main.tex`](./thesis_main.tex), wenn nichts anderes angegeben ist.
Mit "Präambel" ist der Bereich vor `\begin{document}` gemeint.

Deine Frage ist nicht dabei? Stelle sie in den [Discussions](https://github.com/andygrunwald/FOM-LaTeX-Template/discussions/categories/q-a).

1. [Wie öffne ich die Vorlage in TeXstudio?](#wie-öffne-ich-die-vorlage-in-texstudio)
1. [Wie passe ich das Titelblatt für eine Seminar- oder Hausarbeit an?](#wie-passe-ich-das-titelblatt-für-eine-seminar--oder-hausarbeit-an)
1. [Wie füge ich ein Abstract ein?](#wie-füge-ich-ein-abstract-ein)
1. [Wie füge ich eine Fußzeile hinzu?](#wie-füge-ich-eine-fußzeile-hinzu)
1. [Wie ändere ich die Schriftgröße der Überschriften?](#wie-ändere-ich-die-schriftgröße-der-überschriften)
1. [Wie nummeriere ich Abbildungen pro Kapitel?](#wie-nummeriere-ich-abbildungen-pro-kapitel)
1. [Wie erstelle ich ein Formelverzeichnis?](#wie-erstelle-ich-ein-formelverzeichnis)
1. [Wie setze ich eine Quelle an eine Bildüberschrift?](#wie-setze-ich-eine-quelle-an-eine-bildüberschrift)
1. [Wie verweise ich in einer Fußnote auf den Anhang?](#wie-verweise-ich-in-einer-fußnote-auf-den-anhang)
1. [Warum steht im Literaturverzeichnis "o. O." statt des Ortes?](#warum-steht-im-literaturverzeichnis-o-o-statt-des-ortes)
1. [Wie bekomme ich gleichmäßige Abstände im Literaturverzeichnis?](#wie-bekomme-ich-gleichmäßige-abstände-im-literaturverzeichnis)
1. [Wofür ist das Feld `usera` in der bib-Datei?](#wofür-ist-das-feld-usera-in-der-bib-datei)
1. [Wie entferne ich "[Online]. Available:" beim IEEE-Stil?](#wie-entferne-ich-online-available-beim-ieee-stil)

## Wie öffne ich die Vorlage in TeXstudio?

1. Lade die Vorlage als [ZIP-Archiv](https://github.com/andygrunwald/FOM-LaTeX-Template/archive/master.zip) herunter und entpacke sie. Git oder ein Fork ist dafür nicht nötig.
2. Öffne die Datei `thesis_main.tex` in TeXstudio.
3. Wähle in den Einstellungen unter *Erzeugen* als Standardcompiler **LuaLaTeX** und als Standard-Bibliographieprogramm **Biber**.
4. Kompiliere das Dokument. Damit alle Verzeichnisse stimmen, ist diese Reihenfolge nötig: LuaLaTeX, Biber, LuaLaTeX, LuaLaTeX.

Deine Angaben trägst du in [`skripte/meta.tex`](./skripte/meta.tex) ein, den Text schreibst du in den Dateien im Ordner [`kapitel`](./kapitel).

## Wie passe ich das Titelblatt für eine Seminar- oder Hausarbeit an?

Trage in [`skripte/meta.tex`](./skripte/meta.tex) bei `\myThesisArt` zum Beispiel "Seminararbeit" ein und setze `\myLehrveranstaltung`.

Ersetze danach in [`kapitel/titelseite.tex`](./kapitel/titelseite.tex) diesen Block:

```latex
\langde{zur Erlangung des Grades eines}\langen{to obtain the degree of}\\
\vspace{0.5cm}
\begin{Large}{\myAkademischerGrad}\end{Large}\\
```

durch:

```latex
\textbf{im Rahmen der Lehrveranstaltung}\\
\textbf{\myLehrveranstaltung}\\
```

`\myStudiengang` bleibt stehen.

## Wie füge ich ein Abstract ein?

Füge den Text vor `\tableofcontents` ein. Durch den Stern bei `\section*` erscheint das Abstract nicht im Inhaltsverzeichnis:

```latex
\section*{Abstract}
Hier steht die Kurzfassung.
\newpage
```

## Wie füge ich eine Fußzeile hinzu?

Ergänze diese Zeilen in der Präambel hinter `\pagestyle{fancy}` und `\fancyhf{}`:

```latex
\fancyfoot[L]{\myAutor}
\fancyfoot[R]{\myTitel}
\renewcommand{\footrulewidth}{0.4pt} % Linie über der Fußzeile
```

Wird der Platz knapp, vergrößere den unteren Rand beim Paket `geometry`, zum Beispiel auf `bottom=3cm`.

## Wie ändere ich die Schriftgröße der Überschriften?

In der Präambel, hier mit 14pt für die oberste Ebene:

```latex
\setkomafont{section}{\normalfont\sffamily\bfseries\fontsize{14pt}{17pt}\selectfont}
```

Für die weiteren Ebenen funktionieren `subsection` und `subsubsection` genauso.

## Wie nummeriere ich Abbildungen pro Kapitel?

Mit diesen Zeilen in der Präambel wird aus "Abbildung 5" zum Beispiel "Abbildung 3.1":

```latex
\counterwithin{figure}{section}
\counterwithin{table}{section}
```

## Wie erstelle ich ein Formelverzeichnis?

In der Präambel:

```latex
\DeclareNewTOC[name=Formel,listname={Formelverzeichnis}]{equ}
\BeforeStartingTOC[equ]{\renewcommand*\autodot{:}}
\newcommand{\formeltitel}[1]{\addcontentsline{equ}{equ}{\protect\numberline{\theequation}#1}}
```

An der Stelle, an der das Verzeichnis erscheinen soll, zum Beispiel hinter `\listoftables`:

```latex
\newpage
\listofequs
```

Im Text steht der Titel direkt hinter der Formel:

```latex
\begin{equation}
  E = m c^2
\end{equation}
\formeltitel{Energie und Masse}
```

## Wie setze ich eine Quelle an eine Bildüberschrift?

Ein `\footcite` direkt in `\caption` landet auch im Abbildungsverzeichnis, und die Fußnote rutscht unter das Bild.
Gib deshalb den Titel für das Verzeichnis in eckigen Klammern an und setze die Quelle hinter die Abbildung:

```latex
\begin{figure}[H]
    \centering
    \includegraphics[width=0.8\textwidth]{meinBild}
    \caption[Titel des Bildes]{Titel des Bildes\footnotemark}
    \label{fig:meinBild}
\end{figure}
\footcitetext[Vgl.][S. 86]{Beckert.2012}
```

## Wie verweise ich in einer Fußnote auf den Anhang?

Der Anhang ist keine Quelle, deshalb funktioniert `\autocite` hier nicht.
Gib dem Abschnitt im Anhang ein `\label` und verweise darauf:

```latex
\footnote{Siehe \ref{Beispielanhang}, S. \pageref{Beispielanhang}.}
```

Das Ergebnis ist zum Beispiel "Siehe Anhang 1, S. 14."

## Warum steht im Literaturverzeichnis "o. O." statt des Ortes?

Die Vorlage liest den Ort aus dem Feld `location`. Mendeley exportiert ihn als `city`.
Benenne das Feld in der bib-Datei um:

```bibtex
location = {Berlin},
```

## Wie bekomme ich gleichmäßige Abstände im Literaturverzeichnis?

Der größere Abstand zwischen zwei Anfangsbuchstaben ist gewollt.
Wenn du nach jedem Eintrag einen Abstand möchtest, ergänze in der Präambel:

```latex
\setlength\bibitemsep{\baselineskip}
```

## Wofür ist das Feld `usera` in der bib-Datei?

`usera` enthält das Stichwort, das der FOM-Leitfaden von 2018 zwischen Autor und Jahr verlangt:

```bibtex
usera = {Mobile Lösungen},
```

In der Fußnote steht dann "Vgl. Beckert, A., Beckert, S., Escherich, B., *Mobile Lösungen*, 2012, S. 1."
Fehlt `usera`, verwendet die Vorlage beim Zitationsstil `fom_2018` das Feld `shorttitle`.
In Mendeley trägst du das Stichwort deshalb einfach bei *Short Title* ein. Einträge vom Typ *Web Page* erscheinen automatisch unter den Internetquellen.

## Wie entferne ich "[Online]. Available:" beim IEEE-Stil?

Der IEEE-Stil gibt damit die URL einer Quelle aus.
Für Bücher und Artikel schaltest du das ab, indem du bei den IEEE-Optionen unter `style=ieee,` diese Zeile ergänzt:

```latex
url=false,
```

Bei Quellen vom Typ `@online` bleibt die URL erhalten.
