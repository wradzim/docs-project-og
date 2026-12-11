# AI Music Profiler — audyt stacku

**Etap:** wstępny audyt na podstawie opisu prototypu; nie przeglądano jego kodu.  
**Wiadomo:** istnieje prototyp w Pythonie. Nie znamy frameworka, hostingu, sposobu przechowywania katalogu ani dokładnej znajomości technologii przez autorkę.

## Rekomendacja

**Nie przepisuj prototypu i nie dodawaj nowych usług przed walidacją.** Najpierw sprawdź, czy obecny Pythonowy prototyp można wykorzystać do ręcznego lub półautomatycznego testu jednego scenariusza. Jeśli trzeba, dodaj cienką warstwę webową w technologii, którą już zawiera prototyp. Nie wybieraj frameworka bez audytu istniejącego kodu.

## Minimalny wariant testowy

| Warstwa | Decyzja na teraz | Uzasadnienie |
|---|---|---|
| Interfejs | Zachować istniejący interfejs; ograniczyć do jednego scenariusza | Brak informacji, na czym prototyp jest zbudowany |
| Backend | Jeden Pythonowy monolit, jeśli obecny kod już to umożliwia | Mniej migracji i operacji dla solo deva |
| Dane | Mały katalog z potwierdzoną licencją albo makieta | Obecny dataset Kaggle ma licencję oznaczoną jako Unknown |
| Rekomendacja | Reguły/filtry w istniejącym kodzie; bez trenowania nowego modelu | Brak potrzeby dowodzenia „AI” przed walidacją |
| Baza danych | Bez bazy na test bez kont i historii | Uniknięcie kosztów oraz przetwarzania danych użytkowników |
| Logowanie | Bez konta w eksperymencie | Mniejsze tarcie i mniej danych osobowych |
| Integracje | Bez Spotify OAuth, preview i zapisu do playlist do czasu potwierdzenia zasad | API/warunki Spotify stanowią ryzyko opisane w [kill-the-idea.md](./kill-the-idea.md) |
| Monitoring | Proste anonimowe liczniki zdarzeń albo ręczny arkusz | Wystarczające dla małego testu |

## Ocena osi — jakościowa

- **Time-to-implement:** wysoki, jeśli można zachować obecny prototyp; nieznany bez przeglądu repozytorium kodu.
- **Operational burden:** niski dla testu lokalnego/concierge; wzrośnie przy publicznym katalogu i integracjach.
- **Cost scaling:** nieoceniony bez danych o API, hostingu i licencji; budżet 0 zł nie daje miejsca na niespodziewane koszty.
- **Developer familiarity:** Python jest już użyty, ale poziom samodzielności i framework są nieznane.

Nie podaję łącznego wyniku liczbowego, bo brak danych o frameworku, wdrożeniu i doświadczeniu technicznym.

## Czego nie budować na MVP

- Mikroserwisów, kolejki, Redis ani Kubernetes.
- Systemu kont, profili nastroju i historii wyszukiwania.
- Płatności, CRM, aplikacji mobilnej ani panelu administracyjnego.
- Nowego modelu AI lub importu większego zbioru przed wyjaśnieniem praw.
- Integracji produkcyjnej Spotify, dopóki dozwolone use case’y nie zostaną potwierdzone.

## Pytania techniczne

1. W jakim frameworku działa prototyp w Pythonie i gdzie jest jego repozytorium?
2. Czy prototyp działa lokalnie od wejścia tekstowego do wyniku bez ręcznego poprawiania danych?
3. Jakie dokładnie dane i model generują wynik, i na jakiej licencji?
4. Czy test wymaga publicznego wdrożenia, czy można obserwować użytkowników na Twoim komputerze?
5. Ile godzin tygodniowo możesz poświęcić na utrzymanie i debugowanie?

## [RISKS]

- Nieznany framework może zmienić rekomendację; nie wykonano audytu kodu.
- Publiczne wdrożenie z niezweryfikowanym katalogiem może naruszyć warunki użycia.
- Zależność od Spotify może wyłączyć kluczowy przepływ.
- Koszt darmowych planów hostingu i limitów usług może ulec zmianie; trzeba sprawdzić je przed wdrożeniem.
- Nawet bez kont trzeba uważać na logi i dane wpisywane przez użytkowników.

## Następny krok

Pokaż strukturę prototypu i potwierdź źródło danych; wtedy można ocenić, czy wystarczy mała zmiana w Pythonie. Jaki framework i katalog danych wykorzystuje obecny prototyp?
