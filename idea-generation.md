# AI Music Profiler — generowanie wariantów pomysłu

**Procedura:** idea-generation  
**Etap:** eksploracja; warianty nie są zweryfikowanymi produktami.  
**Kontekst:** istnieje prototyp w Pythonie, test suwaków ze studentami i jeden opis użycia przy krótkim treningu. Produkt ma być bezpłatny, po angielsku i globalny; budżet wynosi 0 zł. Nie ma dostępu do dotychczasowych testerów ani potwierdzonego kanału pozyskania.

Ponieważ wybrany pomysł już istnieje, poniższe propozycje są wariantami problemu muzycznego, a nie rekomendacją budowania ośmiu produktów.

## Warianty do sprawdzenia

| # | Nazwa i one-liner | Odbiorca / zadanie | Dlaczego może być lepszym testem | Monetyzacja — hipoteza | Przewaga solo deva / ograniczenie |
|---:|---|---|---|---|---|
| 1 | **One-song mood finder** — znajdź jeden nowy utwór do aktualnego nastroju | Słuchacz, który nie umie wyszukać muzyki samym tytułem lub gatunkiem | To obecny pomysł; można porównać wynik z obecnym sposobem użytkownika | Brak na etapie testu; później do sprawdzenia | Istniejący prototyp; brak dowodu, że prompt poprawia trafność |
| 2 | **Workout track picker** — wybierz utwór do krótkiego treningu | Osoby szukające muzyki przed treningiem | Najbardziej konkretny przypadek z rozmowy; łatwiej zdefiniować kontekst niż „dowolny nastrój” | Hipoteza: darmowy produkt lub płatne funkcje dopiero po wykazaniu powrotów | Jeden scenariusz upraszcza interfejs; pojedyncza anegdota nie potwierdza segmentu |
| 3 | **Similar-sound discovery** — opisz znane brzmienie i odkryj podobnego wykonawcę | Słuchacze znający preferowany utwór lub artystę | Testuje odkrywanie nowości, nie interpretację emocji | Hipoteza: płatne limity wyszukiwań; brak dowodu WTP | Można porównać z ręcznym wyszukiwaniem; wymaga legalnego katalogu |
| 4 | **Focus-session selector** — znajdź muzykę do konkretnej sesji nauki | Studenci szukający tła do nauki | Segment jest potencjalnie osiągalny przez społeczności uczelniane; trzeba zweryfikować częstotliwość problemu | Hipoteza: sponsoring lub płatna wersja; na razie nieuzasadnione | Możliwy dostęp do respondentów, ale nie wiadomo, czy obecni testerzy pasują do segmentu |
| 5 | **Mood-to-track concierge** — ręcznie dobierz utwór na podstawie krótkiego opisu | Osoby gotowe opisać sytuację zamiast używać suwaków | Najtańszy test bez budowania modelu: ręczna selekcja pokaże, czy wynik ma wartość | Brak przychodu w teście; później ocena gotowości do płacenia | Pozwala zweryfikować problem bez automatyzacji; ręczna obsługa nie skaluje |
| 6 | **Slider-based sound explorer** — pokaż, jak zmiana cech wpływa na propozycję | Użytkownicy zainteresowani świadomym sterowaniem brzmieniem | Sprawdza, czy suwaki pomagają, czy tylko zwiększają tarcie | Hipoteza: bezpłatne narzędzie edukacyjne; niepotwierdzone | Funkcja już istnieje w prototypie; atrakcyjność suwaków nie dowodzi powrotów |
| 7 | **Music prompt notebook** — zapisuj opisy muzyki, które doprowadziły do trafnego utworu | Osoby wielokrotnie szukające muzyki w podobnych sytuacjach | Sprawdza, czy historia i powtarzalność są ważniejsze niż pojedyncza rekomendacja | Hipoteza: wersja premium z historią; ryzyko niskiej częstotliwości użycia | Prosty eksperyment po walidacji retencji; przechowywanie historii zwiększa obowiązki prywatności |
| 8 | **Music discovery tool for instructors** — przygotuj utwory do zajęć lub krótkich bloków treningowych | Instruktorzy prowadzący zajęcia ruchowe | Potencjalny węższy płatnik niż „każdy słuchacz”; wymaga osobnych wywiadów B2B | Hipoteza: opłata za narzędzie/playlistę; niepotwierdzone | Jedna persona może ułatwić dystrybucję; mogą wejść prawa do publicznego odtwarzania |

## Wstępny filtr solo-dev

- **Najmniejszy test:** wariant 5 — ręczny concierge dla jednego kontekstu, bez konta, API i modelu.
- **Najbardziej konkretny trop:** wariant 2 — trening, ponieważ pojawił się w jednym opisanym epizodzie.
- **Największe ryzyko:** wszystkie warianty zależne od katalogu/preview mogą być niewykonalne bez potwierdzonych praw.
- **Nie wybieraj jeszcze wariantu na podstawie atrakcyjności.** Zbierz historie ostatniego rzeczywistego wyszukiwania muzyki.

## Dokładne pytania

1. Który z opisanych kontekstów zdarzył się Tobie lub testerowi w ostatnich 7 dniach? Opisz ostatni konkretny przypadek.
2. W którym wariancie potrafisz dotrzeć do co najmniej 5 osób z takim problemem bez płatnych reklam?
3. Czy chcesz rozwiązywać problem słuchacza, czy znaleźć płatnika B2B, np. instruktora?
4. Czy ręczne dobranie 10 rekomendacji dla testerów byłoby akceptowalnym testem przed automatyzacją?
5. Czy licencja danych pozwala na publiczne wykorzystanie choć jednego z tych wariantów?

## [RISKS]

- Warianty są hipotezami, nie wynikami badań; poza jednym przykładem nie ma dowodów na ich popyt.
- „Globalni słuchacze” to za szeroka grupa do skutecznej dystrybucji.
- Pomysł może pozostać funkcją większej platformy muzycznej, a nie samodzielnym produktem.
- Niewyjaśnione prawa do katalogu i audio mogą zablokować wszystkie warianty z realnymi utworami.

## Następny krok

Wybierz maksymalnie 2 warianty i porównaj je w [ice-ranking.md](./ice-ranking.md). Który wariant możesz przetestować z prawdziwymi użytkownikami w ciągu najbliższych 7 dni?
