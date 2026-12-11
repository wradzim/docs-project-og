# AI Music Profiler — analiza zasobów

**Etap:** szacunek planistyczny dla walidacji, nie harmonogram wykonawczy.  
**Ograniczenia znane z rozmowy:** budżet 0 zł, prototyp w Pythonie, produkt planowany jako bezpłatny i globalny. Liczba godzin tygodniowo, termin i dostęp do użytkowników nie są ustalone.

## Zakres oszacowania

Najpierw szacowany jest **test walidacyjny bez publicznego katalogu Spotify**. Produkcyjne MVP może wymagać dodatkowego czasu i kosztów praw/licencji, których nie da się obecnie oszacować.

| Zadanie | Szacunek czasu | Zależność / uwaga |
|---|---:|---|
| Spisanie źródeł danych, modeli i warunków użycia | 3–8 h | Nie zastępuje opinii prawnej ani zgody dostawcy |
| Rekrutacja i 5–10 rozmów discovery | 6–12 h | Kanał rekrutacji nieustalony; czas oczekiwania nieujęty |
| Uproszczenie prototypu do jednego scenariusza | 8–20 h | Zależy od stanu i frameworka obecnego kodu |
| Test concierge/makiety z użytkownikami | 5–10 h | Nie wymaga produkcyjnego odtwarzania |
| Podsumowanie wyników i decyzja | 3–5 h | Po zebraniu rzeczywistych obserwacji |
| **Razem — walidacja** | **25–55 h** | Szacunek roboczy; dodaj 20–30% bufora |

Orientacyjny plan z buforem: **30–72 h własnego czasu**. To nie jest obietnica terminu; zależy od rekrutacji i stanu prototypu.

## Budżet i runway

- **Dostępny budżet:** 0 zł według deklaracji.
- **Koszt walidacji:** może wynieść 0 zł gotówkowego, jeśli użyjesz własnych narzędzi i nie kupujesz danych/usług; nie uwzględnia wartości własnego czasu.
- **Koszt licencjonowanego katalogu, hostingu i legalnej konsultacji:** nieustalony. Nie należy wpisywać 0 zł jako gwarantowanego kosztu.
- **Runway:** nie można policzyć bez miesięcznego budżetu, planu utrzymania i potwierdzonych cen źródeł.
- **Break-even:** obecnie niemożliwy do wyliczenia — nie ma ceny, płatnika ani kosztu na użytkownika.

## Integracje i krytyczność

| Zależność | Krytyczność dla testu | Krytyczność dla produktu | Ryzyko |
|---|---|---|---|
| Legalne źródło metadanych/utworów | Krytyczne, jeśli testuje się realny wynik; można zastąpić makietą w badaniu problemu | Krytyczne | Licencja obecnego zbioru Kaggle jest nieznana |
| Spotify API, preview i zapis | Niepotrzebne do pierwszego wywiadu/testu concierge | Potencjalnie krytyczne dla pierwotnego planu | Zgodność i status endpointów do potwierdzenia |
| Hosting | Opcjonalny dla lokalnego testu | Potrzebny dla publicznej aplikacji | Darmowy plan nie jest gwarantowany ani wyceniony tutaj |
| Logowanie/baza danych | Niepotrzebne do testu bez historii | Opcjonalne dopiero po potwierdzeniu powrotów | Zwiększa tarcie i obowiązki prywatności |
| Płatności | Niepotrzebne | Niepotrzebne przed WTP | Brak wybranego modelu i płatnika |

## Plan 30/60/90 dni — jeśli czas na to pozwala

- **Dni 1–30:** wywiady, sprawdzenie licencji i wąskiego segmentu.
- **Dni 31–60:** tylko jeśli istnieje dozwolone źródło — test jednego przepływu i oceny trafności.
- **Dni 61–90:** decyzja na podstawie powrotów, zachowań i kosztu; zatrzymać lub pivotować, jeśli brakuje dowodu.

Terminy są przykładowym podziałem, nie potwierdzonym harmonogramem.

## Dokładne pytania

1. Ile godzin tygodniowo możesz realnie przeznaczyć na projekt przez następne 8 tygodni?
2. Czy terminem jest prezentacja/portfolio, czy publiczny launch?
3. Czy możesz skontaktować się z 5–10 byłymi testerami lub inną grupą docelową?
4. Czy masz dokument licencji zbioru i modelu użytego w prototypie?
5. Czy budżet 0 zł jest twardym limitem także dla katalogu, hostingu i konsultacji prawnej?

## [RISKS]

- Estymacja nie uwzględnia nieznanego stanu kodu ani czasu oczekiwania na zgodę/licencję.
- Budżet 0 zł może uniemożliwić legalny katalog lub publiczne wdrożenie.
- Rekrutacja użytkowników jest niepewna i może być większym ograniczeniem niż development.
- Przy braku płatnika nie ma podstaw do obliczenia rentowności.
- Dodatkowe funkcje Spotify mogą rozszerzyć zakres, koszt i ryzyko poza możliwości solo projektu.

## Następny krok

Najpierw ustal tygodniowy limit czasu i możliwość rekrutacji; dopiero potem zamień szacunki w plan. Ile godzin tygodniowo możesz przeznaczyć na walidację?
