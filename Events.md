# Events für die assoziierte Instanz

## Bezugsperson Topic
![Events_AsI_Topic_Bezugsperson_v01](https://github.com/Archi-Lab/fae-team-2-assoziierte-instanz/wiki/resources/events/Events_MS_AsI_Topic_Bezugsperson.png)
Event informiert über geänderte Daten zu einer Bezugsperson, wird von externen Domänen gebraucht.

## DVP Topic
![Events_AsI_Topic_DVP_v01](https://github.com/Archi-Lab/fae-team-2-assoziierte-instanz/wiki/resources/events/Events_MS_AsI_Topic_DVP.png)
Event informiert über geänderte Daten zu einer DVP, wird für die Zuordnung DVP-AsI gespeichert.

## Entwicklungsstand
* Producer und Consumer funktionieren
* Producer


      {
      "payload": {
        "id": 1,
        "username": {
          "name": "Hans Wurst"
        },
        "rolle": "BEZUGSPERSON",
        "passwort": {
          "passwort": "hunter1"
        },
        "email": {
          "email": null
        },
        "telefonnummer": {
          "nummer": "1234567890"
        },
        "dvps": null
      },
      "id": 0,
      "time": "2019-01-11T03:04:13.9412336+01:00",
      "type": "asi-created",
      "version": 0,
      "key": "1"
      }
