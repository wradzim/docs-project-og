# AI Music Profiler — wstępny ranking ICE

**Etap:** wstępna ocena jednej hipotezy, nie ranking potwierdzonych pomysłów.  
**Idea:** bezpłatne narzędzie proponuje jeden utwór pasujący do nastroju lub sytuacji, początkowo w jednym wąskim kontekście i na legalnym źródle.

```json
{
  "idea": "Narzędzie proponujące jeden nowy, legalnie dostępny utwór do konkretnej sytuacji użytkownika.",
  "impact": 5,
  "confidence": 2,
  "ease": 6,
  "ice_score": 6.0,
  "priority": "Low",
  "rationale": [
    "Impact 5/10: problem może poprawiać odkrywanie muzyki, ale nie znamy częstotliwości ani kosztu obecnego obejścia.",
    "Confidence 2/10: dostępny jest prototyp, test suwaków i jeden opis przypadku; brak pomiaru trafności, powrotów i gotowości do płacenia.",
    "Ease 6/10: mały test bez logowania jest wykonalny, ale prawa do katalogu, audio i integracji nie są potwierdzone."
  ],
  "top_assumptions": [
    "Użytkownicy często szukają utworu do określonej sytuacji i są niezadowoleni z obecnych metod.",
    "Opis nastroju plus kilka cech poprawia trafność względem zwykłej playlisty lub wyszukiwarki.",
    "Istnieje źródło danych i audio dopuszczające planowany sposób prezentacji oraz rekomendacji.",
    "Użytkownik poprosi o kolejny utwór lub wróci, mimo że produkt ma być darmowy."
  ],
  "recommended_next_steps": [
    {
      "action": "Przeprowadzić 5 rozmów o ostatnim rzeczywistym szukaniu muzyki w jednym kontekście; nie pokazywać pomysłu przed opisem zachowania.",
      "time_estimate": "1 tydzień",
      "cost_estimate": "0 zł kosztu gotówkowego przy rekrutacji z własnej sieci; czas własny nieujęty"
    },
    {
      "action": "Sprawdzić warunki użycia źródła danych i odtwarzania; jeśli nie są jasne, wykonać test na makiecie lub danych z potwierdzoną licencją.",
      "time_estimate": "1–3 dni na wstępny przegląd; czas uzyskania formalnego potwierdzenia nieznany",
      "cost_estimate": "Nieustalony; nie zakładać, że legalne źródło będzie bezpłatne"
    },
    {
      "action": "Porównać concierge test z obecnym sposobem użytkownika i zmierzyć ocenę trafności, czas oraz prośbę o kolejny utwór.",
      "time_estimate": "1 tydzień po rekrutacji",
      "cost_estimate": "0 zł kosztu gotówkowego bez płatnych usług; źródło utworów musi być dozwolone"
    }
  ]
}
```

Wynik policzono według formuły z procedury: `(Impact × Confidence × Ease) / 10 = (5 × 2 × 6) / 10 = 6.0`. Priorytet **Low** oznacza, że najpierw trzeba zdobyć dowody, a nie rozwijać produkt.

## Pytania do aktualizacji rankingu

1. Ilu testerów ukończyło test i ilu oceniło pierwszy utwór na co najmniej 4/5?
2. Ile czasu zajmowało im znalezienie pasującego utworu przed użyciem prototypu?
3. Ilu z nich wróciło dobrowolnie po tygodniu?
4. Czy istnieje źródło muzyki z potwierdzoną licencją i zgodnym sposobem użycia?
5. Czy celem jest wyłącznie portfolio/bezpłatny projekt, czy produkt ma pokrywać koszty?

## [RISKS]

- Oceny ICE są subiektywnym punktem startowym i nie zastępują danych rynkowych.
- Brak potwierdzonej gotowości do płacenia obniża potencjał biznesowy.
- Jedna anegdota nie pozwala oszacować Impact ani rynku.
- Nierozstrzygnięte kwestie źródeł mogą obniżyć Ease poniżej obecnej oceny.

## Następny krok

Wykonaj pierwsze rozmowy discovery i zaktualizuj Confidence. Którą jedną hipotezę sprawdzisz najpierw: częstotliwość problemu, trafność rekomendacji czy legalność źródła?
