# Widget Types and Configurations

## Common Widgets

### usertext
Shows a simple widget with a custom title and text
* widget: usertext - required
* title: optional
* text: optional

Example:
```JSON
{
     "widget": "usertext",
     "title": "Usertext",
     "text": "Ich bin ein user spezifischer Text"
}
```

## SonarQube

### sonar.qualitygate
* widget: sonar.qualitygate
* name: optional
* project: required

Example:
```JSON
{
	"widget": "sonar.qualitygate",
	"name": "Quality Gate Project 1",
	"project": "com:project1"
}
```

### sonar.metric
* widget: sonar.metric - required
* name - optional
* metric - required
* project - required
* unit - optional
* reverse - optional

Example:
```JSON
{
     "widget": "sonar.metric",
     "name": "Blocker",
     "metric": "blocker_violations",
     "project": "at.biac.offer:at.biac.offer.pom"
}
```

### sonar.issues
Tabelle mit den Entwickern, denen Sonar-Issues zugewiesen worden sind. Die Spalten enthalten die Anzahl der verschieden schweren Fehler. Wer mindestens ein MAJOR Issue hat, wir als rot markiert. Die Reihenfolge der Zeilen wird durch Gewichtung der Issues berechnet.

* widget: sonar.issues - required
* name - optional
* project - required

Example:
```JSON
{
     "widget": "sonar.issues",
     "name": "Issues",
     "project": "at.biac.offer:at.biac.offer.pom"
}
```

### sonar.newissues
Visualisierung der nicht zugewiesenen SonarQube Issues für ein bestimmtes Projekt in den letzten n Tagen.
Bei 0 wird es als grün angzeigt, bei nur MINOR oder INFO wird das widget dunkelgrün, sonst ist es rot. Beim Wert > 0 wird auch eine Liste der Files angezeigt, in der sich die Fehler befinden.

* widget: sonar.newissues - required
* name - optional
* project - required
* createdbefore - required: Anzahl der Tage, bevor die Issues erstellt wurden

Example:
```JSON
{
     "widget": "sonar.newissues",
     "name": "NewIssues",
     "project": "at.biac.offer:at.biac.offer.pom",
     "createdbefore": "7"
}
```

## Jenkins
### jenkins.job

* widget: jenkins.job - required
* name - optional
* job - required
* size - required: large/small

Example:
```JSON
{
     "widget": "jenkins.job",
     "name": "Trunk",
     "job": "Compile_Trunk",
     "size": "large"
}
```

### jenkins.testreport

* widget: jenkins.testreport - required
* name - optional
* job - required

Example:
```JSON
{
     "widget": "jenkins.testreport",
     "name": "Trunk",
     "job": "Compile_Trunk"
}
```

## JIRA
### jira.issue
Visualisierung der Anzahl von Jira-Issues für einen Filter. 

* widget: jira.issue - required
* name - optional
* filter - required: ID des Jira-Filters im System

Example:
```JSON
{
     "widget": "jira.issue",
     "name": "NEW unassigned",
     "filter": "15678"
}
```

### jira.issuecount
Tabelle für die Anzahl der Issues pro Assignee oder FixVersion für einen bestimmten Filter. Die Issues können nach assignee oder fixversion gruppiert werden.
(Da in JIRA kein group by Abfragen möglich sind, und die Reports mit dem REST API nicht zugriffbar sind, so besteht zur Zeit nicht die Möglichkeit die Issues nach ein beliebiges Feld zu gruppieren.)

* widget: jira.issuecount - required
* name - optional
* filter - required: ID des Jira-Filters im System
* groupby - required: name/fixversion
* maxrow - required: maximale Anzahl der Reihen im widget
* minvalue - required: ab diesen Wert werden die Tuppels angezeigt

Example:
```JSON
{
     "widget": "jira.issuecount",
     "name": "Issues of current Release",
     "filter": "15781",
     "groupby": "name",
     "maxrow": "5",
     "minvalue": "1"
}
```

### jira.issuemilestones
Meilensteine des Epic Issues für einen bestimmten Filter innerhalb der nächsten n Tagen. Es werden nur jene Meilensteine angezeigt die kein Actual Date haben.
Tuppel, dessen Datum vergangen ist, werden rot markiert. Die Milestones werden aufsteigend sortiert.

* widget: jira.issuemilestones - required
* name - optional
* filter - required: ID des Jira-Filters im System
* customfieldid: customfield_12360 - required: ID des custom field in JIRA System.
* interval - required: Intervall in Tagen angegeben.
* maxrows - required: maximale Anzahl der Reihen im widget
* epickeycolumnindex: 0 - required: index der epic key-Spalte in custom field object
* milestonedatecolumnindex: 1 - required: index der milestonedatum-Spalte in custom field object
* milestoneactualcolumnindex: 2 - required: index der actual-Spalte in custom field object
* confschemeid: 12470 - required: schemeid für meilensteine

Example:
```JSON
{
     "widget": "jira.issuemilestones",
     "name": "Termine",
     "filter": "15798",
     "customfieldid": "customfield_12360",
     "interval": "60",
     "maxrows": "7",
     "epickeycolumnindex": "0",
     "milestonedatecolumnindex": "1",
     "milestoneactualcolumnindex": "2",
     "confschemeid": 12470
}
```

### jira.issueprogress
Progressbar für die Fortschrittanzeige.

* widget: jira.issueprogress - required
* name - optional
* filter - required: ID des Jira-Filters im System

Example:
```JSON
{
     "widget": "jira.issueprogress",
     "name": "Release 15.08",
     "filter": "15794"
}
```