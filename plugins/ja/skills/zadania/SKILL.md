---
name: zadania
description: "Zadania poza budową (TASKS; praca – 🔨 TASKS na WORK) i lista zakupów 🛒 Zakupy w Notion: nowe zadanie, rzecz do kupienia, zmiana statusu, odczyt. Używaj, gdy użytkownik mówi „muszę…”, „przypomnij mi…”, „umówić…”, „kupić…”, „kupiłem X”, „zrobiłem X”, „zamówiłem X”, „czekam na…”, „odpuszczam”, „co mam dziś / jutro”, „co kupić”, link do produktu. Zadania budowy – notatka i harmonogram (dom-budowa)."
---

# Zadania (wszystkie obszary poza budową)

Jedna baza **TASKS** (`collection://2a9f5982-09e7-81be-91e8-000b0e10a05e`) dla domu i spraw prywatnych; obszar rozróżnia
pole **Obszar** (Dom / Prywatne / Dziecko; puste = Dom – stare wiersze). **Zadania z pracy** idą do osobnej bazy 🔨 TASKS na
stronie 💼 WORK (ID i pola w `ja/references/notion-mapa.md`; samej strony WORK poza bazami nie czytaj) – sekcja A, wiersz Obszar. Zadania budowy i domu (Obszar = Dom)
tworzą procedury `notatka` i `harmonogram` z pluginu `dom-budowa` – tu ich nie dubluj; zmianę statusu („zrobiłem”) obsługujesz
dla wszystkich obszarów. Rzeczy do kupienia (poza suplementami – `suple` – i wszystkim, co idzie na działkę albo do budynku: materiał, drobnica,
narzędzia, wynajem, nawet drobiazg z marketu budowlanego – `zakupy` z `dom-budowa`, baza 🧱 Zakupy budowy)
idą do osobnej bazy **🛒 Zakupy** (sekcja „Zakupy” niżej), nie do TASKS.

## A. Nowe zadanie

Najpierw ustal, czy to w ogóle zadanie. Nie zakładaj go w TASKS (także jako SOMEDAY), gdy wpis to – również w formie
„muszę przeczytać”, „trzeba obejrzeć”, „kupić X na prezent”:
- książka do przeczytania → Books, według obszaru „Książka do przeczytania” w bazie Obszary;
- film lub serial do obejrzenia → 🎬 Films, według obszaru „Film / serial do obejrzenia”;
- pomysł na prezent → strona dziecka „🎁 Prezenty” (`dziecko`) albo „💞 Relacja” → „🎁 Prezenty i niespodzianki”;
  prezent dla innej osoby → zapytaj, gdzie zapisać.
Zadanie załóż tylko przy terminie albo decyzji o zakupie („kupić prezent do 20.11”) – wtedy zadanie i pomysł na stronie osoby.
Bez tej kontroli takie wpisy lądowały w TASKS zamiast na listach i stronach osób.

1. Sprawdź duplikat: wyszukiwarka z parametrem bazy TASKS (1–2 słowa kluczowe), wśród niezakończonych.
   Jest → uzupełnij (termin, opis w treści), nie dubluj.
2. Pola:
   | Pole | Wartość |
   |---|---|
   | Name | krótko, bezokolicznik („Umówić stomatologa”) |
   | Obszar | Dziecko – gdy dotyczy dziecka; inaczej Prywatne. Budowa/działka/dom → nie tu, `budowa`. **Praca** (sprawy zawodowe, numer zgłoszenia `ABC-123`, PR, „w pracy muszę…”) → nie TASKS, tylko baza 🔨 TASKS na WORK: te same Name, When, Status, Priority, Desc + Project (opcja bazy, gdy wynika z wpisu, inaczej puste) i Ticket (link zgłoszenia, gdy podany); bez pól Obszar, Kategoria, Kto |
   | When | termin z wpisu; „do piątku” licz od daty wpisu; brak terminu → puste |
   | Deadline | ☑ tylko przy terminie twardym – sekcja „Termin twardy czy orientacyjny”; inaczej puste |
   | Status | z terminem lub „na dniach” → TO DO; „kiedyś” → SOMEDAY (zakup i link do produktu → baza Zakupy, nie zadanie) |
   | Priority | domyślnie Medium; „pilne”, „koniecznie” → High; drobiazg → Low |
   | Kategoria | Zakup (tylko zadanie dołożone do pozycji Zakupów, sekcja niżej) / Zdrowie / Nauka / Wesele (sekcja „Zakładka tymczasowa”) / Inne |
   | Kto | Ja; ktoś inny ma coś zrobić → jego rola opisowo w Desc, Kto = Inny, Status WAITING |
   | Desc | jedno zdanie (skąd, po co); linki, listy, szczegóły – w treści strony |
3. Termin względny bez daty wpisu (np. „w piątek” w wpisie bez @today) → licz od daty przetwarzania, bez pytania
   (`wpisy`, krok 3 – „Data zdarzenia”, z wyjątkiem pierwszego przebiegu dnia).

## Zakupy (baza 🛒 Zakupy)

Baza `collection://3747d532-a49b-44a4-b36f-b3196f917243` na stronie ✅ Zadania. Zapisuj według wiersza „Zakup” w bazie
Obszary (nadrzędny wobec poniższego opisu pól), **nie jako zadanie** – lista zakupów nie ma zaśmiecać TASKS.
1. Sprawdź duplikat (wyszukiwarka z parametrem bazy, 1–2 słowa, wśród „Do kupienia” i „Zamówione”); jest → uzupełnij.
2. Pola: Rzecz (krótko), Status (Do kupienia / Zamówione / Kupione / Odpuszczone), Gdzie (link we wpisie = Internet; inaczej
   Sklep albo Obojętnie), Sklep / serwis (gdy wynika z wpisu), Ilość, Termin (tylko gdy wpis go ma), Obszar (Prywatne /
   Dziecko / Praca; rzeczy do obecnego mieszkania – Prywatne), Link, Cena, Uwagi
   (jedno zdanie: po co, wariant, rozmiar; reszta w treści strony).
3. **Zadanie w TASKS dołóż tylko** przy terminie, „na już”, „pilnie”, „szybko” albo gdy skończyło się coś codziennego:
   Name „Kupić X”, Kategoria Zakup, Obszar jak w zakupie, relacja Zadanie w Zakupach.
4. „Kupiłem X” → Zakupy: Status Kupione + Kupione dnia (rzecz na budowę lub działkę → `zakupy` z `dom-budowa`, sekcja 0); powiązane zadanie DONE (sekcja B). „Zamówiłem X” → Zamówione.
   Pozycji X nie ma w 🛒 (szukanie jak w pkt 1) → nie zakładaj jej; w śladzie „→ zakup bez pozycji na liście” – lista zakupów
   to plan, nie historia wydatków. Otwarte zadanie „Kupić X” / „Zamówić X” zamyka sekcja B (tabela) – także bez pozycji w 🛒.
   „Odpuszczam X” → Odpuszczone (powiązane zadanie ARCHIVED). Ręczne zmiany inwestora w Notion (status zakupu, zamknięcie zadania)
   wyrównuje wieczorem `przeglad-dnia`, krok 5b – blokiem 🔔 (`KS-Z…`), nie samowolnie.
5. Odczyt „co kupić”: widok „🛒 Do kupienia” (grupy wg Gdzie), „📦 Zamówione – czekam”, „✅ Kupione” (ID w `ja/references/notion-mapa.md`);
   „co kupić w markecie” – dołóż widok „🧱 Do kupienia na budowę” (podzakładka 🧱 Budowa w zakładce 🛒 Zakupy, ID w mapie).
   Zakup z Termin lub pilny wymień osobno na górze.

## B. Status istniejącego zadania

| Inwestor pisze | Status |
|---|---|
| „zrobiłem X”, „X zrobione”, „załatwione” | DONE |
| „zamówiłem X”, „kupiłem X” przy otwartym zadaniu „Zamówić X” / „Kupić X” o tej jednej rzeczy (każdy obszar, także rzecz na budowę – `zakupy` 0.3 odsyła tutaj; umówiona dostawa = „zamówiłem”) | DONE (pozycja w 🛒 albo 🧱 – pkt 2); zadanie zbiorcze („Zamówić suple: a, b, c”) – pkt 2, wyjątek; pasuje kilka zadań → nic nie zamykaj, pytanie pod wpisem (pkt 4) |
| „zacząłem”, „w toku”, „robię” | IN PROGRESS |
| „czekam na … (od kogo)” | WAITING (+ kto w Desc albo Kto) |
| „przesuwam na …”, „w przyszłym tygodniu” | zostaje, When = nowy termin |
| „odpuszczam”, „nieaktualne” | ARCHIVED |

1. Szukaj we **wszystkich obszarach** wśród niezakończonych (wyszukiwarka z parametrem bazy TASKS – słowa z wpisu, potem porównanie treści i statusu;
   sprawa z pracy albo brak trafienia → także baza 🔨 TASKS na WORK; te same statusy).
   Brak trafienia → sprawdź jeszcze zadania zamknięte (DONE, ARCHIVED) z ostatnią edycją w ostatnich 7 dniach: inwestor zamyka
   zadania także ręcznie w Notion, więc wpis „zrobiłem X” bywa spóźniony. Jest takie → nic nie zmieniaj w zadaniu (pozycja 🛒 – „Zakupy”, pkt 4), w śladzie
   „→ już zamknięte (ręcznie)” z odnośnikiem.
2. Jedno trafienie → zmień status; w treści strony dopisz linię „<data>: <co się stało> (z Dziennika)”. Zadanie budowy
   (Obszar Dom/puste) z powiązanym krokiem Harmonogramu → status kroku zostaw bez zmian – zmienia go tabela
   „Status kroku” (`harmonogram` C, plugin `dom-budowa`); w śladzie wzmianka kroku.
   Zadanie z pozycją w 🛒 Zakupach (relacja Zadanie – jest tylko po stronie Zakupów, w zadaniu jej nie widać: przy
   Kategorii Zakup pozycję znajdź wyszukiwarką z parametrem bazy Zakupów po rzeczy z nazwy „Kupić X”) – w tej samej pracy Status pozycji wg „Zakupy”, pkt 4: „kupiłem” albo DONE → Kupione + Kupione dnia,
   „zamówiłem” → Zamówione (bez daty), ARCHIVED → Odpuszczone; w śladzie obie wzmianki. Wyjątek: zadanie „Zamówić
   suple” – DONE → Buy = nie suplementom wymienionym w zadaniu (Name i treść strony), w śladzie „suple: Buy odznaczone n”;
   ARCHIVED → Buy zostaje (`przeglad-dnia`, B.6). Zadanie zbiorcze (kilka rzeczy w nazwie) zamyka tylko wpis o całości
   („zamówiłem suple”) albo wymieniający wszystkie; wpis o części → zadanie zostaje otwarte, Buy pozostałych bez zmian,
   w treści zadania dopisek, co zamówione.
   Zadanie zakupu na budowę („na już” – wzmianka w Uwagach pozycji 🧱 – albo własne inwestora; pozycję znajdź wyszukiwarką
   z parametrem bazy 🧱 Zakupów budowy po rzeczy z nazwy) – przy DONE w tej samej pracy zmień też Status pozycji wg `zakupy` (plugin
   `dom-budowa`, 0.3): kupione → Dostarczone + Dostawa = data, tylko zamówione → Zamówione; w śladzie obie wzmianki.
3. Brak trafienia także wśród świeżo zamkniętych: „kupiłem / zamówiłem X” → sekcja „Zakupy”, pkt 4, bez pytania; inaczej pytanie pod wpisem w „📝 Wpisy” (`wpisy`, krok 4): „Nie znalazłem zadania »…« – utworzyć jako zrobione (ślad) czy pominąć?”.
4. Kilka trafień → pytanie pod wpisem z nazwami do wyboru (max 3, z terminem).

## C. Odczyt

Strona ✅ Zadania ma zakładki: 📅 Dziś i tydzień (wszystkie obszary; widoki „📅 Dziś” – po terminie i na dziś, „🗓 Tydzień (7 dni)”),
🛒 Zakupy, 🏠 Prywatne, 🏗 Budowa, 👪 Dziecko, 💍 Wesele (tymczasowa – sekcja niżej; praca – baza 🔨 TASKS na 💼 WORK). „Co mam dziś / w tym tygodniu” → widoki „📅 Dziś” i „🗓 Tydzień (7 dni)”;
jutro → „📅 Jutro – wszystko”; sprawy jednego obszaru → widok jego zakładki (ID: `ja/references/notion-mapa.md`).
Pokaż w tabeli: zadanie | obszar | termin | status; zadania po terminie (tylko z Deadline ☑ – sekcja niżej) osobno na górze,
orientacyjne po dacie w zwykłej kolejności. SOMEDAY pokazuj tylko licznikiem, chyba że pyta o nie wprost.

## Zakładka tymczasowa: 💍 Wesele

Od 20.12.2026 strona ✅ Zadania ma zakładkę 💍 Wesele – widok TASKS z filtrem Kategoria = Wesele i Obszar = Prywatne,
bez zakończonych (ID w `ja/references/notion-mapa.md`). Zadanie dotyczące przygotowań do wesela (wpis albo rozmowa mówi
o weselu wprost: sala, goście, zaproszenia, strój, „na wesele”) → sekcja A z Kategoria = Wesele i **Obszar = Prywatne**
– także gdy dotyczy dziecka, bo zakładka filtruje po obu polach; zadanie zostaje wtedy widoczne również w 🏠 Prywatne
i w planie dnia. Rzecz do kupienia na wesele → 🛒 Zakupy jak zwykle (sekcja „Zakupy”); dołożone zadanie „Kupić X” dostaje
Kategorię Wesele zamiast Zakup. Nie da się ocenić, czy sprawa dotyczy wesela → zwykłe zadanie prywatne, bez pytania.

Zakładka jest tymczasowa. „Usuń zakładkę wesele” → potwierdź, potem: usuń zakładkę z bloku zakładek (punktowo – `ja`,
zasady 8 i 10), otwartym zadaniom ustaw Kategorię Inne albo zamknij je według słów inwestora, usuń opcję „Wesele” z pola
Kategoria i tę sekcję z wzmiankami w sekcjach A, C i D oraz w mapie (`rozwoj-harnessu`, B).

## Termin twardy czy orientacyjny (pole Deadline)

When to zwykle dzień, w którym inwestor chce się czymś zająć – termin orientacyjny. Checkbox **Deadline** ☑ w TASKS znaczy
termin twardy: po tej dacie jest realny problem. Puste = orientacyjny (także wszystkie stare wiersze). Baza 🔨 TASKS na WORK
tego pola nie ma.

- **Nowe zadanie:** ☑, gdy wpis mówi to wprost („najpóźniej”, „koniecznie do”, „na pewno przed”, „termin mija”) albo wynika
  to z natury sprawy: urząd, umowa, płatność, wizyta lub spotkanie z godziną, dostawa albo montaż w dniu, robota przed
  krokiem budowy („przed betonowaniem”), rzecz obiecana komuś na dzień. „W weekend”, „na dniach”, „w przyszłym tygodniu”
  i termin wyliczony przez asystenta (np. „data wpisu + 3 dni”) → puste. Wątpliwość → puste, bez pytania – inwestor
  zaznacza pole jednym kliknięciem w widokach „📅 Dziś” i „🗓 Tydzień (7 dni)”.
- **„Po terminie”** w odczytach, planie dnia i przeglądach = Deadline ☑, When przed dniem odniesienia, zadanie niezakończone.
  Zadanie orientacyjne po dacie nie jest zaległością: bez ⚠, bez miejsca w ramce planu dnia i bez pytań „przesunąć czy
  zamknąć?” – w odczycie (sekcja C) zostaje na zwykłej liście z datą, w planie dnia i przeglądach tylko licznik
  „po dacie orientacyjnej: n” z najstarszym zadaniem. Inwestor napisał wprost, że takie
  terminy go nie obchodzą (22.11.2026) – eksponowanie ich zasłaniało prawdziwe terminy.
- „Czekam na” (WAITING, Kto ≠ Ja) po dacie – jak dotąd „przypomnij się” (`harmonogram`, D, plugin dom-budowa), niezależnie od pola.
- Pola Deadline w istniejącym zadaniu nie zmieniaj bez słów inwestora (także nocą – odznaczenie to jego decyzja, a checkbox
  nie odróżnia „odznaczone” od „puste”); „przesuwam na…” zmienia tylko When.

## D. Luki w kolumnach (wieczorny przegląd dnia)

Inwestor dodaje i edytuje zadania ręcznie w Notion, często bez pól – np. z widoku „📅 Dziś”, który nie ustawia Obszaru.
Puste Obszar znaczy w starych wierszach Dom, więc zadanie prywatne z pustym Obszarem trafiłoby do przeglądu budowy.
`przeglad-dnia` (krok 5) uzupełnia luki w wierszach zmienionych tego dnia, bez pytań w rozmowie:

| Pole (puste) | Uzupełnij |
|---|---|
| Obszar | **Dom** – gdy Kategoria jest budowlana (Media, Kredyt, Czyszczenie działki, Stan zero, SSO, Ogrodzenie, Teren, Przygotowanie do budowy, Wiata kontener, Projektowanie, Zakup działki, Ogród). **Prywatne** – Kategoria Zdrowie lub Nauka. Inaczej z nazwy i opisu, tylko gdy jednoznaczne (dziecko, zwykła sprawa prywatna); wątpliwość → „❓”. **Sprawa z pracy** → Obszar „Praca” (pusty znaczy Dom – zadanie wpadłoby do budowy) i jeden blok 🔔 z kluczem stałym `praca-<8 pierwszych znaków ID wiersza>` (wiersz z Obszarem nie jest już luką – pytanie nie wraca): to-do „Przenieść do 🔨 TASKS (WORK)?” – ☑ = nowy wiersz w 🔨 TASKS (Name, When, Status, Priority, Desc jak w sekcji A), a wiersz TASKS → ARCHIVED z dopiskiem w treści „przeniesione do WORK: <wzmianka>” |
| Kto | Ja – chyba że Status WAITING albo nazwa lub opis wskazuje kogoś innego (wtedy 🔔 `luki-zadan-<dd.mm>`) |
| Priority | Medium |
| Kategoria | Obszar inny niż Dom: z nazwy (Zakup, Zdrowie, Nauka, Wesele – sekcja „Zakładka tymczasowa”), niejasne → Inne. Obszar Dom zostaw (kategorię nadają `notatka` i `harmonogram`) |
| Desc | jedno zdanie z treści strony, gdy ją ma; pusta strona → zostaw puste |

Status, When, Name i Deadline zostają – to decyzje inwestora. Termin wynikający z nazwy
lub opisu („do piątku”, data) → 🔔 `luki-zadan-<dd.mm>` z proponowaną datą. Wpisanych wartości nie nadpisuj.

## Zasady

- Porządek statusami, nie usuwaniem; zamykając, dopisz jednym zdaniem, jak się skończyło.
- Nie zakładaj zadań z rzeczy, które są tylko informacją albo emocją – to inne obszary.
- Zakup dla dziecka → Obszar Dziecko, Kategoria Zakup; pomysł na prezent bez terminu i decyzji o zakupie → strona osoby (sekcja A).
- Temat do przegadania z dzieckiem lub partnerką → strona osoby, zadanie tylko po świeżym zdarzeniu (`ja`, zasada 9).
