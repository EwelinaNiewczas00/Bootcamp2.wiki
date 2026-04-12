# 🐍 Python & Data Science - Kompaktowy Cheat Sheet

<details>
<summary><b>1. Podstawy, Zmienne i Stringi</b></summary>

Python wykorzystuje dynamiczne typowanie, co oznacza, że typ zmiennej (`int`, `float`, `str`, `bool`) określany jest automatycznie na podstawie wartości [1, 2].
- **Operatory arytmetyczne:** Możesz wykonywać obliczenia używając `+`, `-`, `*`, `/`, `//` (dzielenie całkowite), `%` (modulo) oraz `**` (potęgowanie) [3-5].
- **Operatory logiczne:** Zamiast symboli używa się słów kluczowych `and`, `or`, `not` [6, 7].
- **Formatowanie f-strings:** To najlepsza i najszybsza metoda łączenia tekstów, pozwalająca na zaawansowane formatowanie wewnątrz nawiasów, np. `f"Accuracy: {accuracy:.2%}"` [8].
- **Metody stringów:** Łańcuchy znaków są niemutowalne, a do ich czyszczenia i transformacji używamy m.in. `.strip()`, `.split()`, `.replace()`, `.lower()` oraz metody `.join()` do łączenia list w jeden tekst [9-12].

</details>

<details>
<summary><b>2. Kolekcje Danych</b></summary>

- **Listy (`list`):** Są to mutowalne, uporządkowane sekwencje danych [13]. Możesz na nich operować używając metod takich jak `.append()`, `.extend()`, `.insert()`, `.remove()`, `.pop()` czy `.sort()` [14-17]. Fragmenty list wycina się za pomocą operacji slicing `[start:stop:step]` [18, 19].
- **Słowniki (`dict`):** To mutowalne zbiory przechowujące unikalne pary klucz-wartość [20]. Dostęp do wartości jest najbezpieczniejszy przez metodę `.get()`, a iteracja po parach odbywa się za pomocą metody `.items()` [21-23].
- **Zbiory (`set`):** Przechowują wyłącznie unikalne elementy i oferują niezwykle szybkie sprawdzanie przynależności z użyciem słowa `in` [24, 25]. Pozwalają na operacje matematyczne takie jak suma `|`, przecięcie `&` i różnica `-` [26, 27].
- **Krotki (`tuple`):** Są uporządkowanymi, ale całkowicie niemutowalnymi sekwencjami [28]. Często używa się ich przy zwracaniu wielu wartości z funkcji poprzez tzw. unpacking, np. `x, y = krotka` [29].

</details>

<details>
<summary><b>3. Logika, Pętle i Idiomy</b></summary>

- **Instrukcje warunkowe:** Przepływ kodu kontroluje się blokami `if warunek:`, `elif:`, oraz `else:` [30, 31].
- **Pętle:** Operacje powtarzalne automatyzuje się pętlą `for element in sekwencja` (często w połączeniu z funkcją `range()`) lub pętlą `while warunek` [32, 33]. Do awaryjnego sterowania iteracją służą polecenia `break` (natychmiastowe wyjście z pętli) oraz `continue` (przejście do kolejnego kroku) [34-36].
- **Comprehensions:** To najszybszy i wysoce idiomatyczny sposób generowania kolekcji w jednej linii [37, 38]. Składnia dla list to `[x**2 for x in liczby if x > 0]` [39, 40], dla słowników tworzy się konstrukcję `{klucz: wartosc for ...}` [41], a dla zbiorów `{x for x in ...}` [42].

</details>

<details>
<summary><b>4. Funkcje i Lambda</b></summary>

- **Definiowanie funkcji:** Służy do unikania powielania powtarzalnego kodu i wykorzystuje strukturę `def nazwa(argument, domyślny=10):`, którą warto opisywać blokiem docstring [43-45].
- **Funkcje Lambda:** Są to anonimowe, zwięzłe i jednolinijkowe funkcje, definiowane poprzez słowo kluczowe `lambda`, np. `lambda x: x * 2` [46, 47].
- **Aplikowanie funkcji:** Lambdy wyjątkowo często stosuje się jako argument funkcji `map()` do transformacji danych oraz funkcji `filter()` do ich szybkiego selekcjonowania [48, 49].

</details>

<details>
<summary><b>5. NumPy - Szybkie Obliczenia Wektorowe</b></summary>

NumPy opiera się na wydajnych operacjach wektorowych napisanych w języku C, co czyni go 10-100x szybszym od pętli w samym Pythonie [50].
- **Tworzenie macierzy:** Tablice numeryczne generuje się m.in. poleceniami `np.array()`, `np.zeros()`, `np.ones()`, `np.arange()` czy `np.linspace()` [50-53].
- **Właściwości:** Strukturę danych sprawdzisz przez przydatne atrybuty `.shape` (wymiary tablicy) oraz `.ndim` (liczba wymiarów) [52].
- **Indeksowanie:** Wycinanie (slicing) zwraca w bibliotece NumPy jedynie lekki dla pamięci *widok* danych, a nie ich sklonowaną kopię [54]. Bardzo użyteczne jest tzw. boolean indexing do odfiltrowywania danych, np. `arr[arr > 10]` [55-57].
- **Agregacje i Broadcasting:** Funkcje matematyczne takie jak `np.mean()` czy `np.max()` operują po wyznaczonych osiach `axis=0` lub `axis=1` [58-61]. Ponadto, NumPy wykorzystuje tzw. *broadcasting*, czyli mechanizm wirtualnego rozciągania małych tablic do rozmiaru większych w locie (np. skalara do macierzy) [62, 63].

</details>

<details>
<summary><b>6. Pandas I - Wczytywanie i Czyszczenie Danych</b></summary>

- **Struktury podstawowe:** W Pandas tabela główna nazywa się `DataFrame`, podczas gdy jej pojedyncze kolumny to obiekty `Series` [64, 65].
- **Eksploracja:** Dane importujemy przez `pd.read_csv()`, badając je następnie wywołaniami `.head()`, `.info()` oraz `.describe()` [66, 67]. Dla dużych plików, w celu redukcji obciążenia pamięci, stosuje się ładowanie porcjami używając `chunksize` lub ogranicza dane przez `usecols` [68, 69].
- **Selekcja i filtrowanie:** Służą do tego wyrażenia logiczne (boolean indexing), czytelna metoda `.query()` oraz filtry oparte na pozycjach `.iloc[]` i etykietach `.loc[]` [70-72].
- **Brakujące dane (NaN):** Można je mapować poleceniem `.isnull().sum()`, a w dalszej kolejności usuwać funkcją `.dropna()` lub zaawansowanie uzupełniać przy pomocy `.fillna()` i `.interpolate()` [73-77].

</details>

<details>
<summary><b>7. Pandas II - Grupowanie i Feature Engineering</b></summary>

- **Mechanizm GroupBy:** Służy do analiz bazujących na podejściu "split-apply-combine", grupując całe sekwencje danych, np. `df.groupby('Klasa')['Cena'].mean()` [78, 79].
- **Agg vs Transform:** Funkcja `.agg()` podsumowuje każdą z grup w jedną zagregowaną wartość statystyczną [80, 81]. Alternatywna opcja `.transform()` zachowuje jednak oryginalną liczbę wierszy i dodaje zredukowaną statystykę wzdłuż całej osi tabeli [81, 82].
- **Kategoryzacja (Binning):** Narzędzia `pd.cut()` oraz `pd.qcut()` konwertują ciągłe wartości numeryczne (np. wiek) na kategoryczne "kubełki" lub dedykowane grupy, co ułatwia pracę algorytmom [83, 84].
- **Ekstrakcja Czasu:** Z formatów "datetime" bardzo łatwo buduje się kolumny wyciągając konkretne składowe za pomocą wbudowanych atrybutów: `.dt.year`, `.dt.month` czy `.dt.dayofweek` [85].

</details>