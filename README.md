# شرح مختصر القدوري – Shaykh Adham al-Asimi – Transkripte

Automatische Transkripte der YouTube-Playlist
[شرح مختصر القدوري | الشيخ أدهم العاصمي](https://www.youtube.com/playlist?list=PLBYrhIQANPhHL9l1KbYzAtY37w5mb4sbM):
Unterricht im hanafitischen Fiqh anhand von *Mukhtasar al-Quduri* (al-Quduri), durch الشيخ أدهم العاصمي (Shaykh Adham al-Asimi), auf Arabisch; Erläuterung des Mukhtasar al-Quduri, beginnend mit Kitab al-Tahara.

- **146 Vorträge, rund 53.4 Stunden Audio (vollständig)**
- Transkribiert mit faster-whisper **large-v3** (Arabisch), Dezember 2026
- Nur für den privaten Gebrauch. Die Rechte an den Vorträgen liegen beim Sprecher bzw. Kanal.

## Aufbau

| Pfad | Inhalt |
|---|---|
| [INHALT.md](INHALT.md) | Alle Folgen in Playlist-Reihenfolge (Thema laut Videotitel), mit Links zu Text und Video |
| [vortraege/](vortraege/) | **Eine Datei pro Folge**, `vortraege/<nr>-….md` (Nummer = Playlist-Position). Durchsuchbar mit der GitHub-Suche. |
| [lesen/](lesen/) | Dieselben Texte in Sammeldateien zu je 20 Folgen zum Durchlesen |
| [rohdaten/](rohdaten/) | Unveränderte Whisper-Ausgabe pro Folge (JSON) mit Segment- und Wortzeiten |
| [werkzeuge/](werkzeuge/) | `transcribe.py` (Kaggle-Skript) und `repo-reihe.py` (erzeugt das Repo aus den Rohdaten) |
| [vortraege.json](vortraege.json) | Maschinenlesbare Liste: Playlist-Nr., Titel, Video-ID, Dauer, Datei, Rohdaten |
| [CLAUDE.md](CLAUDE.md) | Hinweise für Claude, wie Fragen zur Reihe beantwortet werden sollen |

Jeder Absatz beginnt mit einem Zeitstempel, der direkt zur Stelle im YouTube-Video springt.

Verwandte Repos desselben Lehrers: `al-lubab-1-adham-al-asimi`, `al-lubab-2-adham-al-asimi`, `sharh-al-quduri-adham-al-asimi`; hanafitisches Fiqh außerdem in `hidaya-mahmoud-dahla`.

## Entstehung

- Audio: yt-dlp, `-x --audio-format mp3 --audio-quality 5`
- Transkription: faster-whisper, Modell large-v3, `compute_type="float16"`, Kaggle mit 2× Tesla T4
- Parameter: `language="ar"`, `beam_size=5`, `word_timestamps=True`, `condition_on_previous_text=False`,
  `vad_filter=False`, kein `initial_prompt`, `temperature` Standard
- Whisper setzt im Arabischen kaum Satzzeichen; die Absätze werden daher meist nach 120 s umbrochen.
- Entfernt (nur in `vortraege/` und `lesen/`, nicht in `rohdaten/`): typische Whisper-Erfindungen in Stille
  wie „ترجمة نانسي قنقر“ und „اشتركوا في القناة“.

## Hinweise zur Qualität

- Automatisch erzeugt, nicht korrekturgelesen, ohne Vokalzeichen (Tashkil). Der vorgelesene Text,
  Namen, Fachbegriffe und Zitate sind gelegentlich fehlerhaft geschrieben.
- Automatisch geprüft: Wörter pro Minute, Lücken, `avg_logprob`, erfundene Schlusszeilen, Wiederholungen.
  Es wurde nichts angehört.
