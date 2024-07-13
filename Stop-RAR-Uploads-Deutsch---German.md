## German Translation from Animetosho (https://github.com/animetosho/Nyuu/wiki/Stop-RAR-Uploads)
## Deutsche Übersetzung von Animetosho (https://github.com/animetosho/Nyuu/wiki/Stop-RAR-Uploads)

***

# Ziel ist es, das "Entpacken" überflüssig zu machen - keine RARtarded Uploads mehr

Viele Usenet-Uploads werden in geteilte RAR-Archive verpackt, da dies als eine Praxis verankert zu sein scheint, die Uploader tun sollten. Dies zwingt die Downloader dazu, das Gegenteil zu tun, wobei einige sogar ein eigenes "Entpackungslaufwerk" haben, nur um den Prozess zu beschleunigen. Das führt zu der Frage: **Warum laden die Leute immer noch gesplittete RARs hoch, und warum stellen nur wenige diese Praxis in Frage?**

![](https://github.com/animetosho/Nyuu/wiki/Stop-RAR-Uploads_images/blindfollow.jpg)

Dieser Artikel soll diese gängige Praxis in Frage stellen und Sie hoffentlich davon überzeugen, dass sie in den allermeisten Fällen einfach keinen Sinn macht.

## Vorteile der Beseitigung von geteilten RARs

Warum also sollte man sich überhaupt die Mühe machen, ein bewährtes Verfahren zu ändern? Aus technischer Sicht vereinfacht die Abschaffung eines völlig unnötigen Schritts **Prozesse, reduziert Fehler, verbessert die Effizienz und kann sogar neue Möglichkeiten eröffnen**.

![](https://github.com/animetosho/Nyuu/wiki/Stop-RAR-Uploads_images/rarndabout.png)

Zu den Vorteilen gehören im Einzelnen:

- **schnellere Uploads/Downloads**, da Sie den Rar/Unrar-Schritt und den damit verbundenen E/A-Overhead nicht benötigen
- Dateien können während des Herunterladens an Ort und Stelle geschrieben werden, ohne **zwischenspeichern zu müssen** (d.h. Sie brauchen keinen separaten Datenträger nur zum Entpacken). Spart auch Schreibzyklen, wenn Sie eine SSD verwenden, was die [Lebensdauer] des Laufwerks verlängert (https://www.reddit.com/r/usenet/comments/kksdex/what_is_your_thrasher_hdd_and_how_often_do_you/)
- Ähnlich wie oben benötigen Sie **keinen zusätzlichen Festplattenspeicher**, um die RAR-Zwischendateien zu speichern (daher ist [dies](https://www.reddit.com/r/usenet/comments/kgd1r1/unpacking_files_on_phone_with_limited_storage/) kein Problem mehr, und [direkte Entpackungs-Workarounds](https://www.reddit.com/r/usenet/comments/lr1k3i/nzb_downloader_that_can_pipe_to_stdout/) sind nicht mehr notwendig)
- Da Dateien an Ort und Stelle geschrieben werden können, könnte das **Streaming** aus dem Usenet zu einer größeren Möglichkeit werden. Ideen [wie diese](https://github.com/danielfullmer/nzbfs) werden auch einfacher/mehr machbar
- Ermöglicht eine Dateiauswahl**, wenn eine Gruppe von Dateien gepostet wird, ähnlich wie man bei einem Torrent auswählen kann, welche Dateien man haben möchte, anstatt gezwungen zu sein, alle in das RAR gepackten Dateien herunterzuladen
- Die Uploader **Software könnte einfacher sein**, so dass die Entwickler ihre Bemühungen auf andere Bereiche konzentrieren können. Das Gleiche *könnte* für Downloader-Software gelten, aber bei der Menge an RARs, die es bereits gibt, und denjenigen, die auf Verschlüsselung bestehen, bezweifle ich, dass sie die Unterstützung dafür einstellen können. Nichtsdestotrotz ist es eine entfernte Möglichkeit.
  - Dies könnte auch die Einrichtung/Konfiguration der Uploader vereinfachen, da das Rar-Tool nicht mehr benötigt wird und nicht konfiguriert werden muss
- **Weniger Verwirrung für Uploader**:
  - [in welche Größe sollte man RARs aufteilen](https://www.reddit.com/r/usenet/comments/6x6fku/archive_split_size_rules/)? "Nicht zu groß, aber auch nicht zu klein", höre ich, aber ich versuche nur, hochzuladen und nicht Goldlöckchen zu imitieren. Natürlich leben wir nicht im Märchenland, und die richtige Antwort ist, überhaupt nicht zu splitten
  - PAR2 wird dadurch auch weniger verwirrend, da man bei der Auswahl der Parameter nicht die Auswirkungen der erforderlichen Dateiauffüllung berücksichtigen muss
  - vermeiden Sie Fehler [wie diese](https://www.reddit.com/r/usenet/comments/fxer93/proper_way_to_splitpar_for_uploading/fmu42pv/)
- **RAR ist auf nicht-x86 Plattformen nicht verfügbar**. Das offizielle RAR-Tool ist die einzige Anwendung, die RARs erstellen kann, und es sind nur 32/64-Bit-x86-Builds verfügbar. Mit dem Aufkommen von nicht-x86-Plattformen, insbesondere ARM, sollte es einen Vorstoß geben, nicht an reine x86-Software gebunden zu sein. Raspberry Pi-Benutzer aufgepasst!
- Potenziell **einfachere/effizientere Setups für Indexer**, die Informationen über Dateiinhalte anzeigen. Da keine Kapazität für die Durchführung von Extraktionen (Festplattenplatz und E/A-Last) benötigt wird und möglicherweise mehr Flexibilität beim selektiven Herunterladen von Artikeln (geringere Bandbreitennutzung) besteht, könnte es billiger (oder effizienter) sein, einen Index zu betreiben. Dies könnte zu **billigeren Preisen** für alle anderen führen
- **Größere Kompatibilität mit alternativen Quellen**. Sie können einen Download nicht abschließen, haben die Datei aber woanders gefunden? Wenn es sich um dieselbe Datei handelt, ist es möglich, beide zu nutzen, wohingegen die Usenet-Version bei einem Split-RAR wahrscheinlich SoL wäre. Außerdem kann die PAR2-Datei anderweitig verwendet werden (z. B. zum Reparieren eines unvollständigen Torrents).
- **keine Passwort-/Verschlüsselungsüberraschungen**. Haben Sie schon einmal eine Datei heruntergeladen, nur um dann enttäuscht zu sein, dass das RAR ein Passwort erfordert (das Sie nicht bekommen können)? Wenn nur verschlüsselte Uploads in RARs enthalten sind, ist es einfacher zu wissen, dass man sie meiden muss, wenn man kein Passwort hat.
- **Bessere Widerstandsfähigkeit gegen fehlerhafte Downloads**. Wenn ein Download kaputt ist und nicht repariert werden kann, haben Sie wahrscheinlich eine bessere Chance, das zu retten, was Sie bekommen können, wenn RAR Ihnen nicht im Weg steht

Leider ist eine Menge (ganzheitlich unnötiger) technischer Aufwand in die Unterstützung von RARs geflossen, der nicht rückgängig gemacht werden kann, aber wir können zumindest die Belastung für die Zukunft verringern.

## Missverständnisse und Mythen

Warum also versuchen die Leute trotz der Vorteile nicht, diese zu nutzen und Uploads immer noch in geteilte RARs zu verpacken? Ich habe alle möglichen fragwürdigen Gründe gesehen, die angeführt wurden, zusammen mit verschiedenen Missverständnissen, also lassen Sie uns diese durchgehen und ausräumen.

![](https://github.com/animetosho/Nyuu/wiki/Stop-RAR-Uploads_images/myth.jpg)

### Das Aufteilen von Dateien beschleunigt das Hoch- und Herunterladen

**Es macht es tatsächlich langsamer** (oft sogar deutlich), da beim Hochladen ein Packschritt und beim Herunterladen ein Entpackschritt erforderlich ist. Aber selbst wenn das Packen/Entpacken sofort erfolgen würde, gibt es keinen Grund zu glauben, dass das Aufteilen von Dateien das Hochladen/Herunterladen in irgendeiner Weise beschleunigt.
Der Irrglaube scheint auf der Vorstellung zu beruhen, dass mehrere Teile ein paralleles Herunterladen/Hochladen ermöglichen, was sonst nicht der Fall wäre. In Wirklichkeit ist es so, dass Usenet/NNTP sich nicht um Dateien kümmert, da sie in Artikel unterteilt sind, und Artikel können unabhängig von der Dateiorganisation parallel übertragen werden. Mit anderen Worten, die Dateien sind bereits aufgeteilt, ohne dass Sie eine zweite Ebene der Aufteilung hinzufügen müssen, was eine solche Aufteilung ziemlich sinnlos macht.

### Die Aufteilung verringert die Wahrscheinlichkeit einer Beschädigung beim Hochladen.

Die Aufteilung hat **keinen Einfluss auf die Wahrscheinlichkeit einer Beschädigung** beim Hochladen. Wenn Sie 1 GB hochladen, übertragen Sie 1 GB, unabhängig davon, ob es sich um eine einzelne Datei oder 10 x 100 MB handelt.  
Denken Sie auch daran, dass Ihre Datei bereits über Artikel in Teile zerlegt ist, so dass eine zweite Aufteilungsebene wirklich nichts bewirkt.

### Das Aufteilen von Dateien in Teile verbessert die Wiederherstellbarkeit von PAR2

**Wenn überhaupt, wird die Wiederherstellbarkeit dadurch schlechter**, obwohl der Unterschied in der Regel unbedeutend ist. PAR2, das oft verwendet wird, um fehlende Artikel wiederherzustellen, verarbeitet die Wiederherstellung nicht pro Datei, sondern pro *Block*. Wenn Sie also Ihre Datei in beliebig große Teile zerlegen, ändert das nichts an der Tatsache, dass PAR2 sich nicht darum kümmert, dass Sie das getan haben. Wie bei dem obigen Missverständnis ist es ziemlich sinnlos, eine zweite Ebene der Aufteilung einzuführen, da PAR2 die Datei bereits in Blöcke aufteilt.
Es kann die Dinge sogar noch schlimmer machen, da Archiv-Header/Metadaten zusätzlichen Aufwand verursachen und PAR2 intern verlangt, dass jede Datei auf die nächste ganze Blockgröße aufgefüllt wird, was die Effizienz von PAR2 *leicht* verringern kann.

Ich vermute, dass dies *vielleicht* ein Überbleibsel von PAR1 ist, das mit Dateien statt mit Blöcken arbeitete. Heutzutage sollte jedoch niemand mehr PAR1 verwenden.

### Es ist schneller, einen geteilten Teil zu reparieren als eine riesige monolithische Datei.

**Die Geschwindigkeit ist ungefähr gleich**. Wie bereits erwähnt, kümmert es PAR2 nicht wirklich, dass Sie die Datei in kleinere Teile aufgeteilt haben, da die Berechnung nicht auf Dateien basiert.
Wenn Sie gut genug über die Funktionsweise von Reparaturen Bescheid wissen, könnten Sie argumentieren, dass es einen E/A-Vorteil haben könnte, wenn Sie Reparaturen nur in einen einzelnen, kleineren Teil *schreiben* müssen (anstatt eine große Datei neu zu schreiben). Daran ist tatsächlich etwas Wahres dran, allerdings werden diese Vorteile durch die Notwendigkeit, die Datei wieder aufzuteilen, *mehr* als aufgehoben.

Klingt das alles verdächtig? Ich werde alles ausrechnen und die E/A-Nutzung für Sie auflisten. In diesem Beispiel wird eine 1 GB große Datei mit der Aufteilung in 10x 100 MB große Teile verglichen:

| Szenario: 1 Fehler tritt auf | 1GB Datei (nicht geteilt) | 10x 100MB Teile |
| ------------------------ | ------------------------- | ---------------------------------------- |
| Datei herunterladen | 1-GB-Datei schreiben | 10x 100-MB-Dateien schreiben |
| PAR2 verify | 1GB Datei lesen | 10x 100MB Dateien lesen |
| PAR2 reparieren | 1GB Datei schreiben<br />1GB lesen | 100MB Teil schreiben<br />100MB lesen |
| RAR extrahieren/unsplitten | - | 10x 100MB Dateien lesen<br />1GB Datei schreiben |
| **Gesamt** | Lesen: 2GB<br />Schreiben: 2GB | Lesen: 2.1GB<br />Schreiben: 2.1GB |

| Szenario: kein Fehler | 1GB Datei (nicht geteilt) | 10x 100MB Teile |
| ------------------ | ------------------------- | ---------------------------------------- |
| Datei herunterladen | 1GB Datei schreiben | 10x 100MB Dateien schreiben |
| PAR2 verify\* | 1GB-Datei lesen | 10x 100MB-Dateien lesen |
| RAR extrahieren | - | 10x 100MB Dateien lesen<br />1GB Datei schreiben |
| **Gesamt** | Lesen: 1GB<br />Schreiben: 1GB | Lesen: 2GB<br />Schreiben: 2GB |

<sup>\* Geht davon aus, dass der Downloader keine Überprüfung während des Downloads vornimmt</sup>

Sie können sich andere Beispiele/Szenarien ausdenken, wenn Sie wollen, aber in allen Fällen ist das **ungespaltene Szenario _immer_ besser**. (außerdem könnte die PAR2-Anwendung bei typischer Usenet-Beschädigung (durch verlorene Artikel) eine [In-Place-Repair](https://github.com/Yutaka-Sawada/MultiPar/issues/74) durchführen, was das Un-Split-Szenario noch mehr begünstigen würde, und der Lesevorgang nach der Reparatur kann theoretisch übersprungen werden)

Es gibt einen Fall, in dem es *möglicherweise* einen Geschwindigkeitsgewinn gibt - wenn Sie ein PAR2-Set für *jede* geteilte Datei erstellen. Mit anderen Worten, wenn eine Datei in 10 Teile aufgeteilt wird, würden Sie 10 *Sets* von PAR2s erstellen (beachten Sie, dass "Sets" *nicht* Volumes sind). Dies scheint jedoch nicht alltäglich zu sein (und wird möglicherweise nicht allgemein unterstützt) und beeinträchtigt die Wiederherstellbarkeit. Wenn der Gedanke, dass Geschwindigkeit wichtiger ist als Wiederherstellbarkeit, attraktiv klingt, ist es wahrscheinlich besser, **die PAR2-Blockgröße zu erhöhen und die Anzahl der Wiederherstellungsblöcke zu verringern**.

### Das Aufteilen von Dateien ermöglicht es Ihnen, nur die Teile (einer Datei) zu erfassen, die Sie benötigen.

**Das Aufteilen von Dateien kann dies sogar behindern**. Im Usenet werden die Dateien bereits in Teile (Artikel) aufgeteilt, so dass ein Downloader bereits jetzt nur ausgewählte Teile ziehen könnte. Artikel sind in der Regel kleiner als aufgeteilte RAR-Teile (~700 KB gegenüber mehreren Megabyte), so dass sie in dieser Hinsicht bereits mehr Flexibilität bieten, aber die aufgeteilten RAR-Teile zwingen Sie, von einer Teilgrenze und nicht von einem Artikel auszugehen.

Es stellt sich auch die Frage, warum man nur einen *Teil* einer Datei benötigt. Der einzige typische Grund, den ich mir vorstellen kann, ist, wenn man ein Video in der Vorschau ansehen möchte, ohne die ganze Datei herunterladen zu müssen - in einem solchen Fall ist es ohne RAR tatsächlich einfacher, da man den Downloader nur anhalten muss (oder auch nicht, wenn er die Datei nicht sperrt) und das Video direkt ansehen kann.

### Das Aufteilen von Dateien ermöglicht es Ihnen, nur die beschädigten Teile erneut herunterzuladen.

Wie bei dem obigen Missverständnis werden die Dateien im Usenet bereits in Teile (Artikel) zerlegt, die erneut aufgerufen werden können, so dass eine zweite Ebene der Aufteilung nicht wirklich hilfreich ist.

Insbesondere **yEnc hat dafür Vorsorge getroffen**, indem es eine eingebettete Prüfsumme enthält, die eine Erkennung von Beschädigungen auf Artikelebene ermöglicht. Diese Erkennung ist robuster als das, was man über aufgeteilte RAR-Teile erhalten könnte, und gibt dem Downloader mehr Flexibilität bei der automatischen Korrektur, was er auch tun sollte, anstatt manuelles Eingreifen zu erfordern.

Vielleicht hilft es, wenn Sie einen Downloader mit schlechten Wiederherstellungsfunktionen verwenden *und* wenn Sie eine besonders schlechte Verbindung haben - beides sollte heutzutage hoffentlich nicht mehr üblich sein.

### Es ist [effizienter, kleinere Dateien zuzuweisen](https://www.reddit.com/r/usenet/comments/8ggur9/perfect_rarpar2_size/dybm2uq/)

**Das ist wahrscheinlich nicht wahr**, und selbst *wenn* es so wäre, wäre es immer noch weniger effizient *insgesamt*. Was die Dateizuweisung angeht, so variiert das Verhalten je nach Betriebssystem, Dateisystem und Downloader, aber moderne Dateisysteme unterstützen in der Regel [sparse files] (https://en.wikipedia.org/wiki/Sparse_file), so dass, wenn überhaupt, die Zuweisung einer einzigen großen Datei schneller sein sollte als die Zuweisung mehrerer kleiner Dateien. Selbst wenn das Dateisystem keine Sparse-Dateien unterstützt *und* Ihr Downloader darauf besteht, Dateien vorab zuzuweisen, gibt es keinen Effizienzgewinn durch die Verwendung von geteilten Dateien, da Sie lediglich den Zeitpunkt der Dateizuweisung ändern (und einen leichten Nachteil durch zusätzliche Kontextwechsel und E/A-Anforderungen in Kauf nehmen).

Außerdem, selbst wenn *keiner der oben genannten Punkte der Fall wäre*, **müssen Sie immer noch die gesamte Datei** während des Entpackens zuordnen, so dass jede (nicht vorhandene) Ersparnis, die Sie erhalten würden, durch die Kosten des Entpackens mehr als ausgeglichen würde.

### Downloader schreiben Artikel als separate Dateien, was schneller zu rekonstruieren ist (oder weniger Speicherplatz benötigt), wenn sie in Teilen vorliegen.

*Wenn* ein Downloader auf diese Weise arbeiten würde, **würde die Aufspaltung nur dazu führen, dass zwei Stufen der Rekonstruktion erforderlich wären**, was natürlich kostspieliger ist als eine Stufe. Dieses Missverständnis scheint daher darauf zu beruhen, dass vergessen wurde, dass die RAR-Teile selbst extrahiert werden müssen.

In Wirklichkeit sollten Downloader jedoch keine Artikel in separate Dateien schreiben (es ist möglich, dass sie dies in der Vergangenheit getan haben, aber [es ist generell eine schlechte Idee](https://github.com/mbruel/ngPost/issues/102#issuecomment-792377761)), daher ist die Annahme hier einfach falsch.

### PAR2 funktioniert nur mit RAR-Archiven

Dies ist **false** - PAR2 kümmert sich nicht um die Art der Datei, für die Sie ein Wiederherstellungsset erstellen.

### RAR hat eine eingebaute Prüfsumme, so dass Fehler eher erkannt werden.

Usenet-Binärdateien haben **bereits mehrere Prüfsummen**. yEnc enthält eine CRC32-Prüfsumme, die beim Herunterladen überprüft wird. PAR2 enthält ebenfalls mehrere Prüfsummen, die von einer Reihe von Downloadern ebenfalls überprüft werden. Die Prüfsumme, die RAR enthält, hat im Zusammenhang mit dem Usenet so gut wie keinen Wert.

### Dateisysteme wie FAT32 können nicht mit Dateien umgehen, die größer als 4 GB sind.

Nun ja, ich nehme an, aber was wollen Sie mit großen Dateien auf einem FAT32-Datenträger machen? Sie in Stücken aufbewahren und nie extrahieren?

Der einzige Fall, in dem ich mir vorstellen kann, dass dies Sinn macht, ist, wenn Sie einen Download-Rechner haben, der auf eine FAT32-Platte herunterlädt, von der Sie die Datei in ein anderes Dateisystem verschieben wollen. Aber im Jahr 2021 sollten Sie wahrscheinlich in Betracht ziehen, FAT32 ganz zu verwerfen.

### Ich lade auf eine Seedbox herunter, und geteilte Dateien werden schneller über FTP übertragen

**Nicht, wenn Sie [segmentiertes Herunterladen](https://whatbox.ca/wiki/Multi-threaded_and_Segmented_FTP)** verwenden. Oder verwenden Sie einfach HTTP und einen HTTP-Downloader mit mehreren Verbindungen (von denen es viele gibt). Als Bonus hilft das bei Torrents und anderen Downloads, die nicht aufgeteilt sind.

### Das Einwickeln in RAR (oder das Aufteilen von Dateien) hilft bei der Verschleierung.

**Wahrscheinlich nicht, aber _vielleicht_**. Verschleierung ist eine lustige Sache, da es keinen wirklichen Standard gibt - es geht nur darum, seltsame und verrückte Dinge zu tun, daher ist es etwas schwierig, darüber nachzudenken.
In gewisser Weise könnte RAR also Dinge verschleiern. Allerdings ist RAR im Usenet mehr oder weniger weit verbreitet, so dass es für Verschleierungszwecke wirklich nicht ungewöhnlich ist. Bestenfalls könnte es Ihnen zusätzliche Knöpfe geben, an denen Sie herumfummeln können, aber ich glaube nicht, dass sie wirklich notwendig sind, wenn man bedenkt, dass es viele andere Möglichkeiten zur Verschleierung gibt.

Eine Idee, die ich gehört habe, ist, dass die Aufteilung von Dateien es ermöglicht, jede Datei in eine andere Gruppe zu posten, als eine Form der Verschleierung. Natürlich könnte man stattdessen auch einfach jeden Artikel in eine eigene Gruppe stellen. Oder für jeden Beitrag ein völlig anderes Thema verwenden. Es gibt noch eine Vielzahl anderer Möglichkeiten der Verschleierung, die keine dumme Rechtfertigung für die Verwendung von geteilten RARs sind.

Hinweis: Ich betrachte die *Verschlüsselung* (mit einem Passwort) nicht als Verschleierung, auch wenn sie oft das gleiche Ziel erreichen. Ob Sie für Uploads, die für die Öffentlichkeit bestimmt sind, eine Verschlüsselung verwenden sollten, geht über den Rahmen dieser Seite hinaus. Wenn Sie jedoch darauf bestehen, dass eine Verschlüsselung erforderlich ist, haben Sie letztlich keine andere Wahl, als Ihren Upload in irgendeiner Form zu verpacken.

### Downloader/Indexer können keine Dateien verarbeiten, die nicht in RARs verpackt sind

**Ich habe noch nie von einem solchen Fall gehört**. Ich habe im Laufe der Jahre Hunderte von Terabytes an Inhalten hochgeladen, ohne Aufteilung oder RARs, und habe noch nie von irgendwelchen Problemen in diesem Zusammenhang gehört.

Wenn es jedoch einen solchen Downloader/Indexer gibt, der Probleme hat, ist es wahrscheinlich an der Zeit, ihn zu aktualisieren.

### Aufgeteilte RARs helfen, DMCA-Takedowns zu vermeiden.

Abgesehen von dem Argument der Verschleierung (siehe oben), **verstehe ich nicht, wie** (*besonders* da viele Inhalte bereits in aufgeteilten RARs vorliegen).

Es wurde [darauf hingewiesen] (https://www.reddit.com/r/usenet/comments/ly2zmk/imagine_if_unpacking_wasnt_necessary_we_should/gpr6c5o/), dass Unterschiede beim RARing dazu beitragen können, dass Artikel nicht als identisch erkannt werden. Ich vermute, dass dies wahrscheinlich kein Problem ist, aber ich habe keine Beweise dafür, dass es so oder so ist. Unabhängig davon, wenn es ein Problem ist, dient die **Zufallsauswahl der Artikelgröße** wahrscheinlich demselben Zweck.

### Split RARs sind in der Szene Standard

Die Szene verbreitet sich hauptsächlich über FTP, nicht über das Usenet. Warum sollte man versuchen, ein halbherziger "Szene, aber nicht Szene"-Uploader zu sein?

Wenn Sie denken, dass es einen guten Grund dafür geben muss, warum sie das tun, dann gibt es wirklich keinen, außer dem Erbe und der mangelnden Bereitschaft, technisch unsolide Praktiken zu ändern.

### Die Dateien, die ich erhalte, sind bereits aufgeteilte RARs

Wenn das wirklich Ihre Quelle ist, machen Sie einfach, was alle anderen (z.B. die meisten Torrent-Uploader) tun, und **extrahieren** Sie sie. Wenn es Sie überzeugt, ist die Energie-/Zeitersparnis von nur einer Person gegenüber Hunderten/Tausenden von Downloadern es wert.

Außerdem gibt es keine "Reinheitspunkte", wenn Sie die Dateien so belassen, wie sie sind. (wenn Sie aber *wirklich* müssen, fügen Sie einen SRR mit dem extrahierten Inhalt bei)

Natürlich ist dies mit gewissen Kosten für den Uploader verbunden, die ich _persönlich_ für lohnenswert halte, aber nur der Uploader kann entscheiden, ob er bereit ist, sich die Mühe zu machen, für eine bessere Zugänglichkeit für Downloader zu extrahieren. Es könnte auch möglich sein, dass Uploader-Anwendungen das automatische Entpacken mit minimalen Kosten erforschen.

### Splitting umgeht [maximale Usenet-Dateigröße](https://www.reddit.com/r/usenet/comments/3a4syo/eli5_why_are_uploads_rared_into_smaller_chunks/cs9cu7x/)

Eine maximale Dateigröße gibt es im Usenet nicht. Ich denke, dieses Missverständnis rührt von der Tatsache her, dass _Artikel_ eine Größenbeschränkung haben. Beachten Sie, dass das Usenet mit _Artikeln_ arbeitet, nicht mit Dateien, so dass ein Artikel, der eine Größenbeschränkung hat, keine Beschränkungen für die Datei mit sich bringt.

Als Uploader sollten Sie sich keine Gedanken über die Größenbeschränkung von Artikeln machen müssen, da Ihr Uploader dies automatisch für Sie erledigen sollte.

### Tu es [weil *jeder* [sonst] es tut] (https://www.reddit.com/r/usenet/comments/fxer93/proper_way_to_splitpar_for_uploading/fmtx1t1/)

![](https://github.com/animetosho/Nyuu/wiki/Stop-RAR-Uploads_images/doopposite.jpg)

### Noooooo, ihr könnt mir meine Identität als Pirat nicht nehmen!

Nun... wenn Sie auf einem Schiff mit *keiner Internetverbindung* herumfahren, dann können Sie "RAR" so viel Sie wollen.

### "Wenn es funktioniert, repariere es nicht!"

Wie gut ist Windows 98 für Sie?

## Wo RAR (oder ein anderes Archivformat) *wirklich* nützlich ist

Trotz des Themas dieser Seite gibt es *einige* legitime Gründe, warum Sie ein Archivformat verwenden sollten, auch wenn sie nicht typisch für viele Fälle im Usenet sind. Ich werde sie dennoch auflisten, um alle Grundlagen abzudecken:

* Wenn **Komprimierung** von Vorteil ist (im Allgemeinen nicht der Fall bei bereits komprimierten Medieninhalten)
* Wenn **viele kleine Dateien** (d.h. einige KB pro Datei) verteilt werden, da ihre Gruppierung die Fragmentierung von Artikeln und PAR2-Dateien reduziert
* Sie möchten die **Gruppierung zwischen einigen wenigen Dateien erzwingen**. Leider kommen Indexer mit einem Stapel von Dateien mit unterschiedlichen Namen nicht besonders gut zurecht (es sei denn, Sie stellen eine NZB mit gruppierten Dateien bereit) und werden sie wahrscheinlich als separate Dateien anzeigen. Ich wünschte, es gäbe einen besseren Standard für die Definition der Dateiorganisation, aber die willkürliche Konstruktion des Usenet-Ökosystems macht es nicht einfach, solche zu definieren
* Wenn Verschlüsselung (d.h. ein **Passwort**) verwendet wird, so dass nur einige wenige Ihre ~~Backups~~ super sensiblen Daten sehen können
  (beachten Sie, dass ich Verschlüsselung zum Zweck der Verschleierung in diesem Zusammenhang nicht als "Verschlüsselung" ansehe, es sei denn, Sie halten den Inhalt absichtlich privat, d.h. für einen privaten Indexer)
* Sie müssen eine **Ordnerhierarchie** beibehalten. yEnc verbietet keine Pfade in Dateinamen, aber Sie müssen möglicherweise die Unterstützung durch Uploader und Downloader überprüfen. Wenn Sie eine solche Anwendung finden, könnte es sich lohnen, dem Entwickler vorzuschlagen, Ordnerhierarchien zu unterstützen
* Wenn die **RAR-Wiederherstellungsfunktion** verwendet wird und PAR2 nicht (das ist nicht die übliche Usenet-Praxis und ist wahrscheinlich unerwünscht)
* Sie haben **eigene Skripte und wollen diese nicht aktualisieren**. Das Entfernen des RAR-Schrittes sollte jedoch eine relativ einfache Änderung sein, also würde ich vorschlagen, es zu versuchen. Wenn überhaupt, dann sollten Sie eine bessere Geschwindigkeit und Zuverlässigkeit erhalten.
* Wenn Sie glauben, dass RARs heilig sind und bewahrt werden müssen, um nicht **göttlich bestraft** zu werden, wenn Sie gegen den Status quo verstoßen

**Kurz gesagt**, verwenden Sie ein Archiv nur dann, wenn es sinnvoll ist, wenn das Usenet keine Rolle spielt.

Hinweis: Wenn Sie RARs aus einem der oben genannten Gründe verwenden, ist das Aufteilen nicht erforderlich, obwohl einige Downloader mit der Funktion "direktes Entpacken" davon profitieren (ein Streaming-Unrar wäre sinnvoller, da es E/A einspart und die Dateien nicht aufgeteilt werden müssen, aber meines Wissens implementiert kein Downloader eine solche Funktion).
Ziehen Sie auch in Betracht, stattdessen 7z zu verwenden, das weniger Lizenzprobleme als RAR hat und daher im Allgemeinen besser ist.

## Wo die *Aufteilung* von Dateien nützlich ist

* Ihr **Uploader bietet keine Funktion zum Aussetzen/Wiederaufnehmen**, und Sie möchten dies manuell tun können. Dies ist jedoch nicht ganz einfach, da die Gruppierungszahlen möglicherweise nicht stimmen, wenn sie nicht manuell angepasst werden.
* Sie laden eine >4GB große Datei **von einer FAT32-Platte** hoch und weigern sich strikt, sie auf etwas aus diesem Jahrtausend zu aktualisieren (auch wenn die nicht aufgeteilte Datei von einer Nicht-FAT32-Platte stammen müsste)

Wenn eine Aufteilung sinnvoll ist, sollten Sie **auf die Verwendung von RAR verzichten und nur einfache aufgeteilte Dateien** (.001, .002 usw.) verwenden.

## Bewertung und die Zukunft

Es scheint viele Vorteile zu geben, den RAR/Split-Schritt beim Hochladen abzuschaffen, und nur wenige Gründe, diese Praxis beizubehalten. Viele der Gründe, die für die Verwendung von gesplitteten RARs angeführt werden, scheinen *bestensfalls* fragwürdig zu sein, während tatsächlich stichhaltige Gründe für RAR selten angeführt werden. Dies scheint darauf hinzudeuten, dass die meisten Fälle, in denen RAR verwendet wird, völlig unnötig sind, und es wäre sinnvoll, dies zu ändern.

Leider gibt es viele alte Tools und Anleitungen, die immer noch die Verwendung von geteilten RARs empfehlen. Außerdem gibt es eine Menge Leute, die an ihren eigenen Gewohnheiten festhalten und sich wahrscheinlich gegen jede Änderung sträuben, selbst wenn sie für *sich selbst* sehr vorteilhaft ist. Ganz zu schweigen von dem mangelnden Enthusiasmus, sich gegen akzeptierte Praktiken im Allgemeinen zu stellen. Aufgrund der Beschaffenheit des Usenet wird das RARing bei Uploads wahrscheinlich noch eine ganze Weile so bleiben. Das ist jedoch kein Grund, zumindest in Frage zu stellen, ob gesplittete RARs Mainstream bleiben sollten, und über Verbesserungen nachzudenken.

Während die Downloader am meisten von der Abschaffung von RAR profitieren können, liegt es leider in den Händen der Uploader (und manchmal der Indexer, wenn sie bestimmte Regeln aufstellen). Glücklicherweise wird der Großteil der Usenet-Uploads von einer relativen Minderheit durchgeführt, so dass die Praxis erheblich beeinflusst werden kann, wenn diese Leute überzeugt werden können, sich zu ändern.

Wenn Sie der Meinung sind, dass es viel bringt, RARs von der Bildfläche verschwinden zu lassen, sollten Sie die Idee verbreiten, insbesondere bei Uploadern und Indexer-Administratoren, und hoffentlich andere davon überzeugen, ihrem Beispiel zu folgen.

Wenn Sie ein Uploader *sind*, sehen Sie nach, was nötig wäre, um den RAR/Split-Schritt aus Ihrem Upload-Prozess zu entfernen (was hoffentlich nicht komplizierter sein sollte als das Löschen einiger Zeilen in Ihrem Skript). Wenn Ihr Skript/Tool diese Option nicht hat, bitten Sie den Entwickler, sie zu implementieren, was hoffentlich eine einfache Änderung für ihn sein sollte.
Und wenn Sie von meinen Argumenten überzeugt sind, experimentieren Sie vielleicht tatsächlich mit dem Hochladen ohne RARing.

Nicht überzeugt? Sie können diese Idee trotzdem weitergeben, denn ich halte sie für diskussionswürdig. Teilen Sie mir aber auch Ihre Argumente mit, damit ich dieses Dokument aktualisieren kann.

### Klarstellung für Uploader

Wenn Sie die Idee ausprobieren möchten, aber verwirrt sind, finden Sie hier eine alternative Erklärung:

Die meisten Upload-Anleitungen schlagen vor, dass Sie Folgendes tun, um Dateien ins Usenet zu stellen:

1. Erstellen Sie ein geteiltes RAR der Dateien, die Sie hochladen möchten
2. Erstellen Sie einen PAR2 über die hochzuladenden Dateien
3. übermitteln Sie alles mit einem Uploader

Im Grunde will ich damit sagen, dass der erste Schritt übersprungen werden sollte, so dass Sie einfach mit Schritt 2 beginnen.  
Einige Upload-Anwendungen/Skripte automatisieren tatsächlich alle drei Schritte für Sie. In diesem Fall müssen Sie herausfinden, wie Sie den ersten Schritt in dieser Anwendung überspringen können.

## TLDR

Es gibt viele Vorteile, wenn man gesplittete RARs loswird, und praktisch wenig Grund, seine Dateien entweder zu splitten oder sie zu RARen. Dies scheint ein gutes Argument dafür zu sein, diese Praxis loszuwerden, aber das kann nur geschehen, wenn Sie helfen, das Wort zu verbreiten.

Große Innovationen entstehen nur, wenn Menschen keine Angst haben, Dinge anders zu machen](Stop-RAR-Uploads_images/innovation.jpg)

![](https://github.com/animetosho/Nyuu/wiki/Stop-RAR-Uploads_images/innovation.jpg)

Heutzutage werden bei der Erstellung von Torrents nur noch selten geteilte RARs verwendet, und das aus gutem Grund. Das Gleiche sollte für das Usenet gelten.

## Diskussion

[Reddit] (https://www.reddit.com/r/usenet/comments/ly2zmk/imagine_if_unpacking_wasnt_necessary_we_should/)