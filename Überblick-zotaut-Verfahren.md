![](http://blog.ncce.org/wp-content/uploads/2014/09/website_under_construction1.png)

<a name="Willkommen">Willkommen zum zotero-enhancement-maps Wiki!</a>
Diese Seite soll einen Überblick über das vollautomatische Zotero-Verfahren geben.

* [Methoden](#Methoden)
* [Zs-Status in Zeder](#Zs-Status)
* [Datenkorrektur](#Datenkorrektur)
* * [Datenkorrektur Anwendungsbeispiele](#DatenkorrekturAnwendungsbeispiele)
* [QA Settings](#QASettings)

# <a name="Methoden">Methoden</a> 
Innerhalb des Zotero-vollautomatischen Verfahrens (kurz: zotaut-Verfahren) werden 3 Methoden unterschieden, mit denen die Daten von den Webseiten "gesammelt" werden:

1. RSS
2. Crawl
3. Direct

Zum jetzigen Stand (2020) wird nur die RSS-Methode angewandt. Die Voraussetzung ist ein RSS-Link der Online-Zeitschrift gibt (Zeder-Spalte rss). Der Vorteil hierbei ist außerdem, dass das Verfahren erst angestoßen wird, wenn der Verlag über den RSS-Feed neue Artikel bekannt gibt.  **(STIMMT DAS?)**
<br />[[up]](#Willkommen)

# <a name="Zs-Status">Status in Zeder</a>
Im Zotero-vollautomatisches Verfahren haben die betroffenen Zss 3 Status, die in folgender Reihenfolge aktiv sind:

**1. Eignungsprüfung**
* Zeder prode=zotat
* Prüfung der marcxml-Datei auf den Test-Server Nu (Abfrage möglich per RSS, Crawl oder gezielter URL-Eingabe)
* Prüfung der Daten auf einer Testmaschine des BSZ (K10plus-Zugang)
	* Dazugehörige Marcxml-Dateien finden sich im Ordner Default-Test
* wird auf prode=zota gesetzt, wenn Prüfung positiv verlief
		
**2. Wartestellung für Live-Schaltung**
* Zeder prodf=zotaw (und prode=zota)
* Keine manuelle oder semi-automatische Katalogisierung mehr vornehmen!
* Warten auf Neuerscheinung eines Heftes, da aktuelles bereits im K10plus
* Warten auf Translator-Aktualisierung vom Nu-Server auf das Live-System ub28
		
**3. Live-Schaltung**
* Zeder prodf=zota (und prode=zota)
* Meldung ans BSZ für Freischaltung
* neue Hefte werden ins Produktionssystem des K10plus eingespielt (Abrufzeichen 8012=zota)

[[up]](#Willkommen)

# <a name="Datenkorrektur">Datenkorrektur</a>
Bei allen Verfahren werden die Daten aus den HTML-Seiten der Artikel-Webseiten als Grundlage genommen und können über 3 Wege an die formalen Katalogisierungsanforderungen angepasst werden:

**Translator**
* definiert wie die HTML-Daten für einzelne Formal-Felder interpretiert werden sollen (EVTL NOCH MEHR?)
* Erstellung und Änderung von der IT
* Greift für einzelne Zs-Webseiten oder bei gleicher Datenstruktur für mehrere Verlags-Seiten
		
**Zotero_harvester.conf-Datei (https://github.com/ubtue/zotero-enhancement-maps/blob/master/zotero_harvester.conf)**
* Festlegung von RegEx-Regeln (Regular Expression) global oder pro Zs
* Änderung von MA möglich
* Dabei werden eine oder mehrere Bedingungen geprüft und eine vorprogrammierte Aktion bestimmt.
	<p> Bsp.-Syntax: <br/>
		`exclude_if_marc_field_245a = (?i)^Editorial\s$`<br/>
		Vorprogrammierte Aktion wenn(=) Bedingungen <br/>
		Vereinfacht übersetzt in diesem Beispiel: Schließe den Datensatz aus, wenn der Titel aus dem Wort Editorial besteht.</p>
			
**Häufig angewendete RegEx-Operatoren**

<table>
<tr>
<td>(i?)</td>
<td>Groß- oder Kleinschreibung bleiben unberücksichtigt ("Case sensitive" ausgeschalten)</td>
</tr>
<tr><td>^[String]</td>
<td>Wert muss exakt mit dem String beginnen</td></tr>
<tr><td>\s</td>
<td>1 beliebiges Leerzeichen</td></tr>
<tr><td>\s?</td>
<td>0 oder 1 beliebiges Leerzeichen (optional)</td></tr>
<tr><td>\b</td>
<td>1 Wort-Trennzeichen (Satzzeichen, Leerzeichen)</td></tr>
<tr><td>[String]$</td>
<td>Wert muss exakt mit dem String enden</td></tr>
<tr><td>[StringA]|[StringB]</td>
<td>StringA oder StringB</td></tr>

</table> 
		
**zotero-enhancement-maps (https://github.com/ubtue/zotero-enhancement-maps)**
* einfache Listen, die je nach programmierter Funktion bspw. bestimmte Begriffe aus Feldern ausschließen oder ISSNs einen bestimmten Wert zuordnen
* Änderung von MA möglich
* Für zotaut-Verfahren in Anwendung:
	* ISSN_to_SSG.map
	* author_name_blacklist.txt
[[up]](#Willkommen)


## <a name="DatenkorrekturAnwendungsbeispiele">Datenkorrektur Anwendungsbeispiele</a>

### Unerwünschte Zusätze bei VerfasserInnen-Namen (Pica-3000, -3010, Marc-100, -700)

* bspw. Berufs-, oder Funktionsbezeichnung
* Ergänzung des unerwünschten Zusatzes in Enhancement.map: "author_name_blacklist.txt"

### Rezensionserkennung (Pica-1131, Marc-655)

* Meist lösbar über RegEx-Regel in harvester.conf
	* Erkennungsmerkmal im Titel und/oder Keyword
		*  Bsp.: `zotero_review_regex = (?i)^Book\s+Reviews?`
	* Bei vorhandenem Keyword (5520 bzw. Marc-650) wie bswp. wird diese entfernt:
		*  Bsp.: `remove_marc_field_650a = (?i)^Book\s+Reviews?$`
* Wenn nicht mit RegEx lösbar, dann möglicherweise über Translator-Anpassung lösbar
	* Klärung mit IT

### Spracherkennung (Pica-1500, Marc-041)


* Zeder-Spalte sprz führt zur Eintragung in config
* seit Mitte Februar 2021 kommt der Tika-basierte Ansatz für die Spracherkennung zum Einsatz (siehe [Apache Tika](http://tika.apache.org/))
* der Wert für die Sprache, der von der Webseite übermittelt wird und der ermittelte Wert von Tika werden verglichen
* mögliche Ergebnisse:
- übermittelte Sprache der Website und maschinell ermittelte Sprache stimmen überein -> Sprache wird übernommen
- keine übermittelte Sprache der Website vorhanden -> ?
- stimmen übermittelte Sprache der Website und maschinell ermittelte Sprache nicht überein, wird keine Sprache vergeben und durch die QA Settings (VERWEIS auf Abschnitt) wird dieser Datensatz nicht eingespielt, sondern landet in den Error-Dateien, da der Tag 041 Sprachcode ein gesetztes Kriterium ist, welches immer vorhanden sein muss.
- soll bei einer Zs erzwungen werden, dass immer die ermittelte Sprache übernommen und keine Überprüfung von gegebener und ermittelter Sprache stattfinden soll, weil die gegebene Sprache von der Webseite falsch ist, kann dies mit dem Flag "force_language_detection = true" bei der jeweiligen Zs in der Config-Datei eingestellt werden

### Abstracts (Pica-4207, Marc-520)

* Bei mehr als einem Abstract kommt folgende globale Einstellung zum Einsatz:
`add_marc_field_520  = "5203 \037a%abs%"`

[[up]](#Willkommen)

# <a name="QASettings">QA Settings</a>

[[up]](#Willkommen)