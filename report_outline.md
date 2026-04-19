# Szkic raportu

## Tytuł
Ocena ryzyka choroby serca modelem drzewa decyzyjnego na podstawie danych medycznych

## Cel projektu
Celem projektu jest budowa modelu klasyfikacyjnego przewidującego obecność choroby serca na podstawie danych medycznych pacjenta oraz ocena skuteczności metod opartych na drzewach decyzyjnych.

## Hipoteza badawcza
Model drzewa decyzyjnego pozwala na skuteczną klasyfikację obecności choroby serca, a metody zespołowe oparte na drzewach mogą osiągać lepsze wyniki niż pojedyncze drzewo.

## Dane
W projekcie wykorzystano zbiór `processed.cleveland.data` pochodzący z bazy UCI Heart Disease. Zbiór zawiera 303 obserwacje i 14 kolumn. Ostatnia kolumna `num` opisuje obecność choroby serca. Na potrzeby projektu zmienną celu sprowadzono do klasyfikacji binarnej:
- 0 – brak choroby,
- 1 – obecność choroby.

## Etapy realizacji
1. Wczytanie danych i nadanie nazw kolumn.
2. Identyfikacja braków danych.
3. Utworzenie zmiennej binarnej `target`.
4. Podział na zbiór treningowy i testowy.
5. Trenowanie modelu drzewa decyzyjnego.
6. Porównanie z modelem Random Forest.
7. Ocena jakości klasyfikacji.
8. Interpretacja ważności cech i wizualizacja drzewa.
9. Sformułowanie wniosków.

## Przykładowe wnioski do uzupełnienia
- Model drzewa decyzyjnego umożliwia interpretowalną klasyfikację pacjentów.
- Najważniejsze cechy to zwykle parametry związane z bólem w klatce piersiowej, liczbą naczyń, wynikiem badania thal oraz parametrami wysiłkowymi.
- Random Forest często daje stabilniejsze wyniki niż pojedyncze drzewo.
