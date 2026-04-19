# Ocena ryzyka choroby serca modelem drzewa decyzyjnego

Projekt wykorzystuje zbiór `processed.cleveland.data` z bazy **UCI Heart Disease**.
Celem jest przewidywanie obecności choroby serca na podstawie danych medycznych pacjenta.

## Struktura projektu

- `01_heart_disease_project.ipynb` – notebook z pełną analizą krok po kroku
- `heart_disease_project.py` – wersja skryptowa analizy
- `requirements.txt` – potrzebne biblioteki
- `report_outline.md` – gotowy szkic opisu projektu do raportu
- `run_project.ps1` – pomocniczy skrypt PowerShell dla Windows

## Gdzie umieścić dane

Skopiuj plik `processed.cleveland.data` do tego samego folderu co notebook i skrypt,
albo popraw ścieżkę w zmiennej `DATA_FILE`.

---

## Instrukcja krok po kroku – Windows + VS Code

### 1. Otwórz folder projektu w VS Code

Najlepiej miej w jednym folderze:
- `processed.cleveland.data`
- pliki z tego projektu

### 2. Utwórz środowisko virtualenv

W terminalu PowerShell:

```powershell
python -m venv .venv
```

### 3. Aktywuj środowisko

```powershell
.\\.venv\\Scripts\\Activate.ps1
```

Jeżeli PowerShell blokuje skrypty, uruchom jednorazowo:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Potem ponownie:

```powershell
.\\.venv\\Scripts\\Activate.ps1
```

### 4. Zainstaluj biblioteki

```powershell
pip install --upgrade pip
pip install -r requirements.txt
```

### 5. Dodaj kernel do Jupytera

```powershell
python -m ipykernel install --user --name heart-project --display-name "Python (.venv) heart-project"
```

### 6. Uruchom Jupyter Notebook

```powershell
jupyter notebook
```

albo w VS Code:
- otwórz plik `01_heart_disease_project.ipynb`
- wybierz kernel **Python (.venv) heart-project**

### 7. Uruchom analizę

Masz dwie opcje:

#### Opcja A – notebook
Otwórz `01_heart_disease_project.ipynb` i uruchamiaj komórki po kolei.

#### Opcja B – skrypt
W terminalu:

```powershell
python heart_disease_project.py
```

Wyniki i wykresy pokażą się w konsoli oraz w osobnych oknach matplotlib.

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
