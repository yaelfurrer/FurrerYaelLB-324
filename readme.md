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
Erklären Sie hier, wie Sie das Passwort aus Ihrer lokalen `.env` auf Azure übertragen.