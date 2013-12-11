Wikidata installieren, alle Extensions anhaken
Aus BPMN Ordner Vorgaben in LocalSettings.php und in php.ini

Aus BPMN Ordner (BP2013N2\php_apc-3.1.10-5.4-vc9-x86.zip\ts\php_apc.dll in C:\xampp\php\ext einfügen.

BP2013N2\apc.php in htdocs einfügen
-> test weise aufrufen

Skript ausführen

php C:\xampp\htdocs\devrepo\maintenance\importDump.php \BP2013N2\dump\WikidataAllProperties.xml

In DatenBank: suggestion_dump.sql (aus BPMN Ordner) importieren

Aus C:\xampp\htdocs\devrepo\maintenance folgendes Skript ausführen:

rebuildAll.php

Aus C:\xampp\htdocs\devrepo\extensions\Wikibase\repo\maintenance folgende Skripte hintereinander ausführen:

rebuildEntityPerPage.php

rebuildPropertyInfo.php

rebuildTermsSearchKey.php
