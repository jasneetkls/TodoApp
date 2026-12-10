# TodoApp - Aufgabenverwaltung mit neuem Layout - Szenario9
1. Was ist der Unterschied zwischen Working Directory, Staging Area und Repository?
Working Directory: Hier befinden sich die Dateien, an denen man gerade arbeitet.
Staging Area: Hier werden Änderungen mit git add für den nächsten Commit vorgemerkt.
Repository: Hier werden die Commits und verschiedenen Versionen des Projekts gespeichert.

2. Warum müssen Dateien vor einem Commit mit git add vorgemerkt werden?
Mit git add wählt man aus, welche Änderungen beim nächsten Commit gespeichert werden sollen. Dadurch kann man gezielt bestimmen, welche Dateien in einen Commit aufgenommen werden.

3. Welche Informationen werden in einem Commit gespeichert?
Ein Commit speichert den aktuellen Stand der vorgemerkten Dateien sowie die Commit-ID, den Autor, das Datum und die Uhrzeit, die Commit-Nachricht und einen Verweis auf den vorherigen Commit.

4.	Was zeigt git diff an?
git diff zeigt die noch nicht vorgemerkten Änderungen an.

5.	Worin unterscheiden sich git diff und git diff --staged?
git diff zeigt Änderungen im Working Directory, während git diff --staged die vorgemerkten Änderungen anzeigt.

6.	Warum sind aussagekräftige Commit-Nachrichten wichtig?
Damit man später nachvollziehen kann, welche Änderungen vorgenommen wurden und warum.

7.	Was ist der Unterschied zwischen git restore und git restore --staged?
git restore verwirft Änderungen im Working Directory, während git restore --staged Änderungen nur aus der Staging Area entfernt.

8.	Welche Änderungen gehen beim Wiederherstellen einer Datei verloren?
Nicht gespeicherte Änderungen seit dem letzten Commit gehen verloren.

9.	Warum verwendet man Branches?
Branches ermöglichen es, verschiedene Funktionen unabhängig voneinander zu entwickeln.

10.	Was passiert mit den Dateien beim Wechsel zwischen Branches?
Git passt die Dateien automatisch an den Stand des ausgewählten Branches an.

11.	Welche Vorteile bietet die Entwicklung neuer Funktionen in eigenen Branches?
Man kann unabhängig arbeiten, Änderungen testen und den Hauptbranch sauber halten.

12.	Was passiert bei einem Merge?
Änderungen aus einem Branch werden in einen anderen Branch übernommen.

13.	Was versteht man unter einem Fast-Forward-Merge?
Dabei wird der Zielbranch direkt auf den neuesten Commit des anderen Branches gesetzt, ohne einen zusätzlichen Merge-Commit zu erstellen.

14.	Warum kann ein Branch nach einem erfolgreichen Merge gelöscht werden?
Weil seine Änderungen bereits übernommen wurden und der Branch nicht mehr benötigt wird.

15.	Wann entsteht ein Merge-Konflikt?
Ein Merge-Konflikt entsteht, wenn Git widersprüchliche Änderungen nicht automatisch zusammenführen kann.

16.	Wie kennzeichnet Git widersprüchliche Änderungen?
Git markiert die betroffenen Stellen mit <<<<<<<, ======= und >>>>>>>.

17.	Wie kann ein Merge-Konflikt aufgelöst werden?
Man bearbeitet die betroffene Datei, entscheidet sich für die richtigen Änderungen, entfernt die Markierungen und führt anschließend git add aus.

18.	Wie funktioniert git revert?
git revert macht die Änderungen eines früheren Commits rückgängig.

19.	Warum wird beim Revert ein neuer Commit erzeugt?
Damit die Versionsgeschichte erhalten bleibt und die Rückgängigmachung dokumentiert wird.

20.	Was ist der Unterschied zwischen git revert und git reset?
git revert erstellt einen neuen Commit, während git reset den Branch auf einen früheren Commit zurücksetzt.

21.	Wozu dient git stash?
git stash speichert Änderungen vorübergehend, ohne einen Commit zu erstellen.

22.	Wann ist Stashing sinnvoll?
Wenn man eine Aufgabe unterbrechen und kurzfristig an etwas anderem arbeiten möchte.

23.	Was ist der Unterschied zwischen git stash apply und git stash pop?
git stash apply stellt Änderungen wieder her und behält sie im Stash, während git stash pop sie wiederherstellt und anschließend aus dem Stash entfernt.

24.	Was ist der Unterschied zwischen einem lokalen und einem Remote-Repository?
Ein lokales Repository befindet sich auf dem eigenen Computer, ein Remote-Repository auf einem Server.

25.	Worin unterscheiden sich git fetch und git pull?
git fetch lädt Änderungen herunter, ohne sie zu übernehmen, während git pull sie herunterlädt und direkt integriert.

26.	Was passiert bei git push?
git push lädt die lokalen Commits in das Remote-Repository hoch.

27.	Wie können mehrere Entwickler gleichzeitig an einem Projekt arbeiten?
Jeder Entwickler arbeitet in einem eigenen Branch und führt seine Änderungen später zusammen.

28.	Welche Aufgabe haben Pull Requests bzw. Merge Requests?
Sie ermöglichen es, Änderungen vor dem Zusammenführen zu überprüfen und zu besprechen.

29.	Warum sollte der Hauptbranch möglichst stabil bleiben?
Damit immer eine funktionierende Version des Projekts verfügbar ist.
