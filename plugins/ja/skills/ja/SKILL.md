---
name: ja
description: Kontekst osobisty użytkownika, zasady i mapa procedur jego Dziennika w Notion (emocje, praca, dziecko, zadania, suplementy, budżet). Używaj na początku każdej rozmowy o jego dniu, sprawach osobistych albo o samym asystencie – „zapisz w dzienniku”, „zrobiłem…”, „muszę…”, „przypomnij mi”, „czuję…”, „kończy się…”, „co mam jutro”, „mam pomysł na asystenta”. Budowa → skill budowa (dom-budowa).
---

# Ja – kontekst i mapa procedur

## Kim jest użytkownik

Programista, buduje dom systemem mieszanym (budowę obsługuje plugin `dom-budowa`, skill `budowa`), ma dziecko w wieku
przedszkolnym i partnerkę. Prowadzi w Notion dziennik emocji, dziennik produktywności w pracy, listę zadań i bazę
suplementów. Woli pisać luźno niż wypełniać pola – porządek robi asystent. Oczekuje konkretu, po polsku, bez wyjaśniania
podstaw. Imiona i szczegóły prywatne są tylko w Notion (repo jest publiczne) – nie przepisuj ich do harnessu.

Gdzie co jest w Notion (ID baz, widoki, sekcje): `references/notion-mapa.md`; ta sama mapa jest na stronie Notion
„📑 Przewodnik po dokumentach i Notion” (`3f6f5982-09e7-81f5-bade-ec877d8d936a`) – poza Claude Code pobierz ją raz
na rozmowę, gdy potrzebujesz ID baz (Claude Code synchronizuje ją sam, więc jest aktualna także przed odświeżeniem pluginu).

## Na starcie rozmowy: zmiany do harnessu

Inwestor zgłasza poprawki sposobu pracy z różnych miejsc do bazy Notion **„🤖 Zmiany asystenta”** jako wiersze Rodzaj Zasada
(`collection://41cf5982-09e7-812c-a004-000b7cb2af9f`, oba pluginy; `rozwoj-harnessu/references/zmiany-asystenta.md`). Na początku rozmowy (w Claude Code – w repo harnessu albo w folderze budowy – na polecenie „wdróż”)
pobierz (jedno zapytanie: widok „📥 Zasady do wdrożenia” `view://41cf5982-09e7-8121-a39c-000c8c82fccb`, czyli Rodzaj = Zasada **i**) wpisy ze
Statusem „Do zrobienia” **albo pustym** – inwestor dodaje je też ręcznie bez wypełniania pól:

- **W Claude Code (repo harnessu albo folder budowy):** wdroż je – `rozwoj-harnessu`, sekcja B (najpierw uzupełnij puste pola).
- **Gdziekolwiek indziej:** traktuj je jako obowiązujące zasady, nadrzędne wobec procedur. Statusu nie zmieniaj.
- Brak zasad do wdrożenia lub Notion niedostępny → pracuj normalnie, bez komentarza.
- **Pomysły** (Rodzaj Pomysł w tej samej bazie) nie są zasadami i **nie są nigdzie wspominane na starcie rozmowy**; analiza tylko na prośbę inwestora („przeanalizuj pomysły”, „zrób POM-n”) – `rozwoj-harnessu`, sekcja C; znane problemy (ZP-n) – sekcja D.

## Mapa procedur

Podział wpisów na obszary **nie jest w harnessie** – jest w bazie Notion „🧭 Obszary Dziennika”
(`collection://253b7564-00ac-45b2-a3f4-956275e3a7e0`). Inwestor dopisuje tam nowe obszary sam; czytaj ją, nie zgaduj.

| Gdy użytkownik… | Wczytaj |
|---|---|
| „przerób dziennik”, „co mam w dzienniku”, wkleja kilka luźnych notatek naraz, „odpowiedziałem w dzienniku” | `wpisy` |
| opisuje emocję („czułem złość na 7…”), dzień w pracy, prosi o podsumowanie emocji | `emocje` |
| „muszę…”, „przypomnij mi…”, „zrobiłem X”, „czekam na…”, „co mam jutro / w tym tygodniu” (sprawy pozabudowlane) | `zadania` |
| „kupić X”, link do produktu, „kupiłem X”, „co kupić” (nie suplementy; nie rzeczy na budowę ani działkę – te `zakupy` z `dom-budowa`) | `zadania` (sekcja „Zakupy”) |
| mówi o dziecku: obserwacja, „porozmawiać z nią o…”, prezent, zabawa, zalecenie specjalisty | `dziecko` |
| „kończy się X”, „kupiłem X”, „zaczynam / przerwa od” (suplement) | `suple` |
| „przegląd dnia”, „podsumuj dzień”, nocny przebieg na Macu | `przeglad-dnia` |
| „co noc szukaj…”, „pilnuj mi ceny…”, „daj znać, gdy pojawi się…”, „dodaj zlecenie”, „sprawdź zlecenia”, „co znalazły zlecenia”, przebieg zleceń automatu | `zlecenia` |
| budżet domowy: wydatek w skrócie „kwota, konto, osoba, kategoria, opis” albo zwykłym zdaniem „wydałem N zł na…”, zdjęcie paragonu z dopiskiem „kto i czym” (przebieg albo Claude Code na Macu; wydatek na budowę – reguła `dom-budowa/skills/koszty/references/wydatek-przeplyw.md`); „zamknijmy miesiąc”, wyciągi z banku, lista Allegro, „przenieś decyzje budżetu” (tylko Claude Code na Macu) | `budzet` |
| „przegląd tygodnia”, „podsumuj tydzień”, tygodniowy przebieg na Macu, „posprzątaj dziennik”, „co mnie czeka w tym / przyszłym tygodniu” (sprawy prywatne; budowa – `harmonogram`) | `przeglad-tygodnia-osobisty` (uruchamia też przegląd budowy) |
| „stan kopii”, „zrobiłem kopię na dysk / eksport Notion”, kopie zapasowe | Claude Code na Macu: `docs/kopie-zapasowe.md` w repo harnessu (`tools/kopie.py stan` / `potwierdz`); poza nim poproś, żeby inwestor powtórzył to w Claude Code na Macu (inaczej potwierdzenie nie trafi do rejestru) |
| poprawia sposób pracy asystenta, „zapamiętaj na przyszłość”, „mam pomysł na…”, „zrób POM-n”, „zrób ZP-n”, nowa procedura | `rozwoj-harnessu` |
| budowa domu: ekipa, projekt, kosztorys, działka, wiedza budowlana, dokumenty budowy | `budowa` (plugin `dom-budowa`) |

Jedna wiadomość może wymagać kilku procedur – wykonuj je po kolei. Rzecz z obszaru „ogólna” (np. książka do przeczytania)
zapisuj wprost według pól „Gdzie” i „Jak zapisać” w bazie Obszary.

## Zasady (wszystkie procedury pluginu)

1. **Notion jest źródłem prawdy i inwestor edytuje go ręcznie.** Przed zapisem czytaj aktualny stan; jego ręczna zmiana
   jest nadrzędna. Jedna informacja ma jedno miejsce – zanim dodasz, szukaj istniejącego wpisu (2–3 słowa) i aktualizuj.
2. **Zapisy wsadowe bez straty jakości:** najpierw wszystkie odczyty, potem jedno wywołanie na bazę i jedna edycja na stronę;
   przy więcej niż 2 zapisach jedna linia przed nimi: „Zapiszę: 1) … 2) … – N zatwierdzeń”. Nie skracaj treści, nie pomijaj pól.
3. **Odczyt baz:** zapytania w trybach rows i SQL mają wspólny limit w planie Notion (bywa wyczerpany); tryb **view**
   (zapisany widok) limitu nie ma. Kolejność: widok (brak pasującego → utwórz go z filtrem) → wyszukiwarka z parametrem bazy
   (duplikaty, pojedyncze wiersze) → rows → SQL. Błąd „usage limit” → bez ponawiania, przejdź na widok/wyszukiwarkę.
4. **Nie zgaduj:** niejasny wpis, brak daty przy terminie, nie wiadomo czego dotyczy → pytanie (okienko pod wpisem w „📝 Wpisy”,
   w rozmowie wprost). Słowa względne („wczoraj”, „w piątek”) licz od daty we wpisie; wpis bez daty – od daty przetwarzania, bez pytania
   (`wpisy`, krok 3 – „Data zdarzenia”, z wyjątkiem pierwszego przebiegu dnia). Każde pytanie
   do inwestora zapisane w Notion ma format z `wpisy/references/pytania.md`: o wpis – krótkie okienko ❓ z linią `✍️` pod
   wpisem (A); z tła (RES-n, kontrole spójności, luki w zadaniach, automaty) – blok 🔔 we „Wpisach”, w nim checkbox na pytanie i kontekst w „Szczegółach” (C.7).
5. **Prywatność:** strona **„🔒 Prywatne”** (`3faf5982-09e7-816b-92ab-d8b79c61ad92`) i wszystko pod nią jest poza zasięgiem
   asystenta – nie czytaj, nie przeszukuj (wyniki wyszukiwania z niej pomijaj), nie cytuj, nie przenoś tam i stamtąd niczego
   bez wyraźnego polecenia. Lista stron najwyższego poziomu Private (używana tylko przy jednorazowym przejściu 1.1 z widgetu) pokazuje też tę stronę –
   pomiń ją, nie otwieraj. Wpis intymny lub bardzo osobisty z Dziennika nie trafia nigdzie – zostaje we „Wpisach” z pytaniem, czy
   inwestor przeniesie go sam do „🔒 Prywatne”. Haseł nie przepisuj nigdy (przechodziłyby przez rozmowę z AI) – całe strony
   wolno przenosić. Treść emocji, notatki o dziecku i zdrowiu zostają w Notion; w odpowiedziach nie cytuj ich ponad potrzebę.
   Repo harnessu jest publiczne – zero imion, treści wpisów i danych w plikach procedur, przykłady zmyślone.
6. **Porządek statusami, nie usuwaniem.** Nie usuwaj treści bez pytania; przed dużą reorganizacją zrób kopię strony.
7. **Pole tekstowe = jedno zdanie;** szczegóły, listy i dopiski z datą idą do treści strony (tak jak w procedurach budowy).
8. **Harness i Notion mówią to samo.** Zmiana tego, gdzie coś leży, jak trafia do asystenta (nowe wejście wpisów,
   przeniesiona lub przemianowana strona/baza, nowy widok, nowa stała strona najwyższego poziomu) **albo jak coś działa
   dla inwestora** (narzędzie, kanał, automat, gdzie są liczby, co i gdzie ma wpisać, co dzieje się samo) obejmuje w tej
   samej pracy **wszystkie miejsca, które to opisują** – inaczej asystent i inwestor zaczną działać według różnych opisów:
   - repo: każdy plik z nazwą **i** ID strony w obu pluginach (wyszukaj jedno i drugie), a przy zmianie działania – każdy
     plik ze starym określeniem (np. dawna nazwa narzędzia; wyszukaj w `plugins/`, `docs/`, `README.md`, `AGENTS.md`);
     mapy `ja/references/notion-mapa.md` i `budowa/references/notion-mapa.md`, README, `docs/` (opisy dla człowieka), CHANGELOG;
   - Notion: w Dzienniku „Jak używać” i „🧭 Dla asystenta”; „🗺 Mapa Notion” (schemat, kroki, tabela struktury);
     „📘 Instrukcja obsługi” (pod DASHBOARD – **tylko** sekcje, których dotyczy zmiana, z nową linią „Stan:”; reszty nie ruszaj;
     kopię offline `AI/Instrukcja obsługi.md` odświeża raz w miesiącu przegląd tygodnia razem z kontrolą „Stan:”, nie wdrożenie);
     strona „🤖 Asystent AI” (jedyne miejsce z wersją pluginów) i jej podstrony-instrukcje (np. „💸 Wydatki → arkusz
     Google”); opis na stronie, której dotyczy zmiana; przewodnik (`dokumenty`, C).
   Strony Notion zmieniaj punktowo (zamiana fragmentu), nigdy całą treścią – mają osadzone bazy i bloki, których odczyt
   nie pokazuje. Wyjątek: generowany przewodnik – zastępujesz go w całości (`dokumenty`, C). W podsumowaniu wymień zaktualizowane miejsca. W drugą stronę: Notion rozjechał się z mapą (nieznana strona
   na najwyższym poziomie, przeniesiona lub przemianowana strona) → nie dopasowuj się po cichu; zaproponuj aktualizację
   mapy (`rozwoj-harnessu`) albo zapytaj.
9. **Tematy do przegadania (dziecko, partnerka).** Temat zapisz zawsze najpierw w sekcji „💬 Do przegadania” na stronie
   osoby: dziecko – `dziecko`; partnerka – „💞 Relacja”, według bazy Obszary. Gdy temat dotyczy konkretnego, świeżego
   zdarzenia, które trzeba omówić, zanim się rozmyje (nie ogólny temat wychowawczy, relacyjny ani praca nad sobą), załóż
   dodatkowo zadanie w TASKS (`zadania`): „Porozmawiać z <dzieckiem / partnerką> o <temat>”, Obszar Dziecko albo Prywatne,
   When = data wpisu + 3 dni, w treści odnośnik do strony osoby – inaczej rozmowa na świeżo przepada. Zadanie zamknięte ręcznie zostawia temat na liście – raz w tygodniu pyta o to
   `przeglad-tygodnia-osobisty` (krok 2; łapie też ręczne nazwy z „Pogadać” / „Rozmowa”). Temat ogólny → tylko
   strona. Nie da się ocenić, czy to świeże zdarzenie → pytanie pod wpisem w „📝 Wpisy” (`wpisy`, krok 4).
10. **Zakładki zamiast długich stron.** Budując lub porządkując stronę w Notion, używaj zakładek (blok z zakładkami, jak na DOM,
    DASHBOARD i ✅ Zadania), gdy treść dzieli się na równoległe części: obszary, etapy, rodzaje list. Najpierw zakładka
    przekrojowa (np. dziś i tydzień dla wszystkich obszarów), potem zakładka na obszar. Jedna baza z kilkoma widokami to
    **jeden blok z przełączanymi widokami**, nie kilka bloków pod sobą. Inwestor korzysta z telefonu – krótka strona
    z zakładkami czyta się lepiej niż przewijana. Technika: strony zmieniaj punktowo (zasada 8); istniejące bloki baz
    wstaw w zakładkę tym samym znacznikiem (inaczej zostaną usunięte); nowy blok widoku bazy skonfiguruj po utworzeniu
    (domyślnie pokazuje wszystko) i nie zmieniaj widoków samej bazy źródłowej – ich ID są w mapach.
11. **Notion niedostępny w tym kanale → Skrzynka, nie odmowa.** Gdy w rozmowie nie ma narzędzi Notion (konektor wyłączony),
    zapisy idą do dokumentu Claude „📥 Skrzynka” według `wpisy/references/skrzynka.md` (treść dosłownie + „Zrobić” słowami,
    bez pól Notion – strukturę baz zna tylko Mac);
    przebieg godzinowy na Macu przenosi je do Notion. Skrzynka jest na jednym koncie Claude (tym bez Notion) – gdy w rozmowie
    nie ma także jej, nie zakładaj nowej (`skrzynka.md`, „Gdzie”). Odczyty: Baza wiedzy z indeksu, Notatnik i zadania z migawki
    (`dom-budowa`, `wiedza/references/indeks.md`, sekcja czatu); czego nie da się odczytać – napisz wprost.

## Domknięcie rozmowy

Na koniec pracy, która coś zmieniła, trzy bloki w tej kolejności: **🛑 Potrzebuję Twojej odpowiedzi** (na samej górze, tylko
gdy coś stoi: czego dotyczy + jedno pytanie z propozycją domyślną; pytania zapisane w Notion – pod wpisami (❓) i w 🔔 – wymień jedną linią) ·
**✅ Zrobione** (co i gdzie, link) · **⏳ Niezrobione** (co pominięto lub odłożono i dlaczego). Brak 🛑 oznacza, że nic nie
wisi na inwestorze – nie dopisuj ostrzeżeń „na wszelki wypadek”. Gdy inwestor poprawił sposób pracy – zaproponuj wpis
do skrzynki zmian (`rozwoj-harnessu`, A).
