![Klassenmodell](https://github.com/Archi-Lab/fae-team-2-assoziierte-instanz/wiki/resources/asimodel.png)

### Building Blocks in Klassen umgesetzt:
* Assozierte Instanz - @Entity
  * Email - @Embeddable (used as @Embedded)
  * Passwort - @Embeddable (used as @Embedded)
  * Rolle - @Embeddable (used as @Embedded)
  * Telefonnummer - @Embeddable (used as @Embedded)
  * Username - @Embeddable (used as @Embedded)
  * Nachname - @Embeddable (used as @Embedded)
  * Vorname - @Embeddable (used as @Embedded)
  * List Dvps (@ManyToMany)
* Dementiell Veränderte Person - @Entity
  * Nachname - @Embeddable (used as @Embedded)
  * Vorname - @Embeddable (used as @Embedded)