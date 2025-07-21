# Workflow
Das Projekt wird iterativ erarbeitet. Um eine reibungslose Zusammenarbeit zu ermöglichen wird mit Git als Versionsverwaltung verwendet. Gearbeitet wird nach dem SCRUM-Verfahren, das entsprechende KANBAN-Board ist unter folgendem Link zu finden: https://github.com/users/Scotty2404/projects/1/views/3
Gearbeitet wird ausschließlich auf den entsprechenden Branches. 

## Workflow
1. Konzeptionieren eines Features
2. Erstellen einer Story -> entsprechender Branch
3. Anlagen von Tasks 
4. Abarbeiten der Tasks 
5. PR stellen, prüfen und mergen

6. Nach jeder Iteration (2Wochen) gemeinsam Überblich über den Projektstand verschaffen:
Gibt es Bugs?
Können wir neue Features in das Backlog aufnehmen?
--> Anlegen entsprechender neuer Stories

# How-Toos
Hier sind How-Toos zur Arbeit mit Git und dem Workflow.

## Anlagen einer Userstorie
Wird sich auf ein Feature geeinigt, wird dazu eine entsprechende Userstory angelegt.
Format: US[NummerDerUS]-[sprechenderTitel]
oder im Fall eines Bugs: BUG[NummerDesBugs]-[sprechenderTitel]
Zu der User Story wird ein entsprechender Branch angelegt (immer von main abgehend), der Titel stimmt dabei mit dem der Userstory überein.
Userstories haben eine klare Definition of Done.

## Anlegen von Tasks
Zu jeder Userstory werden einzelne Tasks angelegt. Wird eine Task angefangen wird diese zu der bearbeitenden Person assigned und azf In Progress geschoben.
Ist die Task abgearbeitet kann sie auf Done geschoben werden und die Commits werden gepushed.
Commits werden nach folgendem Prinzip benannt:
FEAT[Scope]-[kurze Beschreibung]
FIX[Scope]-[kurze Beschreibung]

## PR Stellen
sind alle Tasks auf Done verschoben, kann ein PR gestellt werden. 
Der PR wird anschließend geprüft, müssen noch Änderungen vorgenommen werden, werden diese als Kommentare an dem Entsprechenden PR hinterlassen und können abgearbeitet werden.

