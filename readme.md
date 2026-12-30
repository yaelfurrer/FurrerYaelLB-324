# LB 324

## Aufgabe 2
Abhängigkeiten und `pre-commit` installieren:
```
pip install -r requirements.txt
pip install pre-commit
```

Hooks für commit und push installieren:
```
python -m pre_commit install --hook-type pre-commit --hook-type pre-push
```

Danach wird der Code bei jedem `git commit` mit black formatiert und bei jedem `git push` mit pytest getestet.

## Aufgabe 4
Die Applikation läuft unter: https://furreryaellb-324-f0dwd2a6bhc4ebez.austriaeast-01.azurewebsites.net/

Das Passwort aus der `.env` wird nicht auf github geladen, sondern manuell auf Azure eingetragen:
1. Im Azure Portal die Web App öffnen.
2. Unter Settings auf Environment variables klicken.
3. Unter App settings auf Add klicken.
4. Bei Name `PASSWORD` und bei Value das Passwort eingeben.
5. Apply klicken um die Variabel hinzuzufügen, dann nochmals Apply um zu speichern. Die Applikation wird dann neu gestartet.