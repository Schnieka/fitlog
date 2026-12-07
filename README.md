# fitlog

Trainingskarte fürs Gym: zwei Einheiten (A/B) mit je zehn Übungen, Gewichte per − / +,
Anleitung mit Bildern pro Übung und ein kurzer Verlauf der letzten Trainings.

- `index.html`: die ganze App (HTML, CSS, JS in einer Datei) mit vier Bereichen: Logbuch, Fasten, Training, Entwicklung
- `img/`: Übungsbilder (Start- und Endposition)

Läuft als Claude-Artefakt. Dort werden die Daten in der Cloud gespeichert, sonst lokal im Browser.
Zum lokalen Ansehen: `python3 -m http.server` im Repo starten und `http://localhost:8000` öffnen.

Übungsbilder und Anleitungen: Exercise data by [RepDB](https://repdb.co).
