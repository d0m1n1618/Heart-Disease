# Ocena ryzyka choroby serca modelem drzewa decyzyjnego

Projekt wykorzystuje zbiór `processed.cleveland.data` z bazy **UCI Heart Disease**.
Celem jest przewidywanie obecności choroby serca na podstawie danych medycznych pacjenta.

## Struktura projektu

- `01_heart_disease_project.ipynb` – notebook z pełną analizą krok po kroku
- `heart_disease_project.py` – wersja skryptowa analizy
- `requirements.txt` – potrzebne biblioteki
- `report_outline.md` – gotowy szkic opisu projektu do raportu
- `run_project.ps1` – pomocniczy skrypt PowerShell dla Windows

---

## Co robi projekt

1. Wczytuje zbiór `processed.cleveland.data`
2. Nadaje nazwy kolumnom
3. Zamienia `?` na braki danych
4. Tworzy zmienną binarną:
   - `0` – brak choroby
   - `1` – obecność choroby
5. Dzieli dane na zbiory treningowe i testowe
6. Trenuje:
   - Decision Tree
   - Random Forest
7. Porównuje modele metrykami:
   - accuracy
   - precision
   - recall
   - F1-score
   - ROC-AUC
8. Rysuje drzewo i ważność cech

---

## Uwaga metodologiczna

Kolumna `num` w oryginalnym zbiorze ma wartości `0, 1, 2, 3, 4`.
W tym projekcie została uproszczona do klasyfikacji binarnej:

- `0` -> brak choroby
- `1, 2, 3, 4` -> choroba obecna

To jest najczęściej stosowany wariant dla bazy Cleveland.

---

## Szybki start

Po aktywacji venv wystarczy:

```powershell
pip install -r requirements.txt
python heart_disease_project.py
```
