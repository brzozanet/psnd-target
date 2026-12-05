# PSND Target [brzozanet]

Wskaźnik **PSND Target [brzozanet]** dla TradingView, napisany w Pine Script v6, określa oczekiwany poziom ceny dla bieżącego dnia handlowego według strategii PSND.

Wskaźnik jest przeznaczony przede wszystkim do rynku Forex i innych rynków, na których występuje przerwa sesyjna w weekendy. Nie rysuje celu dla soboty i niedzieli, a następny poziom po weekendzie jest wyliczany z ostatniego dnia handlowego.

## Działanie wskaźnika

Wskaźnik analizuje dane poprzedniego dnia handlowego i przenosi wynik do dnia aktualnego:

1. Pobiera otwarcie, minimum i maksimum poprzedniego dnia handlowego.
2. Oblicza poziom docelowy według wzoru:

   `Cel = Low poprzedniego dnia + (High poprzedniego dnia - Open poprzedniego dnia)`

3. Rysuje poziom celu na wykresie dla aktualnego dnia handlowego.
4. Linia pozostaje aktywna do północy bieżącego dnia w ustawionej strefie czasowej albo do momentu dotknięcia poziomu przez cenę.
5. Po zrealizowaniu celu linia i dymek zmieniają kolor z żółtego na zielony.
6. Dymek pokazuje cenę celu oraz status `ZREALIZOWANY`, jeśli cena dotknęła poziomu.

Przykład: w piątek wskaźnik analizuje dane czwartku i wylicza cel dla bieżącego dnia, czyli piątku.

Po weekendzie wskaźnik pomija sobotę i niedzielę. Na przykład w poniedziałek dane pomiarowe pochodzą z ostatniego poprzedzającego dnia handlowego, czyli piątku.

## Interpretacja

Linia reprezentuje poziom cenowy wyliczony przez wskaźnik według strategii PSND. Dymek umożliwia szybkie odczytanie dokładnej ceny celu oraz informacji o jego realizacji w bieżącej sesji.

Wskaźnik nie generuje sygnałów kupna ani sprzedaży, nie daje gwarancji osiągnięcia celu i nie podejmuje decyzji transakcyjnych za użytkownika.

## Funkcja i przeznaczenie

Wskaźnik ma wyłącznie funkcję informacyjną, wspierającą i ułatwiającą analizę techniczną według strategii PSND. Ma pomóc w zaznaczaniu poziomu ceny na wykresie i obserwacji jego realizacji.

Nie należy traktować poziomu wskazanego przez wskaźnik jako gwarancji ruchu rynku lub jednoznacznej rekomendacji inwestycyjnej.

## Ustawienia

### Dzień

- **Strefa czasowa IANA** - domyślnie `Europe/Warsaw`; można użyć innej strefy, np. `Etc/UTC`, `America/New_York` lub `Asia/Tokyo`.

### Linia celu

- **Kolor linii** - domyślnie żółty; kolor przed zrealizowaniem celu.
- **Kolor po zrealizowaniu** - domyślnie zielony.
- **Grubość linii** - zakres od 1 do 5.
- **Styl linii** - ciągła, kreskowana lub kropkowana; domyślnie kropkowana.

### Etykieta

- **Pokazuj etykietę celu** - włącza lub wyłącza dymek celu.
- **Wielkość tekstu** - bardzo mała, mała, normalna, duża lub bardzo duża; domyślnie normalna.

## Instalacja

1. Otwórz TradingView i przejdź do edytora Pine.
2. Skopiuj zawartość pliku `PSND Target.pine`.
3. Wklej skrypt do edytora Pine.
4. Dodaj wskaźnik do wykresu przyciskiem **Dodaj na wykres**.
5. W ustawieniach wskaźnika wybierz strefę czasową i dostosuj wygląd linii oraz etykiety.

## Dostosowanie

Główne elementy można zmieniać w ustawieniach wskaźnika:

- strefę czasową,
- kolor linii przed realizacją,
- kolor linii i dymku po realizacji,
- grubość i styl linii,
- widoczność i wielkość dymku.

## Ograniczenia i ryzyko

Wskaźnik działa w oparciu o dane otwarcia, maksimum i minimum dostępnych na wykresie świec. Wyniki mogą się różnić w zależności od instrumentu, interwału, źródła danych, strefy czasowej i specyfiki sesji.

Żadna strategia nie ma 100% skuteczności. Każda metoda analizowania rynku może generować zarówno trafne, jak i błędne przewidywania.

Jako autor wskaźnika nie biorę żadnej odpowiedzialności za jakiekolwiek ewentualne straty finansowe wynikłe z jego używania. Użytkownik ponosi pełną odpowiedzialność za własne decyzje, zarządzanie ryzykiem i wszelkie działania na rynku.
