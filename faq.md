[ [Homepage](https://www.singletool.de/) | [Wiki](.) | [FAQ](faq) | [TODO](todo) | [Datenschutz](dsgvo) ]

# FAQ

Entwicklungsfokus?

- Zur Zeit 2FA.  Ich brauche einen sicheren Authentikator um hunderte Accounts zu verwalten.  Die vorhandenen halte ich für zu unhandlich und unübersichtlich.
- Im Fokus steht die infrastrukturlose Out-of-Band SSH-Autorisierung, um Dienste wie SFTP zu unterstützen
- Natürlich mit einem Sideband-Fallback für den Fall, dass man gerade im Funkloch sitzt (wir sind hier in Deutschland)

Infrastrukturlos?

- Man braucht selbst keine zusätzliche Infrastruktur (außer die von Google)
- Es funktioniert auch, wenn die Infrastruktur von SingleTool offline ist
- Mit Fallback, wenn die Google Infrastruktur streikt oder man sie gerade nicht erreichen kann (siehe Facebook)

SSH?

- `libpam-google-authenticator` ist In-Band.  Ich brauche das Out-Of-Band.

Sicherheit?

- Das ist das oberste Gebot.  Wenn jemand ein Problem findet, bitte unbedingt mitteilen!  Das kriegt Prio 1.

Garantie?

- Keine.  Leider.  Ich bin Einzelkämpfer.
- Die einzige Garantie, die ich geben kann ist, dass ich SingleTool niemals freiwillig an an Dritte abtrete.

F-Droid?

- Gerne, wenn mir jemand erklärt, wie ich F-Droid auf einfache Weise zum Laufen bekomme!
- Ungeprüfte Software aus dem Internet herunterladen und laufen lassen, auch wenn vergittet, ist ein No-Go.
- Also entweder funktioniert das unter einem out-of-the-box Debian (etc.) ohne Internetverbindung
- Oder auf Cirrus-CI (die anderen CIs wollen zu viele Rechte bei GitHub), so dass meine eigene Hardware unangetastet bleibt
- Oder ich muss dafür eine eigene abgesicherte Scratch-VM bei einem Hoster aufsetzen, das war mir bisher einfach zu kompliziert
- Oder wie kann das auf Google-Play veröffentlichte APK/Bundle nicht einfach auf F-Droid übernommen werden?

Logo?

- Logos sind nicht gerade meine Stärke
- Ich bin der total künstlerisch unbegabte Text-Only-Typ, nicht einmal ASCII-Art liegt mir
- "1T" steht für "SingleTool".  Im Englischen 'one t', gesprochen "want" (wollen) bzw. "wand" (Zauberstab)
- (Wenn jemand nicht malen kann bedeutet das ja nicht, dass derjenige auch unkreativ sein muss.)

Werbefrei?

- Spendet einfach stattdessen bitte an eine wohltätige Organisation.  Sowas wie Plan, Greenpeace, FiFF oder FSF.
- Oder freut euch einfach nur, dass das Kommerzweb noch nicht das ganze Internet aufgefressen hat.
- Auf jeden Fall werde ich das nicht ändern, ich ballere mich selbst ja nicht mit Werbung zu ..

Kontakt?

- Am Besten hier über GitHub.  Es gibt "Issues" und "Pull Requests".  Einfach schlau nutzen.
- Weitere Kontaktmöglichkeiten siehe https://valentin.hilbig.de/
- Wer meine Handynummer hat kann Signal verwenden, alle anderen Threema.
- UUCP hier irgendwer?  Natürlich braucht das erst einen autorisierten Link zu meinem UUCP-Knoten.  ;)

Mithilfe?

- Mithilfe eigentlich erwünscht.  Bitte per PR bei GitHub.
- Ich kann nur Patches einspielen, die ebenfalls vollkommen frei sind.
- Außerdem werde ich nur Dinge einspielen, die ich für sinnvoll erachte.
- Wichtig: Alles, was Speicher-Berechtigung benötigt, ist zur Zeit aus Sicherheitsgründen nicht möglich, denn Apps bekommen bei mir nur entweder Internet oder allgemeinen Speicherzugriff, aber niemals beides.
- Das kann per Zusatzmodule über eine API ggf. geändert werden, aber vorerst lasse ich das weg.

Du/Sie?

- Nur bei Sachen/Computer/KIs/Webseiten/Firmen/Durchsagen bestehe ich darauf, dass ich gefälligst geSiezt werde!
- Ansonsten gilt: Wer mich im Internet Siezt den Sieze ich gnadenlos zurück.
- Ich stamme übrigens noch aus der Zeit im Usenet, in der das Sie die erste Beleidigungsform darstellte.  
  (Für die jüngeren: Im Usenet war man in den 1980ern grundsätzlich per-Du.  Mit dem Sie ging man im Disput dann auf Distanz.  Wo ist sie nur geblieben diese gute alte Streitkultur!)

Lizenz?

- Public Domain, CC0, CLL (= meine spezielle zum Copyright inkompatible Lizenz), egal
- Lies: Frei wie Freibier, Freie Rede oder freies Baby.
- Sobald das erste Baby ein Copyright trägt, ist die Menschheit endgültig am Ende.
