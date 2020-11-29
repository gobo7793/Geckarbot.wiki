Grundsätzlich gilt:
* Wer nicht mit dem Bot interagiert, über den werden keine Daten gespeichert.
* Es werden keine passiven Statistiken über Nutzungsverhalten o.ä. geführt. Wir sind hier nicht die Werbemafia.
* Löschen heißt löschen. Hier wird nichts "als gelöscht markiert", "für spätere Auswertung aufbewahrt" o.ä.
* Userdaten werden grundsätzlich nur in Form der User-ID oder Nachrichteninhalte gespeichert.

Hier eine Liste, welche Botfunktion wann welche Daten speichert.
* `!bugscore <user>`: Speichert die User-ID und erhöht den Bugscore-Zähler.
* `!cmd add`: Beim Hinzufügen von Custom CMDs wird die User-ID des Erstellers des Kommandos (nicht bei später hinzugefügten Ausgabetexten) gespeichert, damit dieser das Kommando bzw. Ausgabetexte via `!cmd del` löschen bzw. verwalten kann. Die User-ID wird zudem genutzt, um via `!cmd info` den Ersteller auszugeben.
* `!complain`: Die Feedbackfunktion des Bots speichert User-ID, Link zur Feedback-Nachricht (für Kontext) und Inhalt der Feedback-Nachricht. Feedbacks werden i.d.R. unregelmäßig von Botmastern oder Admins gelöscht, wenn diese abgearbeitet werden. Bei der Löschung werden genannte Daten restlos gelöscht.
* `!disable`: Diese (Admin)-Funktion speichert die User-IDs von geblockten Usern und von Usern, für die bestimmte Commands geblockt sind. Genutzt werden die Daten, um bei der Ausführung eines Kommandos zu prüfen, ob der jeweilige User oder Kommando geblockt sind. Wenn Blockierungen mittels `!enable` wieder gelöscht werden, werden auch dazugehörige User-IDs gelöscht.
* `!dsc set host`: Speichert die User-ID des als Host gesetzten Users, damit dieser via `!dsc` bzw. `!dsc info` als Host ausgegeben werden kann.
* `!fantasy set organizator` und `!fantasy set add`: Speichern die User-IDs des Organisators aller Fantasy-Football-Aktivitäten und die jeweiligen Commissioner der Ligen.
* `!fantasy set credentials`: Speichert die Credentials eines registrierten Users auf ESPN in Form der Inhalte der Cookies `swid` und `espn_s2`. Notwendig um auf die Daten privater ESPN-Ligen zugreifen zu können.
* `!kwiss ranked`: Speichert die User-ID aller teilnehmenden Spieler sowie ihre momentane Ladder-Punktzahl.
* `!remindme`: Speichert die User-ID und Nachricht des Users, der einen Reminder gestellt hat. Außerdem werden der Channel, in dem der Reminder erstellt wurde, und die Uhrzeit gespeichert, an denen der User erinnert werden soll. Bei abgelaufenen Remindern werden die Daten restlos gelöscht.
* `!spaetzle user`: Speichert die User-ID und den zugeordneten Spätzle-Teilnehmer.

Dinge, die ausdrücklich _keine_ Userdaten speichern (aber vielleicht den Anschein erwecken, sie würden es tun):
* `!role` bzw. das Rollenmanagement via Reactions. Hier werden ausschließlich die IDs der Rollen sowie ihre jeweiligen Emojis und IDs ihrer Modrollen gespeichert. Die weitere Speicherung, welcher User welche Rolle hat, wird ausschließlich von Discord selbst übernommen. Der Bot führt lediglich die Zuweisung der Rollen aus, speichert die User-ID dabei jedoch nicht.

Unabhängig hiervon gelten weiterhin die [Nutzungsbedingungen](https://discord.com/new/terms) und die [Datenschutzerklärung](https://discord.com/new/privacy) von Discord selbst.