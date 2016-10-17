# git-commands ist als kleine Merkhilfe für nützliche GIT-Befehle gedacht!

>git config --global user.name "frank barthold"

>git config --global user.email "frankbarthold@mail.com"

>git init

Repositorie ohne WorkTreee
>git init --bare 

>git add index.html

>git commit -m "Erste Version" index.html

Git erlaubt die Untersuchung eines einzelnen Commits - ohne weitere Argumente ist das der aktuellste:
>git show

## Aliase einrichten
>git config --global alias.st status
>git config --global alias.ci commit
>git config --global alias.br branch
>git config --global alias.co checkout
>git config --global alias.df diff
>git config --global alias.he help
>git config --global alias.cl clone

## Farbe einstellen
>git config --global color.ui auto

## Zeichensätze einstellen
>git config i18n.commitEncoding ISO-8859-1

## Automatische Fehlerkorrektur
Bei Vertippern wird angewiesen das Kommando nach Möglichkeit nach einer Sekunde zu korrigieren und auszuführen
>git config --global help.autocorrect 10

## Git grep
Die Grep-Implementation von Git unterstützt alle gängigen Flags,die auch in GNU Grep vorhanden sind. Allerdings ist ein Aufruf git grep in der Regel um eine Größenordnun schneller, da Git durch die Objektdatenank sowie das Multithread-Desing des Kommandos wesentliche Performance-Vorteile hat.
>git grep border-color -- '*.css'

### Alternativer Alias im Stile von ack
git config alias.ack '!git -c color.grep.filename="green bold" -c color.grep.match="black yellow" -c color.linenumber="yellow bold" grep -n --break --heading --color=always --untracked

## Optionen für Git-Log
>git log --oneline   
>git log --short  
>git log --medium  
>git log --full  
>git log --fuller
>git log --email
>git log --format

## Suchoptionen für Git-Log
>git log --since='yesterday'
>git log --author='Frank Barthol' --since='yesterday'

## Plumbing Kommando ls-tree
Es entspricht einem ls -l, nur eben in der Objektdatebank von git
>git ls-tree --abbrev=7

## Branches visualisieren
>gitk --all
>git


## Git .Ignore
Git bietet verschiedenen Ebene, um Dateien zu ignorieren:

* benutzerspezifische Einstellung (z.B. für vom Editor erzeugte Backup-dateien)
* repositorspezifische Einstellung
* repositorspezifische Einstellung, die mit eingecheckt wird

### Definieren, wo die benutzerspezifische Einstellung liegt
>git config --global core.excludesfile ~/.gitignore

### Repositorspezifische Einstellungen liegen unter
./git/info/exclude

### Nachträgliches Ignorieren
Da Dateien, die nachträglich ignoriert werden bereits getrackt werden,
müssen diese mit rm aus dem _Index_ entfernt werden.

Bsp: Datei soll nur aus dem Index, aber nicht von der Festplatte gelöscht werden
>git rm --cached irrelevant.pdf

### Git add für ignorierte Dateien
Git weigert sich ohne die Option _-f_ ignorierte Dateien zu tracken
>git add -f irrelevant.pdf

### Nicht getrackte Dateien (ignorierte, unbekannte) löschen
>git clean

Vorab prüfen, welche Dateien gelöscht würden
>git clean --dry-run (kurz: -n)

Aus Sicherheitsgründen weigert git clean etwas zu löschen ohne die Option --force bzw. -f
>git clean --force (kurz: -f)

Standardmäßig löscht git nur _unbekannte Dateien_ (keine Verzeichnisse, und nicht was auf der ignore-Liste steht.

Nur ignorierte Dateien löschen (großes X)
>git clean -fX

Ignorierte und unbekannte Dateien löschen (kleines x)
>git clean -fx

Wenn auch Verezichnisse gelöscht werden sollen -d
>git clean -fd

Löschen von Dateien und Verzeichnissen, die ignoriert oder unbekannt -fdx
>git clean -fdx


### Git Ignore-Syntax

* Leerzeilen haben keinen Effekt und können zur Strukturierung verwendet werden
* Kommentarzeilen, die mit # beginnen, haben keinen Effekt
* Ausdrücke, die mit ! beginnen werden als Negation gewertet
* Ausdrücke, die mit / enden, werden als Vzs gewertet, d.h. _man/_ ignoriert Verzeichnisse mit dem Namen _man_, aber nicht gleichnamige Dateien oder Symlinks
* Ausdrücke, die **kein /** enthalten, werden als Shell-Glob für das aktuelle und alle Untervzsse gewertet. Der Ausdruck *.zip im Root-Vzs des git-projektes erfasst alle zip-Dateien in allen Unterverzeichnissen
* Der Ausdruck ** umfasst null oder mehr Dateien und Vzsse.
t/\*\*/\*.txt erfasst sowohl t/data/set1/store.txt als auch t/README.txt
* Ansonsten wird das Muster als Shell-Glob gewertet, d.h. das Muster doc/*.html erfasst doc/index.html, aber nicht doc/html/index.html
* Ausdrücke die mit / beginnen, sind an den Pfad gebunden. Der Ausdruck /*.txt erfasst /README.txt, aber nicht /doku/README.txt