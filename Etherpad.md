<pre>
===Jan 16th===

    PropertySuggester

    progress with EntitySelector

    best choice of stable wikibase/wikimedia releases (composer?)

    todo:

    combination of suggestions and other rankings

    multiply property probability

    start code review

    suggestions for new items

    json dump for wikidata coming soon?

    master should work after update

    PSHB

    Repo moved

    official Wikipage for addon

    Jenkins integration (Antoine Musso / hashar)

    todo:

    publish Wikipage

    Jenkins setup needs puppet

    Wikidata Jenkins exists (Katie)

* Meeting at WMDE - answers to invitaion are still missing (Prof. Nauman wrote me directly that's fine)
** need to know who will be at our office to prepare space and all the things you need to work there.
-> es kommen alle mit
===Jan 09th===
- Meeting at WMDE  - invitations for Anja, Prof. Naumann
>>> this is done - comment: no one accepted the invitation yet....

    PubSubHubbub

    Demo

    to do: 

    per Mail spezifikation zum format der wikibase entities besprechen, to do : Mail an tech-mailingliste

    zunächst: ein Feed für alle Änderungen (Special:recent changes) , später ggf. für Namespaces oder Special:Log(z.B. notifications über Löschungen)

    Use Cases

    Fixed Google's reference Hub

    RSS / resource problem

    Aggregations / Article groups

    by Namespace?

    Suggester

    language support for api

    value suggestions

    next task: entitysuggester extension?

    problem: javascript changes from extension

    vermutlich JS nicht modular genug, entsprechende Aänderungen für wikibase vorschlagen

    vorher einmal aufschreiben und an mailingliste schicken (Adrian + Henning), kurzes Konzept wie man es verbessern könnte (mehrere Quellen)

    immer suggestions angezeigt, genau die die zur eingabe des Nutzers passen, bei keiner Eingabe alle, darunter die die sonst angezeigt werden

    genauer über Interaktion (matches, ranking kombinieren) nachdenken, später

    Folgeprojekte: semanische Nähe von Konzepten, es gibt noch viele Aspekte beim Suggester, später konkrete Gedanken dazu machen  , persönlich besprechen im Februar

    nächste telco: 16. Januar

=== Dec 12th ===
Topics Abraham:
*Am 06.02. ist das Wikidata.lib herzlich ab 10:00 Uhr den gesamtem Tag bei WMDE eingeladen
** Vor Ort kann gearbeitet werden und das regelmässige Meeting stattfinden
** Abraham wird eine WMDE Einführung geben und die Software Entwicklung vorstellen
** Daniel und Lydia Details zu Wikidata

    Next telco 09.01.2014

* Question: Do the student team use IRC? If so, please provide us the IRC nicks.
Topics Students:
    
    - Status PubSubHubbub

    - Labs instance is granted

    - job queue

    Null-updates?

    ToDo: Demo communication

    extend ...

    - Status Property Suggester

    - Demo of SimplePHP- Property suggestor, Misfits

    ToDo: Clustering for categories

    continue with Misfits

    ToDo: integration EntitySuggester + generally helpful properties (modul)

    keep docu in github -> later extension page on mediawiki.org

    Todo: Extension dependencies etc..

    wait for property claims to filter

    - Integration into wikibase forms?

    -Docu Wiki

    - Blacklisting of deprecated properties?

=== Nov 28th ===

    Status Property suggestor

https://github.com/Wikidata-lib/Wikidata.lib/wiki/Intelligent-Forms (Architektur unten auf der Seite)
Aufgabe: datenbasis modellieren & wie sehen die Daten aus. Wo findet die Berechnung der statischen Daten statt? Wo findet die Berechnung von Suggestions statt?

    Alles muss innerhalb des DMZ implementiert sein

    communication between external suggestor and frontend?

    cooperation with Nilesh

    1. gegenseitig die Ideen der Architektur beschreiben

    labs. Man kommt nicht drum rum die Daten zu importieren. Weil Dump lesen deutlich schneller. Rohdaten -> Datenanalyse -> Daten D. Auf D greift das Modul zu

    ToDo [Wikibase.lib Team]: Ablaufdiagramm erstellen

    ToDo [Wikibase.lib Team]: Definition welche Daten für suggestor

    ToDo [Wikibase.lib Team]: Json blob importieren auf labs instanzen wenn benötigt (Hinweis Abraham, hier gerne direkt an das Dev Team fragen stellen, falls Probleme oder Fragen bestehen)

    Status PubSubHubbub

Antrag für Wikilabs-Projekt gestellt. -> link an daniel
Erwartung: mehr informationen bei Benachrichtigung über Änderung von Ressourcen. zB. benachrichtigen, wenn item angelegt wird. 

---- Orga topics [Abraham] -----

    topic: Meeting (in person) at WMDE - ~ Mid of January (Abraham will invite students)

    Next thursday no meeting (due of christmas event at WMDE)

    Next Telco 12.12.2013 - 13:00 CET via hangout 

    > Break due of christmas vacation

    >> communication via mailinglist etc. still possible

    Next telco 09.01.2014

</pre>