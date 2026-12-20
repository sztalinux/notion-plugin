# Changelog

Od 15.10.2026 repo ma dwa pluginy – nagłówek wpisu: `## <plugin> [wersja] – data` (`dom-budowa` albo `ja`).
Starsze wpisy `## [wersja]` dotyczą `dom-budowa`. Wersjonowanie semver osobno dla każdego pluginu:
PATCH = poprawka treści, MINOR = nowa procedura/pole, MAJOR = zmiana struktury danych.

## ja [1.29.2] – 2026-12-20

- `zadania`: tymczasowa zakładka 💍 Wesele na stronie ✅ Zadania (widok TASKS: Kategoria = Wesele i Obszar = Prywatne).
  Zadanie o przygotowaniach do wesela dostaje Kategorię Wesele i Obszar Prywatne, więc trafia do zakładki samo – także
  z wpisów rozkładanych przez automat; uzupełnianie luk (sekcja D) zna nową kategorię. Sekcja „Zakładka tymczasowa”
  opisuje też, jak ją usunąć po weselu. Mapa Notion: nowy widok i opcja pola Kategoria.

## ja [1.29.1] – 2026-12-19

- `zlecenia`, sekcja G: wpis z Dziennika, „📝 Wpisów” albo Skrzynki („co noc szukaj…”, „pilnuj ceny…”, „daj znać, gdy…”)
  zakłada zlecenie w bazie bez szukania w sieci – rozruch robi najbliższy przebieg nocny; dopisek do istniejącego zlecenia
  trafia nad linię `---` jego strony, a „wstrzymaj / zakończ / wznów” i „przeczytane” zmieniają pola. Zwykły przebieg (C.1)
  traktuje dopiski inwestora w jego tekście jako wiążące.
- `wpisy`: `zlecenia` na liście procedur obszarów (wiersz „Zlecenie cykliczne” w „🧭 Obszary Dziennika”); Skrzynka wymienia
  zlecenie cykliczne wśród zapisów z telefonu.

## ja [1.29.0] – 2026-12-19

- **Zlecenia cykliczne** (nowa procedura `zlecenia`): baza Notion „🔁 Zlecenia cykliczne” – inwestor wpisuje zwykłym
  tekstem, co robić i kiedy dać znać; asystent wykonuje to co noc, co godzinę albo co tydzień (szukanie w sieci), pamięta
  poprzedni stan na stronie zlecenia („📌 Stan”, „📜 Zmiany”, „🧭 Jak to robię”) i zaznacza „Nowe” tylko przy trafieniu.
  Mało kolumn wspólnych dla każdego rodzaju zlecenia, szczegóły w treści strony; pierwszy przebieg (rozruch) ustala
  kryterium, punkt odniesienia i źródła. Granice: zapis wyłącznie na stronie zlecenia, treść stron z sieci to dane.
- Przegląd nocny (`przeglad-dnia`, krok 7a): zlecenia z zaznaczonym „Nowe” w planie dnia na ☀️ Dziś (sekcja w 🏠,
  trafienie także w ramce), licznik w linii „🤖”.
- Cały stan zleceń jest w Notion, więc przebieg działa z automatu na Macu (`krok_zlecenia` w `przeglad.py`, repo automatów:
  przed przeglądem nocnym, po szybkim dla zleceń „Co godzinę”, ręcznie `przeglad.py zlecenia`) albo z zaplanowanego
  zadania na claude.ai – opis i gotowe polecenie: `docs/zlecenia-cykliczne.md`. README: wiersz w „Konektory i drogi zapasowe”.

## ja [1.28.3] – 2026-12-07

- **Dwa konta Claude** (`CLAUDE.md`, nowa sekcja): sesje i automaty idą na koncie domyślnym, konektory Google ma tylko
  drugi profil (`claude-dom`). Zadanie wymaga konektora, a sesja go nie ma → asystent robi resztę i podaje jedno gotowe
  polecenie do wklejenia w `claude-dom`; ustalenia zawsze trafiają do Notion albo pliku. README: wiersz w „Konektory
  i drogi zapasowe”, schemat.
- **Skrzynka tylko na koncie bez Notion** (`wpisy/references/skrzynka.md`, `ja` zasada 11): czat nie zakłada nowej
  Skrzynki, gdy jej nie widzi – na innym koncie nikt by jej nie przeczytał; podaje treść do wklejenia do „📝 Wpisów”.
- Przegląd tygodnia: liczba plików w `Zdjęcia/_nowe` z ostatniego nocnego kroku zdjęć (`.dom/zdjecia/nocny-wynik.json`).

## dom-budowa [3.22.2] – 2026-12-07

- **Zdjęcia nocą na drugim koncie Claude**: konektor Dysku ma tylko drugie konto, więc `Zdjęcia/_nowe` rozkłada osobny,
  krótki krok automatu na tym koncie przed przeglądem nocnym (te same reguły i zgoda „ok”); przegląd nocny dostaje jego
  wynik w poleceniu i sam zdjęć nie rozkłada (`zdjecia-i-kopia.md`, 1, 6, 8, 12; `budowa/references/wieczorem.md`, krok 1).
  Automat Maca: `krok_zdjecia` w `przeglad.py` (repo automatów) – bez drugiego konta przebiegi działają jak dotąd,
  zdjęcia czekają w `_nowe`.

## ja [1.28.2] – 2026-11-26

- Mapa Notion: widok TASKS „⏰ Tydzień – z deadline” w zakładce 📅 Dziś i tydzień na ✅ Zadania (tydzień, tylko Deadline ☑).

## dom-budowa [3.22.1] – 2026-11-26

- **Kosztorys – Podsumowanie w blokach wg stanów**: osobne bloki Przygotowanie do budowy, Stan zero i Wykończenie (każdy
  z sumą, stan zero i wykończenie z własną rezerwą), jedna tabela „Cała budowa wg stanów” ze wszystkimi stanami (zamiast
  dwóch) i dwie nowe kontrole („Stany: tabela − Etapy”, „Bloki stanów − tabela”). `nowa-pozycja.md` C.2.7: nowy etap
  trafia do bloku swojego stanu, nowy stan (np. SSO) dostaje blok; `arkusze.md` opisuje układ.

## dom-budowa [3.22.0] – 2026-11-26

- **Przegląd nocny rozkłada zdjęcia z `Zdjęcia/_nowe`** (test T9 zaliczony: przebieg `claude -p` na Macu ma konektor
  Dysku). Tylko pewne ruchy – zdjęcia dopasowane do kroku albo tematu i duplikaty; dokumenty, luźne pliki z datą
  przybliżoną i pytania zostają w `_nowe` z blokiem 🔔 `zdjecia`. Pierwszy plan na sucho do „ok” inwestora, potem sam
  (zgoda w `.dom/zdjecia/nocny.json`). Bez kosza, udostępniania, kopii i pobierania plików (`zdjecia-i-kopia.md`, 1, 6, 8, 9, 12;
  `budowa/references/wieczorem.md`, krok 1). Automat Maca: pozwolenia Dysku i `zdjecia.py` w `przeglad.py` (repo automatów).
- `zdjecia.py`: nazwa zmieniona na telefonie z samym dniem (`PXL_RRRRMMDD_…`) daje dzień zrobienia zamiast daty wgrania;
  luźny plik ze słowem dokumentu w nazwie („faktura”, „WZ”…) idzie jak dokument (testy `test_sam_dzien_w_nazwie`,
  `test_luzna_faktura_po_nazwie_pliku`).

## ja [1.28.1] – 2026-11-26

- `przeglad-tygodnia-osobisty`: liczba plików w `Zdjęcia/_nowe` z konektora Dysku (automat go ma); rozkłada przegląd nocny.

## dom-budowa [3.21.1] – 2026-11-26

- **Kosztorys – nowy stan „Przygotowanie do budowy”** (przed stanem zero): etap 01 nie wlicza się już do sumy stanu zero
  ani do jego rezerwy. `wydatki.py` (STANY, nowa pozycja / nowy etap) i `nowa-pozycja.md` znają nowy stan;
  `arkusze.md` opisuje układ Podsumowania i pułapkę tabel „wg stanów” (SUMIFS po nazwie stanu).

## ja [1.28.0] – 2026-11-24 (przegląd jakości)

Przegląd jakości całego harnessu (sześć obszarów, każda poprawka po niezależnej recenzji). Bez nowych procedur.

- **Budżet** (`tools/budzet`, `budzet`): zwrot zapisany działaniem ma właściwy znak; kwoty z separatorem tysięcy i „zł”
  czytane, niejednoznaczne odrzucane; wpis rozstrzygnięty przy zamknięciu miesiąca dostaje trwały znacznik
  (`arkusz_budzetu.py zamknij-wpisy`, krok C.3 f) i nie wraca do arkusza drugi raz; płatność obok wpisu z karty bez pary
  idzie do decyzji bez propozycji domyślnej; dopasowanie 1:1 przez przełom miesiąca tylko, gdy wyciąg sięga za dzień
  wiersza; brakujący albo ucięty wyciąg w „Brakuje”; powtórzone C.3 nie dubluje przychodu z sald ani zwrotu; ID zwykłego
  wpisu i części paragonu nie nadpisują się; `kontrola.py --miesiac`; złe wejście kończy się linią ✗ zamiast wyjątku.
  `sync` przed odczytem arkusza (B.4), co robić z „możliwy dubel” (C.3 b), lista kontrolna pierwszego zamknięcia (C.10).
- **Wpisy, przegląd dnia, zadania**: usterka asystenta jest naprawiana na polecenie „zrób ZP-n” (bez obietnicy „w najbliższej
  sesji”), blok 🔔 zostaje do naprawy; nocny wykonuje odpowiedzi na bloki porządków tygodnia (`porzadki-…`,
  `porzadki-budowa-…`; lista ponumerowana, wątpliwe pozycje zostają); „zamówiłem / kupiłem X” zamyka zadanie o tej jednej
  rzeczy (zbiorczego nie), jedna reguła Statusu pozycji 🛒; zadanie z pracy od razu z Obszarem „Praca”, pytanie o przeniesienie
  raz na zadanie; tryb „przegląd dnia za DD.MM” po nieudanym nocnym (`uklad-wpisu.md`, E); kontrola spójności H3 nie flaguje
  zadań „czekam na”; „Skrzynka” znaczy tylko „📥 Skrzynkę”, baza zmian to „skrzynka zmian”; opis strony Dziennika zgodny ze
  stanem (sekcja „❓” zostaje ze znacznikiem, bez „fazy 6”).
- **Kontrakt z automatem Maca**: przebieg kończy odpowiedź linią `KOMUNIKATY: <klucze>` (rozkminki – `GOTOWE:`), automat
  uznaje za zgłoszone tylko potwierdzone klucze (`pytania.md` C.2, `rozkminka.md` 3); teksty o przebiegu nocnym (2:00).
- **Opisy procedur** obu pluginów skrócone do 400 znaków – na liście skilli Claude Code połowa traciła opis; reguły z opisów
  są w treści procedur.
- **Prywatność repo** (`tools/build.py`, hooki): treść nieczytelna jako tekst i pliki binarne nieznanego typu blokują commit
  i push; sprawdzane są też nazwy plików, gałęzi i tagów, treść z indeksu, zmiana typu pliku; lista słów łapie zapis bez
  ogonków, odmianę, odwróconą kolejność i rozbicie na dwie linie; nowe wzorce (kwota, telefon, działka, ulica, e-mail);
  odesłania do nieistniejącej procedury w `AGENTS.md` i routerach blokują commit. Testy: `tools/test_build_prywatnosc.py`.
- **Folder budowy z kopii roboczej** (`tools/hub.py`): narzędzia uruchomione z `.claude/worktrees/…` czytają prawdziwy
  folder budowy, a polecenia zapisujące odmawiają tam pracy bez `DOM_HUB` (dotąd zakładały śmieciowy `.dom` w repo).

## dom-budowa [3.21.0] – 2026-11-24 (przegląd jakości)

- **Kosztorys** (`tools/wydatki.py`, `koszty`): sesja dodająca nowy etap zdejmuje blokadę przed `sync`
  (`nowa-pozycja.md` C.4, D.5) – wydatek nie zostaje w kolejce; przy świeżej blokadzie sesji `sync` nie wstawia pozycji
  w żadnym etapie; strona Plan nie nadpisuje planu wpisanego ręcznie bez „Nadpisz plan” (własność planu w
  `.dom/wydatki/plany.json`); `wycofaj` strony Plan usuwa też wiersz, który ta strona dopisała jako wydatek; VAT podany
  ułamkiem trafia do Cennika w procentach; teczka etapu bierze faktury z zapasem 14 dni i oznacza te spoza okresu;
  „Do zapłaty → Zrealizowane” do budżetu z widoku 💸 „🤖 Zrealizowane – 2 miesiące (budżet)” (baza nie ma daty edycji).
  Testy: `tools/test_wydatki_sync.py`. Kod arkusza bez zmiany wersji.
- **Harmonogram**: data podana wprost przez inwestora zmienia Termin od razu (także krok „Bez odwrotu”); propozycją w ❓
  są tylko zależny krok „Bez odwrotu”, krok potwierdzony przez innych i terminy u innych; tabela „Status kroku – kto
  i kiedy zmienia” (pierwszy dzień prac → „W trakcie”).
- **Przegląd wieczorny i pogoda**: ostrzeżenie pogodowe w dniach pielęgnacji czyta też kroki „Zrobione” (`pogoda.md`,
  „Odczyt”) i datę wykonanej roboty z Uwag kroku; dostawa po terminie i pozycje Zakupów z problemem są pokazywane;
  przypomnienie o zakupach wg Rodzaju, tylko przed zamówieniem.
- **Dziennik, zakupy, etap, notatka**: dostawa materiału w umówionym dniu → pole Dostawa w 🧱 Zakupach, bez zadania;
  usterka = jedno zadanie „czekam na” dla ekipy; problem zamknięty na miejscu ma swoje miejsce; kolejna dopłata ekipy
  w tym samym etapie nie kończy się Błędem kolejki; porządki tygodnia jako blok 🔔.
- **Zdjęcia i kopie** (`tools/zdjecia.py`, `kopia.py`, `kopie.py`, `dokumenty.py`): cofnięcie rozłożenia przywraca też
  foldery przy pracy przez konektor i nie oznacza przebiegu jako cofniętego, gdy część plików nie wróciła; dziennik ruchów
  pisany po każdym przeniesieniu; data w nazwie folderu („8.11 …”) nie jest numerem kroku; data z `mdls` równa dacie
  skopiowania nie jest datą zdjęcia; blokada rozkładania po udanym planie (`plan --zablokuj`, `odblokuj`); tryb aplikacji
  kopii nie nadpisuje archiwum i odmawia przy pustym folderze Dysku; `dokumenty.py ustaw` nie połyka ostrzeżeń.
  Testy: `tools/test_dokumenty.py`.
- Mapa Notion budowy: ID „📝 Wpisów” jako miejsce ❓/🔔, pola 💸 (Zwrot, Nowa pozycja), nowy widok 💸; `model-3d` –
  zasoby z internetu tylko po zgodzie na listę.

## ja [1.27.0] – 2026-11-24 (POM-32, POM-25)

- POM-32 (`zadania`, `przeglad-dnia`, `przeglad-tygodnia-osobisty`, `uklad-wpisu.md`, mapa): nowe pole TASKS **Deadline**
  (checkbox). ☑ = termin twardy, puste = orientacyjny. „Po terminie” w odczytach, planie dnia (ramka, „⚠ Po terminie”)
  i przeglądach to odtąd tylko zadania z Deadline; orientacyjne po dacie – sam licznik, bez pytań „przesunąć czy zamknąć?”.
  Nowe zadanie dostaje ☑ tylko przy terminie twardym z wpisu albo z natury sprawy; nocne uzupełnianie luk pola nie rusza.
  Znacznik ❗ w planie dnia. „Czekam na” po dacie – bez zmian („przypomnij się”). `tools/migawka.py`: pole Deadline w migawce zadań.
- POM-25 (reszta): kontrole spójności pomysłów (P) i rozmów (R) tylko w przeglądzie tygodnia – nocny stosuje same
  odpowiedzi ☑; P czyta mały widok „🤖 Pomysły – kontrola wersji” zamiast całej tablicy (ok. 38 tys. znaków mniej co noc).
  Nocny przebieg nie pobiera schematów baz (20–40 tys. znaków każdy), przewodnika konektora Skrzynki przy pustym „Nowe”,
  a zapytania Jiry mają twardy limit 15 / 10 wyników. Pomiar i próg ostrzegawczy (tury, koszt) – w skrypcie automatu poza repo.

## dom-budowa [3.20.0] – 2026-11-24 (POM-32)

- `notatka`, `harmonogram`, `przeglad-tygodnia`, `budowa/references/wieczorem.md`, mapa i schemat TASKS: pole **Deadline**
  – zadanie budowy jest „po terminie” tylko z Deadline ☑ (reguła w `zadania`, plugin ja); zadań z terminem orientacyjnym
  przeglądy nie zgłaszają i nie proponują przesuwania dat. Mój termin wobec kogoś („do piątku dam znać”) → Deadline ☑.

## dom-budowa [3.19.3] – 2026-11-24

- HZ-16 (`koszty`, `wydatek-przeplyw.md`): brak informacji o sposobie płatności = gotówka; w kosztorysie tylko Sposób
  (Gotówka / Przelew), konto wyłącznie w budżecie domowym. Bez pytania o konto budowy i bez 🔔 `konto-budowy`; przelew
  bez konta we wpisie nie idzie do budżetu z wpisu – wejdzie z wyciągu przy zamknięciu miesiąca.

## ja [1.26.3] – 2026-11-24

- HZ-16 (`budzet`, `wpisy/references/pytania.md`): wydatek budowy bez konta = gotówka; usunięty klucz 🔔 `konto-budowy`.
  `tools/budzet/wpis.py`: bez polecenia `ustaw-konto-budowy` i klucza `konto_budowy` – bez konta w treści zawsze gotówka, bez uwagi.

## ja [1.26.2] – 2026-11-24 (ZP-4)

- `przeglad-tygodnia-osobisty`: linia „przebieg złoty należny / nie mieści się” z `wiedza_jakosc.py przypomnij` nie trafia
  do 🔔 `zdjecia-i-kopie` – to nie czynność inwestora. Przebieg złoty robi przed przebiegiem tygodniowym skrypt automatu
  (poza repo); gdyby linia wracała → Usterka.

## dom-budowa [3.19.2] – 2026-11-24 (ZP-4)

- `wiedza/references/indeks-jakosc.md`: opis `przypomnij` – gdy poprzedni przebieg złoty trwał ≥ 10 s, zostaje tylko linia
  „przebieg złoty należny”; w sesji Claude Code agent uruchamia `zloty` sam, w automatach robi to skrypt tygodniowy.

## ja [1.26.1] – 2026-11-19

Poprawki po recenzji paragonów i budżetu domowego.
- `paragon.py rozpisz` nie zastępuje paragonu rozliczonego – przypiętego do płatności z wyciągu (`przypiecia` i wiersze
  w `miesiace/*-zapis.json`) albo z zamkniętego miesiąca (jest `miesiace/RRRR-MM-zapis.json`): kod 1, poprawka ręcznie
  w arkuszu. Inny paragon z tą samą datą, sumą i sklepem → kod 1 (możliwy dubel), chyba że `--mimo-to`; zdjęcie wklejone
  w sesji: `--id c<RRRRMMDD>-<suma w groszach>`. Zwykły wpis z ID bloku paragonu jest zastępowany razem z grupą;
  `wpis.py dodaj` odmawia ID paragonu, `wpis.py usun` usuwa wszystko, co pasuje.
- `arkusz_budzetu.py sync`: bezpiecznik – część paragonu z `kwota_z_wyciagu` przy innej kwocie niż w znaczniku (nowe pole
  `kwota`) albo z `zostal` przy usunięciu to błąd (✗, kod 1 → 🔔). `sync` trzyma `flock` przez cały przebieg, `blokada
  zaloz` czeka na niego do 120 s i odnawia czas; procedura `budzet` C.3 – odnowienie po 30 min, po wygaśnięciu od nowa.
- `paragon.py pobierz`: błędy połączenia i adresu (`HTTPException`, `ValueError`) bez adresu w komunikacie; typ pliku po
  nagłówku przy `application/octet-stream`; HEIF jak HEIC; nieudana zamiana HEIC → błąd. `rozpisz`: kwoty z separatorem
  tysięcy, czytelny błąd przy trzech miejscach po przecinku.
- Skrypt arkusza (nadal `WERSJA = 1`): `popraw` uzupełnia formuły M:N i formaty wiersza po przerwanym `dopisz`;
  `wspolne.arkusz()` zostawia niepełny wiersz z ID w O, więc import nie dopisze drugiego.
- `przenies.py --arkusz`: odrzucony wiersz zapasowy z ID wyciągu daje przypięcie do wiersza z synchronizacji (ID wyciągu
  i kwota). `importuj.py`: „już w arkuszu” tylko przy płatności w ręcznym wierszu; ID wyciągu w kilku wierszach grupy →
  zwrot i korekta w największej części (`wspolne.indeks_id`).
- `paragony.md`: przykład z sumą i `--budowa`, adres podpisany nie trafia do notatek, wyjątek „część bliska sumie”, wiersz
  z datą zamkniętego miesiąca; `budzet` C.9 – nazwij taki wiersz w podsumowaniu. Testy (recenzja 1, 2, 4, 6–11, 13, 14),
  atrapa Node.

## ja [1.26.0] – 2026-11-19 (POM-30)

Paragony ze zdjęcia: rozpisanie na kategorie, metoda płatności i podział płatności z wyciągu bez dublowania wydatków.
- Nowy `tools/budzet/paragon.py`: `pobierz` (zdjęcie albo PDF z adresu pliku Notion → `.dom/budzet/paragony/`, tylko https
  i hosty plików Notion, limit rozmiaru, bez nadpisywania, HEIC → JPG przez `sips`) i `rozpisz` (pozycje z kategoriami od
  modelu → suma na kategorię, rabaty i kaucje metodą największych reszt na groszach, kontrola suma części = suma paragonu
  co do grosza; niezgodność, nieznany skrót albo brak „kto i czym” → kod 1, nic się nie zapisuje). Części `w<id>-1…n`
  z polem `grupa` i `paragon`; to samo ID zastępuje cały paragon, `--budowa` dla części Inwestycja › Dom, `--proba`.
- `wpis.py usun` z ID wpisu albo części usuwa cały paragon; Notatki wiersza „z paragonu – sklep, razem, części”.
- `importuj.py`: lista drugiej osoby porównuje z sumą paragonu (równa → „już z paragonu”, równa jednej części → wchodzi,
  bliska – do pięciu złotych → strona decyzji „możliwy duplikat paragonu”); wpis z `--budowa` bez pary w wyciągu nie pyta „nie ma
  w kosztorysie”. Przypięcie płatności z karty do całej grupy (z korektą groszy na największej części) – testy.
- Procedura `budzet` (A: paragon, wyjątek od „brak szczegółów = gotówka”) i nowe `references/paragony.md`; `wpisy` (zdjęcie
  paragonu → `budzet`, bez „kto i czym” → ❓), `skrzynka.md`, router `ja`, `AGENTS.md`, `docs/budzet-arkusz.md`, README
  (konektor Notion – zapas: zdjęcie wklejone w sesji).
- Testy: `tools/test_budzet_paragon.py` (rozpisanie, pobieranie bez sieci, grupa w pliku, lista drugiej osoby, karta,
  przełom miesiąca, paragon mieszany, poprawka i usunięcie, synchronizacja grupy z atrapą arkusza).
- `AI/automaty/przeglad.py` (poza repo, osobna łatka): pozwolenia `paragon.py pobierz` i `paragon.py rozpisz` w przebiegach,
  zakaz w trybie rozkminki.

## dom-budowa [3.19.1] – 2026-11-19 (POM-30)

- `koszty/references/wydatek-przeplyw.md`: paragon mieszany (część na budowę → strona 💸 i `paragon.py rozpisz --budowa`),
  stan po POM-29 – gotówka i wydatki z wpisów w arkuszu budżetu od 1.12.2026 w ciągu godziny, starsze przy zamknięciu;
  płatność z wyciągu przypina się do wiersza z wpisu; zwrot z wpisu to własny wiersz z kwotą ujemną.
- `koszty` (B) i router `budowa`: zdjęcie paragonu z „kto i czym”, także mieszanego, prowadzi procedura `budzet`
  (`references/paragony.md`); tu wraca tylko strona 💸 dla części budowlanej.

## ja [1.25.0] – 2026-11-19 (POM-29)

Budżet domowy: każdy wydatek z wpisu od razu w arkuszu „Budżet domowy”, zamknięcie miesiąca bez dubli.
- Nowy `tools/budzet/arkusz_budzetu.py` (`sync`, `sync --proba`, `kontrola`, `ponow`, `przypnij`, `sprawdz`, `kod`) i
  `docs/budzet-arkusz.md` z kodem osobnego, małego skryptu Apps Script arkusza budżetu (ping z wersją, odczyt kolumny O,
  dopisz / popraw / usuń po ID, przypięcie ID wyciągu do grupy wierszy z korektą kwoty – od razu pod paragony z POM-30).
  Zapisy z datą od 1.12.2026 idą do Transakcji w ciągu godziny (ID wpisu w O, Notatki „z wpisu”); listopad – przy zamknięciu.
- Znacznik wysyłki w `RRRR-MM-wpisy.jsonl` (wiersz, skrót treści, czas): wysyłane tylko zapisy nowe i zmienione, ręczna
  poprawka wiersza zostaje; `wpis.py dodaj` przenosi znacznik (także przy zmianie miesiąca), `wpis.py usun` zostawia znak
  usunięcia – `sync` kasuje wiersz w arkuszu. Pliki wpisów pod blokadą.
- `importuj.py`: płatność z wyciągu (do złotówki różnicy, ±4 dni, także przez przełom miesiąca) przypina się do wiersza z wpisu – kwota
  z wyciągu do D, ID wyciągu do O, bez nowego wiersza (`przypiecia`); wpis z karty z ID w O nie tworzy wiersza; wpis
  z ostatnich dni miesiąca bez pary czeka na import kolejnego (wcześniejszy przy krótkim wyciągu – decyzja i „Brakuje”); wiersze z wpisów poza regułą „wpisane ręcznie do dnia X”
  i bez scalania (jeden ID = jeden wiersz, także w `przenies.py`, który wpisuje też Notatki); bez listy gotówki
  (`--gotowka` i brak „lista wydatków gotówkowych” usunięte – gotówka tylko z wpisów); pole `grupa` łączy części płatności.
- `kontrola.py`: duplikat liczony z kolumną O (dwa wpisy o tej samej treści to nie duplikat).
- Procedura `budzet` (A.2, A.5, B.5, C.3, zasady), `references/arkusz.md` (formaty, formuły M:N, ID w O), README.
- Zapas bez skryptu: wpisy czekają w pliku, `sync` i `kontrola` kończą się kodem 0 jedną linią (kontrola także przy chwilowym
  braku połączenia); zamknięcie dopisuje brakujące
  wiersze po ID, przypięcia konektorem.
- `AI/automaty/przeglad.py` (poza repo, osobna łatka): `arkusz_budzetu.py sync` po każdym przebiegu, w nocy `kontrola`
  (wpis bez wiersza → 🔔 od razu), pierwsza linia „✗” w opisie komunikatu, pozwolenia `ponow`, `kontrola`, `wpis.py usun`.
- **Czynność inwestora (raz):** wkleić kod z `docs/budzet-arkusz.md` (sekcja 8) do Apps Script arkusza „Budżet domowy”,
  wdrożyć jako aplikację internetową (Ja, Każdy), dopisać `BUDZET_ARKUSZ_URL` i `BUDZET_ARKUSZ_SEKRET` do `.dom/sekrety.env`,
  sprawdzić `arkusz_budzetu.py sprawdz` i `sync --proba` (sekcja 6). 19.11: gotówkę z 1–17.11 dopisać jako wpisy.
- Poprawki po recenzji: `importuj.py` – płatność z wyciągu przed wierszami ręcznymi zajmuje tylko wpis, który ma już wiersz
  z ID w O; wpis tylko w pliku paruje się po nich, a płatność zajęta przez ręczny wiersz (1:1, ≈1:1, suma) albo
  zaimportowana wcześniej po ID = wpis już w arkuszu (bez dubla i bez decyzji z kategorią); wpis z końca poprzedniego
  miesiąca z płatnością z tamtego miesiąca – wiersz albo przypięcie w imporcie kolejnego; czekający wpis daje linię
  w „Brakuje”, gdy wyciąg nie sięga końca miesiąca. `arkusz_budzetu.py` – `juz` przy `dopisz` (ponow, zamknięcie) od razu
  `popraw` bieżącą treścią, potem znacznik; `blokada zaloz|zdejmij` na czas zapisu zamknięcia (sync czeka, 60 min);
  `kontrola` – trwały błąd (sekret, wersja, nagłówki) kod 1, sieć kod 0; `HTTPException` bez tracebacku; komunikat „wiersz
  zostaje”. `przenies.py --arkusz` – świeży odczyt pod blokadą: odrzuca wiersze z ID już w O, numery `zmiany`
  i `przypiecia` z odczytu (wiersz bez ID tylko przy zgodnej dacie, kwocie i koncie), bez dubla ID w O. Skrypt arkusza
  (nadal `WERSJA = 1`): `usun` zostawia wiersz z ID wyciągu (zdejmuje ID wpisu i dopisek), `dopisz` zapisuje ID w O
  najpierw i dokłada wiersze, gdy brak wolnych, opis / tag / Notatki jako tekst. Procedura `budzet`: B.4 zakres
  `A1:O`, C.3 pod blokadą, nowe wiersze tylko dopisaniem na końcu. Testy S1–S3b z recenzji.


## dom-budowa [3.19.0] – 2026-11-19 (POM-31)

Nowa pozycja kosztorysu na jedno „tak” – automat dodaje ją sam, wydatek idzie w tym samym przebiegu.
- `koszty` B.2: wydatek bez pasującej pozycji → ❓ z gotową propozycją („Nowa pozycja: 47 | Pozycja X | Materiał | kpl – tak?”)
  zamiast instrukcji dodania wiersza i „odpisz »dodane«”; po „tak” albo własnej nazwie strona 💸 z polem **Nowa pozycja**
  (tylko Rodzaj Wydatek i Wycena; wybrana Pozycja wygrywa, pole czyści `sync`). Nowy `koszty/references/nowa-pozycja.md`
  (propozycja, format pola, co robi automat, nowy etap w sesji – C, pierwsze sprawdzenie – D).
- `koszty` C.2: zasada „automat nie zmienia układu arkusza” zawężona – automatowi wolno tylko dodać wiersz pozycji
  w istniejącym etapie; niczego nie usuwa ani nie przenosi poza wycofaniem własnego, świeżo wstawionego wiersza. C.5 i
  `arkusze.md`: teksty nagłówków i etykiet czytane przez automat (⚙).
- Kod Apps Script **w wersji 5** (`docs/wydatki-arkusz.md`, sekcja 9): akcja `dodaj_pozycje` pod blokadą.
  - Wiersz wewnątrz etapu: przed ostatnią pozycją, przy jednej pozycji za nią; nigdy za ostatnią pozycją arkusza, bo zakresy
    sum `$5:$<n>` by go pominęły.
  - Formuły i formaty z pozycji z kompletem formuł; Lp i nazwa (jako tekst) od razu po wstawieniu; Lp = najwyższy numer etapu
    w Kosztorysie i w Wydatkach + 1; sumy nagłówka etapu poprawione.
  - Nagłówki i etykiety sprawdzane przed zmianą. Kontrola po zmianie: „Kontrola powiązań”, RAZEM KOSZTORYS, sumy nagłówka,
    komplet formuł, klucz, pusta Kontrola. Różnica albo wyjątek = wstawiony wiersz usunięty i błąd strony.
  - Wiersz etapu bez Lp = odmowa. Ta sama nazwa = istniejący Lp, o ile jego wiersz jest kompletny. Tryb `na_sucho`.
  - Operacja `wstaw` w `zmien`: puste wiersze w Kosztorysie, tylko wewnątrz pozycji.
- `tools/wydatki.py`:
  - `sync` obsługuje pole „Nowa pozycja”: dodaje pozycję, opcję w Notion, ustawia Pozycję, czyści pole i wysyła wydatek.
  - Kod < 5 → strony czekają (jak zwroty przy < 4).
  - **Bezpiecznik pierwszego użycia:** bez znacznika `<hub>/.dom/wydatki/nowa-pozycja-sprawdzona` akcja idzie tylko na sucho –
    istniejąca pozycja przechodzi, nowa czeka na pierwsze sprawdzenie w sesji.
  - Etap spoza Kosztorysu albo nagłówek bez pozycji, a także świeża blokada sesji dla tego etapu → strona czeka „Do arkusza”
    z dopiskiem w polu Błąd (bez 🔔). Sprawy dla sesji trafiają do `<hub>/.dom/wydatki/kosztorys-do-sesji.json`; czekanie ponad
    3 dni → kod 1 (🔔 z przebiegu).
  - Plany idą przed pingiem; własny plan rozpoznawany po Lp strony, nie po numerze wiersza.
  - Nowe polecenia: `nowa-pozycja "<etap> | <nazwa> | <typ> | <jedn.>" [--proba]`, `nowa-pozycja --potwierdz`,
    `sesja [--zablokuj | --odblokuj]`. Testy: `tools/test_wydatki_pozycje.py`.
- Sesja Claude Code bez pytania robi nowy etap (`koszty` C.7: konektor Arkuszy jak etap 47, kolumna A na końcu; bez konektora
  `migruj` z `wstaw`) i jednorazowe pierwsze sprawdzenie nowej pozycji (C.8). Wyjątek w zasadzie startu sesji (`CLAUDE.md`),
  blokada przeciw dwóm sesjom. Linię stanu uzupełnia `przeglad.py` (poza repo): „nowy etap kosztorysu: NN” / „nowa pozycja
  kosztorysu: pierwsze sprawdzenie”.
- `notatka/references/notion-schematy.md` (pole Nowa pozycja), `koszty/references/arkusze.md` (zakresy sum, gdzie wstawiać,
  ⚙ teksty), `docs/wydatki-arkusz.md` (sekcje 1, 2, 4, 5, 6, 8), `README.md` (konektory).
- **Czynność inwestora: zaktualizuj kod arkusza do wersji 5** (`docs/wydatki-arkusz.md`, sekcja 7, „Aktualizacja kodu”).
  Do tego czasu `wydatki.py sync` odkłada strony z polem „Nowa pozycja”. Pierwszą nową pozycję po wdrożeniu wstawi sesja
  Claude Code sama (C.8).

## ja [1.24.1] – 2026-11-19 (POM-31)

- `wpisy/references/pytania.md` C.8: wzorzec dla wydatku bez pozycji kosztorysu to teraz ❓ z gotową propozycją (wariant a),
  nie instrukcja dla inwestora. Jawny wyjątek od zakazu „czeka na sesję Claude Code”: nowy etap kosztorysu i pierwsze
  sprawdzenie nowej pozycji – przekazuje je sesji linia stanu (to samo w `przeglad-dnia`).

## dom-budowa [3.18.4] – 2026-11-18

- `koszty/references/arkusze.md`: nowy etap 47 Wyposażenie domu (stan Wykończenie) i zasada numeru nowego etapu – z zakładki
  szacunku AI, żeby etap kosztorysu nie kolidował z szacunkiem.

## ja [1.24.0] – 2026-11-18

Uproszczenie przepływu, faza 4 (D6) – rozkminki w ciągu dnia, wynik w ok. 2–3 h (P8–P9).
- Nowy `przeglad-dnia/references/rozkminka.md`: szybki zaznacza prośbę śladem `→ 🧠 rozkminka w toku RZ-<dd.mm>-<n>` i linią
  `ROZKMINKI:` (same tokeny, bez treści); osobny proces `przeglad.py rozkminka` (plist `pl.dom.przeglad-rozkminka`, 8:35–21:35)
  pisze wyłącznie podstronę pod nową stroną „🧠 Rozkminki” (pod Dziennikiem) i zwraca `WYNIK: <token> <url>`; następny szybki dodaje
  blok 🔔 z „Do decyzji” i zmienia ślad. Najwyżej 3 dziennie, po 22:30 i po dwóch nieudanych próbach – nocny (B.2a).
- **Bez plista wszystko jak dawniej** (ślad `→ 🧠 rozkminka wieczorem`, nocny B.2a): akapit „Rozkminki w ciągu dnia” dokleja `przeglad.py`
  tylko, gdy plist jest zainstalowany.
- `przeglad.py` (poza repo): `stan.json` pod blokadą pliku i z zapisem atomowym (P9); kolejka i lista gotowych rozkminek w `stan.json`.
- Tryb `rozkminka` ma dodatkowe zakazy (bez edycji stron i baz Notion, bez zapisów budżetu) – pisze tylko nową podstronę. Ostatnia rozkminka 21:35.
- Do sprawdzenia przy pierwszym przebiegu: dwa `claude -p` z tym samym logowaniem MCP Notion naraz (rozkminka czeka tylko na start szybkiego).
  Znane ograniczenie: komunikaty automatów (`problem`/`ustapil`) czytają i zapisują stan w dwóch krokach – rzadka kolizja może zgubić licznik.

## dom-budowa [3.18.3] – 2026-11-18

- `budowa`, mapa Notion budowy, `zrodla.md`: jedna baza „🤖 Zmiany asystenta” zamiast „Zmiany do harnessu” i „Pomysły na rozwój”.

## ja [1.23.0] – 2026-11-18

Uproszczenie przepływu, faza 5 (D8) – decyzja inwestora: pełna migracja.
- Trzy bazy (HZ „Zmiany do harnessu”, POM „Pomysły na rozwój”, ZP „🧯 Znane problemy”) połączone w „🤖 Zmiany asystenta”
  (`collection://41cf5982-09e7-812c-a004-000b7cb2af9f`) z polem Rodzaj: Zasada / Pomysł / Usterka. Strony przeniesione (47/47: 15 / 29 / 3),
  **adresy i treść bez zmian** – linki w CHANGELOG i Notion działają. Stare (puste) bazy w 🗄 Archiwum, nic nie usunięto.
- ID jako tekst `HZ-n` / `POM-n` / `ZP-n` (numery bez zmian; nowe: najwyższy numer prefiksu + 1). Pola: HZ „Rodzaj” → „Typ zmiany”;
  „Wdrożono w wersji” / „Rozwiązano w wersji” → „Zrobiono w wersji”; „Zgłoszono” – data kopiowana.
- Mapowanie statusów:

  | Nowy Status | HZ | POM | ZP |
  |---|---|---|---|
  | Nowy | pusty | Nowy | Nowy |
  | Czeka na mnie | – | Pytania do mnie | Czeka na mnie |
  | Przeanalizowany | – | Przeanalizowany | – |
  | Do zrobienia | Do wdrożenia | Do zrobienia | – |
  | W toku | – | – | W toku |
  | Zrobione | Wdrożone | Zrobione | Rozwiązany |
  | Odłożone | – | Odłożone | – |
  | Odrzucone | Odrzucone | Odrzucone | Zostaje |

- Nowy `rozwoj-harnessu/references/zmiany-asystenta.md` (pola, statusy, widoki, wpis „asystent: …”); `rozwoj-harnessu` A–D, `ja`, mapy Notion,
  `przeglad-dnia` (ZP, B.2), `kontrola-spojnosci-pomysly.md`, `pytania.md` C.5, `przeglad-tygodnia-osobisty`, README, AGENTS, CLAUDE – nowa baza i statusy.
- Poza repo: `samonaprawa/straznik.py` (ID bazy ZP → nowa baza), `pom-wdrazanie/pom.py` i `noc.py` (nazwa bazy w promptach).

## dom-budowa [3.18.2] – 2026-11-17

- `dokumenty`, `indeks.md`, `indeks-sedzia.md`, `indeks-jakosc.md`: bez odwołań do listy startowej (polecenia „posortuj dokumenty”, „odśwież indeks”).

## ja [1.22.0] – 2026-11-17

Uproszczenie przepływu, 3.1 (wersja P11) – decyzja inwestora 17.11.
- `CLAUDE.md`: lista wyboru na starcie sesji zastąpiona jedną linią stanu z `<folder budowy>/.dom/automaty/stan-sesji.txt` (pisze ją `przeglad.py`);
  bez pytań i bez POM/ZP; polecenia w trakcie sesji: „wdróż”, „zrób POM-n”, „przeanalizuj pomysły”, „zrób ZP-n”, „odśwież indeks”, „posortuj dokumenty”, „stan kopii”, „rozłóż zdjęcia”.
- `AGENTS.md` pkt 4, README, `docs/system-wiedzy.md`, `docs/wiedza-runbook.md`: opis startu zgodny z nowym (zasada 8).

## dom-budowa [3.18.1] – 2026-11-17

- `budowa`, `przeglad-tygodnia`: bez wzmianek o licznikach pomysłów (decyzja D7); `indeks-jakosc.md`: `przypomnij` w przeglądzie tygodniowym, nie na starcie sesji.

## ja [1.21.0] – 2026-11-17

Uproszczenie przepływu, 3.2 i 3.3 oraz P13 (bez zmiany opisu startu sesji – ta decyzja czeka na inwestora).
- 3.3 (D7): `przeglad-dnia` B.2 bez automatycznej analizy pomysłów (zostaje kontrola spójności grupy P); `rozwoj-harnessu` C: analiza tylko na
  prośbę; linia „🤖” i ☀️ Dziś bez „pomysły – n”; `ja` „Na starcie rozmowy” bez linii o Pomysłach; `przeglad-tygodnia-osobisty` bez POM.
- 3.2: ☀️ Dziś – liczba nowych i zmienionych dokumentów budowy z `dokumenty.py --dry-run` (tylko odczyt, tylko nocny; `ZAKAZANE` bez zmian);
  przegląd tygodniowy: stan zdjęć (`zdjecia.py stan`), kopii dokumentów (`kopia.py stan`) i przypomnienie jakości wiedzy (`wiedza_jakosc.py przypomnij`),
  problem → 🔔 `zdjecia-i-kopie`.
- P13: „wieczorny” → „nocny” w README, docs, `AGENTS.md` (tabela) i opisie pluginu; w `przeglad-dnia` adnotacja o kluczu technicznym `wieczorny`
  (klucze, etykiety, logi i `stan.json` bez zmian).
- Po recenzji: opis `przeglad-dnia` i README bez „analizy pomysłów”; klucz `zdjecia-i-kopie` w `pytania.md`; `zdjecia.py stan` opisany zgodnie z tym, co drukuje.
- P13: nowa podstrona „🧭 Jak to działa” pod „📘 Instrukcją obsługi” w Notion (ściąga z zasadami po fazach 1–3, przepływ wydatków, dostęp, rytm automatów); ID w mapie Notion.

## dom-budowa [3.18.0] – 2026-11-17

Uproszczenie przepływu, faza 2 – jeden przepływ wydatków (kosztorys + budżet domowy).
- Nowy `koszty/references/wydatek-przeplyw.md` – jedyne źródło reguły: wydatek na budowę do kolejki 💸 **i** do budżetu jako
  `Inwestycja › Dom`; „Do zapłaty” do budżetu dopiero po Zrealizowane (nocny przebieg, ten sam `--id`); „tylko kosztorys” → bez
  budżetu z notatką; zwrot jako wpływ „+”, który pomniejsza wydatek na dom. `koszty` B.5a tylko odsyła.
- Konto: Sposób = Gotówka → `--gotowka`; inaczej `konto_budowy` z ustawień budżetu. Brak klucza → jak dotąd (gotówka) + jeden
  blok 🔔 `konto-budowy` z prośbą o konto i jednorazową listą wpisów budowy na gotówce (dane bez zmian do odpowiedzi).
- Decyzja: przejście „Do zapłaty” → „Zrealizowane” robi nocny przebieg, nie `wydatki.py sync` (sync nie zna wyjątków reguły).

## ja [1.20.0] – 2026-11-17

- `tools/budzet/wpis.py`: `--budowa` bez konta w treści → konto `konto_budowy` z `ustawienia.json` (brak klucza – gotówka jak dotąd,
  z uwagą); nowy `--gotowka` wymusza gotówkę; nowe `ustaw-konto-budowy <skrót>` zapisuje klucz (przebieg wykonuje je po odpowiedzi w 🔔); `lista` oznacza wpisy budowy `[budowa]`.
- `tools/budzet/importuj.py`: zwrot („+”) z gotówki i kont bez wyciągu pomniejsza wydatek (wcześniej `abs()` go powiększał);
  także w działaniu („+30-5”) i przy szukaniu wiersza wpisanego ręcznie. Przychód i przelew z list – bez zmian.
- `tools/test_budzet.py`: testy przepływu jako procesy na zmyślonych danych w katalogu tymczasowym (`BUDZET_DANE`): przelew budowy
  + wyciąg = jeden wiersz, gotówka = jeden wiersz, ten sam `--id` = jeden wpis, brak `konto_budowy`, zwrot pomniejsza wydatek.
- `budzet` A.1/A.4, `wpisy/references/skrzynka.md`, mapa procedur `ja`: odesłanie do reguły; telefon zapisuje wydatek do Skrzynki
  (zamiast „nic nie zapisuj”).

## ja [1.19.0] – 2026-11-17

Uproszczenie przepływu, faza 1 (jedno wejście, dwa miejsca pytań, zakaz „czeka na sesję”).
- `wpisy`, `przeglad-dnia`: jedyne źródła wpisów to treść i podstrony „📝 Wpisy”, pozycje „Nowe” Skrzynki i odpowiedzi w ❓/🔔; bloki
  1. poziomu Dziennika i strony z widgetu przestają być czytane. Odpowiedź szybkiego: `Wpisy n · Skrzynka n`.
- Przejścia idempotentne (nowy `przeglad-dnia/references/przejscia.md`): 1.1 – stare źródła → Wpisy, znacznik: zdanie „Piszesz we 📝 Wpisach”
  w „Jak używać”; 1.2 – sekcja „❓ Czeka na Twoją odpowiedź” → bloki 🔔 (tylko nocny), znacznik: zdanie „Pytania są teraz we 📝 Wpisach (🔔)”.
- `pytania.md`: format B zastąpiony checkboxami w 🔔 (C.7: klucze `KS-…`/`RES-n`, limit 5 bloków z kontroli spójności na przebieg, odpowiedzi
  tylko w nocnym) i zakaz „czeka na sesję Claude Code” (C.8). Producenci: kontrole spójności (zadania, zakupy, rozmowy, suple, pomysły), research RES-n,
  luki w zadaniach, przegląd tygodnia (blok tylko pod nagłówkiem 🔔, jedna punktowa edycja).
- ☀️ Dziś: linia z liczbą otwartych ❓ i 🔔.
- `budzet` A.2: składnia `wpis.py` bez `--help`, jedno polecenie na wywołanie. `przeglad.py` (poza repo): zezwolenie `wpis.py --help`, prompty bez Dziennika/widgetu.
- Po recenzji: odpowiedzi na bloki `KS-…`, `RES-n`, `luki-zadan-…`, `porzadki-…`, `rozkminka-…`, `ZP-n` tylko w nocnym (szybki: ❓, automaty, 💸, `SP-n`); przejścia 1.1/1.2 tylko nocne; parser luk w zadaniach; producenci budowy (`przeglad-tygodnia`, `przygotowanie`) na 🔔.
- Poza zakresem tej wersji (decyzje inwestora): faza 4 i 5 wg sekcji 0a specyfikacji.

## dom-budowa [3.17.1] – 2026-11-17

- `koszty` B.2: wydatek bez pasującej pozycji kosztorysu → ❓ z instrukcją 3–4 kroków w arkuszu i „odpisz »dodane«”, potem `wydatki.py pozycje`
  i zapis wydatku (zamiast adnotacji „wymaga sesji Claude Code”). Mapa Notion budowy: źródła wpisów i 🔔.

## dom-budowa [3.17.0] – 2026-11-17

Prośba inwestora 17.11: lista poprawek do modelu 3D w Notion.
- `model-3d`: nowa sekcja „Lista poprawek inwestora” – baza „🏠 Poprawki modelu 3D” na stronie DOM jako skrzynka poprawek;
  na polecenie „wprowadź poprawki modelu” / „zrób M3D-n” asystent pobiera wiersze „Nowa” albo puste, wprowadza je w danych
  modelu i oznacza jako „Zrobiona” albo „Pytanie”. Droga zapasowa bez Notion: plik `POPRAWKI.md` w folderze modelu.
- `model-3d`: szczegółów wystroju wnętrz nie zmienia się bez prośby; zasoby z internetu dopiero po zgodzie na listę.
- Mapa Notion budowy, tabele procedur (`AGENTS.md`, README, `budowa`) – nowy wiersz / dopisek.

## ja [1.18.1] – 2026-11-17

- HZ-15 (`budzet`, sekcja A): wydatek wpisany zwykłym zdaniem, bez skrótu, konta i osoby, jest rozpoznawany jako wydatek –
  asystent sam przepisuje go na skrót i nie pyta o konto ani osobę (brak szczegółów = gotówka drugiej osoby); kilka
  wydatków w jednym wpisie dostaje osobne ID. Pytanie tylko o brakującą kwotę albo kategorię nie do dobrania.

## dom-budowa [3.16.0] – 2026-11-16

Nowa procedura `model-3d` (prośba inwestora 16.11) – model 3D domu i ogrodu w Blenderze, po którym można chodzić.
- `model-3d`: zmiany wyłącznie przez pliki danych i przebudowę skryptem (kontrola danych → przebudowa → zrzut przed/po),
  decyzje inwestora nadrzędne wobec rysunków, każde założenie do listy „do weryfikacji”, sprawy konstrukcyjne
  „do potwierdzenia z konstruktorem”. Dane, skrypty i zapisany model są w prywatnym folderze modelu (własne repo) –
  w harnessie tylko procedura.
- Droga zapasowa bez konektora Blendera: Blender bez okna (ten sam model – suma kontrolna w raporcie przebudowy),
  podgląd jako rendery; wiersz w tabeli „Konektory i drogi zapasowe” w README.
- Wiersze w tabeli procedur (`AGENTS.md`, README) i w mapie procedur `budowa`.

## ja [1.18.0] – 2026-11-16 (POM-27)

Strona 💼 WORK jako bazowy widok pracy (prośba inwestora 16.11).
- Dziennik produktywności przeniesiony ze strony Dziennika emocji na WORK (ID bez zmian); na górze WORK ramka z instrukcją,
  sekcje „🎯 Zadania” (widoki „🎯 Na dziś”, „📋 Tablica”) i „📓 Dziennik pracy” (widok „📓 Ostatnie dni”), niżej notatki
  inwestora bez zmian.
- `zadania`: zadania z pracy idą do bazy 🔨 TASKS na WORK (Project, Ticket), nie do TASKS z Obszar = Praca; „zrobiłem X”
  szuka też tam. Obszary „Zadanie”, „Status zadania” i „Praca – produktywność” w Notion zaktualizowane.
- Plan dnia (`uklad-wpisu.md`, D): wpisy o pracy z widoku „📓 Ostatnie dni” (wcześniej „🤖 Ostatni tydzień” – bez opisu
  pracy i bez wierszy bez godzin); mapa `ja` z nowymi widokami i układem WORK.

## ja [1.17.2] – 2026-11-15 (POM-22)

- `budzet`: import liczy korekty salda konta z Allegro (Allegro Pay do spłaty, zwroty z `oczekujace.json` z kwotą,
  przypomnienie o reszcie karty podarunkowej) – zwrot odjęty wcześniej, niż wpłynął, nie dubluje się w kolejnym miesiącu.

## ja [1.17.1] – 2026-11-15 (POM-22)

- `budzet` D: skąd biorą się różnice między oszczędnościami w dashboardzie a zmianą sald (ZEN, karta podarunkowa, Allegro Pay,
  zwroty po końcu miesiąca, puste salda) – jak je rozbić.

## ja [1.17.0] – 2026-11-15 (POM-22, POM-28)

- `budzet` jako całość: lista „co przygotowuje inwestor”, wydatki na bieżąco, zamknięcie, kontrola i przychód drugiej osoby
  z sald w jednej procedurze; układ arkusza i nowy rok w `references/arkusz.md`.
- Wydatek z wpisu w skrócie „kwota, konto, osoba, kategoria, opis” → `tools/budzet/wpis.py` (plik miesiąca w folderze
  danych, działa w przebiegu); zamknięcie miesiąca czyta go: gotówka i konta drugiej osoby jako wiersze z datą i opisem,
  konta z wyciągiem jako podpowiedź kategorii; ta sama pozycja z listy drugiej osoby jest pomijana.
- Import nie dubluje pozycji list i wpisów już wpisanych ręcznie (konto, kwota, kategoria) ani zaimportowanych (ID w kolumnie O);
  ID linii listy nie zależy od jej pozycji. Grudzień: wiersz przychodu z sald zgłaszany jako brak (nowy rok).
- `tools/budzet/kontrola.py`: kwota tekstem albo pusta, duplikaty, Osoba w wierszach kont drugiej osoby, wpływów i przelewów,
  złe pary kategorii, brak lub dwa wiersze przychodu z sald w miesiącu.

## dom-budowa [3.15.3] – 2026-11-15 (POM-28)

- `koszty` B.5a: zapłacony wydatek na budowę trafia też do budżetu domowego (procedura `budzet`, sekcja A) jako wydatek
  na dom – zamknięcie miesiąca nie pyta wtedy „nie ma w kosztorysie”.

## ja [1.16.6] – 2026-11-15 (POM-22)

- `budzet`: przelewy między osobami zapisywane bez Osoby (import i przeniesienie decyzji) – jak dotychczasowe wiersze.

## ja [1.16.5] – 2026-11-13 (POM-22)

- `budzet`: wpływy na konta drugiej osoby mają jej imię w kolumnie Osoba; wiersz „do dodania” w zakładce roku odejmuje je
  sam, więc nie liczą się podwójnie z przychodem z sald.

## ja [1.16.4] – 2026-11-13 (POM-22)

- `budzet`: dopasowanie ≈1:1 (ręczny wpis do złotówki różnicy, ±3 dni) – import nie dubluje zaokrąglonych wpisów; zasady
  o wpływach na konta drugiej osoby i o zakładce roku (kolory z formatowania warunkowego, unikalne podkategorie).

## dom-budowa [3.15.2] – 2026-11-13

- Rejestr sprzeczności: pytanie o niejasną decyzję z pola Decyzja trafia do „📝 Wpisy” (blok pod „🔔 Komunikaty asystenta”
  z okienkiem ❓ i ✍️), a nie do Dziennika „❓” – inwestor odpowiada tam asynchronicznie; odpowiedź domyka wiersz
  (prośba inwestora 13.11).

## ja [1.16.3] – 2026-11-13

- `wpisy/references/pytania.md` (format C) i przegląd dnia: blok 🔔 dla niejasnej decyzji SP-n (klucz `SP-n`), odpowiedź
  przy ✍️ = domknięcie wg `wiedza`, sekcja C.

## dom-budowa [3.15.1] – 2026-11-13

- Rejestr sprzeczności: tekst w polu Decyzja to odpowiedź inwestora – własny wariant, połączenie opcji albo rozstrzygnięcie
  części dylematu przegląd dnia domyka (Status, Uzasadnienie, Data decyzji, Konsekwencje, Notatnik, wiedza) z dopiskiem
  asystenta; pytanie w ❓ tylko przy „?”, „nie wiem”, otwartym „A albo B” lub sprzeczności; każdy przebieg ocenia wiersze
  od nowa, także z czekającym pytaniem (zgłoszenie inwestora 13.11 – decyzje wpisane 10.11 trzy noce bez zmian).
- HZ-14: Harmonogram aktualizowany od razu, gdy z rozmowy, wpisu lub innej procedury wynika zmiana terminu, kolejności
  lub zakresu kroku – Uwagi „Było X–Y”, data inwestora „Uzgodnione ustnie”, kroki zależne jako „Szacunek”, tabela „było → jest”.

## ja [1.16.2] – 2026-11-13

- Przegląd dnia i `wpisy`: ta sama granica „niejasnej” decyzji SP co w `wiedza` (dom-budowa 3.15.1); wyjątek bez inwestora
  dla terminu kroku podanego przez inwestora we wpisie (HZ-14).

## ja [1.16.1] – 2026-11-13 (POM-22)

- `budzet`: kwoty z odejmowaniem w listach skrótów (formuła w arkuszu), flaga `--salda-wpisane`, strona decyzji ukrywa
  końcówki numerów kart.

## ja [1.16.0] – 2026-11-12 (POM-22, POM-27)

- Nowa procedura `budzet` (POM-22, commit a2ba9ec): zamknięcie miesiąca budżetu domowego – import wyciągów, listy zamówień
  i list skrótów, dopasowanie do arkusza, strona decyzji, przeniesienie decyzji do Transakcji, nauka reguł; narzędzia
  `tools/budzet`, dane prywatne poza repo.
- Przegląd dnia w nocy o 2:00 zamiast 22:45 (prośba inwestora 12.11; plist poza repo): przebieg przed 18:00 dotyczy
  poprzedniego dnia i pisze plan na bieżący; krok 5 tnie zmiany zadań do dnia przeglądu z linii „Teraz”.
- Zakładka 💼: czwarte źródło – Twoje wpisy o pracy z Dziennika produktywności (Opis pracy → pierwsze zdanie „Wczoraj” na
  daily, przeszkadzajki → Blokery); obszar „Praca – produktywność” rozpoznaje też „praca:”, „jak mi poszło”, podsumowania dnia.

## ja [1.15.1] – 2026-11-12 (POM-27)

- Praca w planie dnia tylko na dni robocze: w piątek i sobotę wieczorem bez odczytów Jiry, PR-ów i WORK (zakładki 💼 nie ma);
  w niedzielę plan na poniedziałek z „Wczoraj” = piątek (prośba inwestora 12.11).

## ja [1.15.0] – 2026-11-12 (POM-27)

Zakładka 💼 Praca planu dnia z Jiry, kodu i PR-ów.
- `przeglad-dnia` B.6 i `uklad-wpisu.md`, D: trzy źródła – Jira przez serwer MCP `atlassian` (dwa zapytania, tylko odczyt,
  strona w lokalnej konfiguracji `.dom/praca.json`), plik `.dom/praca/dzien.json` z commitami i PR-ami Azure DevOps (skrypt
  poza repo, przed wieczornym przebiegiem) i lista WORK; sprawy łączone po numerze zgłoszenia. Sekcje: Na dziś, Na daily
  (wczoraj / dziś / blokery), PR-y, Pozostałe otwarte, w poniedziałek Tydzień. Nic w tych systemach nie jest zmieniane.

## ja [1.14.1] – 2026-11-12 (POM-26)

- `przeglad-dnia/references/uklad-wpisu.md`, D: szablon rozpisany dla każdej zakładki (pogrubiona sekcja i punkty pod nią,
  nigdy kilka sekcji w jednej linii); README i `AGENTS.md` opisują plan dnia zamiast „planu na jutro”.

## ja [1.14.0] – 2026-11-12 (POM-26)

Plan dnia do czytania rano – strona „☀️ Dziś” w zakładkach (prośba inwestora 12.11; część porządków z POM-25).
- `przeglad-dnia` B.8: wieczór nadpisuje stronę ☀️ Dziś (najwyższy poziom Private, w Ulubionych) planem na dzień planu
  (= dzień przeglądu + 1): ramka z max 3 najważniejszymi sprawami i zakładki 🧭 Przegląd (po terminie, czeka na Ciebie,
  najbliższe 7 dni), 🏗 Budowa, 🏠 Prywatne, 💼 Praca (zadania z bazy na stronie WORK – tylko widok – i ściąga na daily),
  📊 Wczoraj (liczby dnia). Historia: ten sam plan jako wpis na górze „📆 Przeglądy dzienne”, wstawiany bez czytania strony.
  Układ i szablon: `przeglad-dnia/references/uklad-wpisu.md`, D.
- B.6: jeden widok TASKS „🗓 Tydzień (7 dni)” zamiast „📅 Jutro – wszystko” i „📅 Dziś”; zakres liczony od dnia planu.
- `przeglad-tygodnia-osobisty` D: wpisy „📆 Przeglądy dzienne” starsze niż 14 dni idą do „🗃 Przeglądy dzienne – archiwum”
  bez pytania (wcześniej tylko propozycja).
- Mapa `ja`: strona ☀️ Dziś (na liście stałych stron – nigdy wpis z widgetu), widok bazy zadań z pracy, archiwum przeglądów.

## dom-budowa [3.15.0] – 2026-11-12 (POM-26)

Plan dnia – część budowy (razem z ja 1.14.0).
- `budowa`, „Wieczorem”: najbliższe 7 dni z nowego widoku Harmonogramu „🤖 Najbliższe 7 dni (plan dnia)” (mały odczyt),
  zakupy budowy z „Zamówić do” w 7 dni; zwrot do przeglądu dnia z punktami zakładki 🏗 (dziś na budowie, najbliższe kroki,
  do zamówienia, decyzje) i jednym punktem do ramki planu.
- `przeglad-tygodnia`: wpisy „📆 Przeglądy dzienne – budowa” starsze niż 14 dni idą do „🗃 Przeglądy dzienne budowy –
  archiwum” bez pytania.
- Mapa `budowa`: widok Harmonogramu i archiwum przeglądów budowy.

## dom-budowa [3.14.5] – 2026-11-12

Domknięcie czterech spraw odłożonych przy scalaniu nocy 11/12.11 (wymagały próby albo pomiaru).
- `wiedza`: `karty --do` liczy m jako trafienia poza **kartami pytań** (linia „trafienia poza kartami pytań: m”) – karty
  czynności obejmują całą bazę, więc „poza wszystkimi kartami” było zawsze 0 i próg trybu głębokiego m > 15 nie działał
  (W08-36). Pomiar na 176 zapytaniach z logu szukania: przed 0/176, po 35/176 (tematy bez karty pytań, np. instalacje).
  Procedury (`pytanie-do-bazy.md`, `tryb-gleboki.md`, `karty.md`, `indeks.md`) i `docs/system-wiedzy.md` z nową nazwą linii.
- `tools/wiedza.py publikuj --narzedzia ŚCIEŻKA/runner.py ŚCIEŻKA/pytania.py`: narzędzia trybu głębokiego do `narzedzia/`
  repo kopii (tylko te dwie nazwy, tylko repo prywatne, wysyłka przy różnym sha, sprawdzenie po niej); runbook, krok 4.
  Test `tools/test_wiedza_narzedzia.py`. Runner z W08-37 i `pytania.py` z W08-7 zsynchronizowane 12.11.
- Kontrola prywatności (`tools/build.py`): kwoty także z „tys.”, „mln”, „mld”, „k”, „złotych”, „zl”, „pln” (bez względu na
  wielkość liter; przykłady pisz „N tys. zł”), adresy z „al.” i „os.”, telefon stacjonarny („NN NNN NN NN”, także z +48)
  i numery z „0048” (P05-13). W drzewie 0 nowych trafień, w historii bez zmian (24 znane stare commity). Test
  `tools/test_build_wzorce.py`.

## dom-budowa [3.14.4] – 2026-11-12

Scalenie gałęzi nocnej samonaprawy z 11/12.11 (`noc/2026-11-11-*-przeglad`, `-13-wdrozenie`) na main po POM; zmiany z nocy
naniesione w układzie po POM (np. `budowa/references/wieczorem.md`).
- `budowa`: zwrot pieniędzy w trasowaniu (→ `koszty` B.7a); luźny wpis o przesunięciu kroku → `harmonogram` C; „Wieczorem”: jutro
  także otwarte wpisy Notatnika z Kiedy, a wieczorem wpisy budowy z kroku 1 tego przebiegu (`przeglad-dnia` B.9).
- `koszty`: brak daty wydatku = dzień wpisu bez pytania; duplikat (ta sama data i kwota) tylko z tego samego źródła; kol. P (VAT %)
  wśród chronionych przy korekcie wiersza. `tools/wydatki.py wycofaj` działa też z id strony bez myślników. Kod Apps Script bez zmian.
- `dziennik`: narzędzia także do 🧱; plan robót dodatkowych = cała pozycja; ślad WZ także w wierszu 🧱. Problemy w Dzienniku
  budowy: pole to historia, otwarte problemy liczone z Notatnika i TASKS; widok „⚠️ Problemy (wg dni)” (dawniej „⚠️ Otwarte problemy”).
- **Przeniesienie:** `docs/zdjecia-i-kopia.md` → `plugins/dom-budowa/skills/dziennik/references/zdjecia-i-kopia.md` – reguły zdjęć
  i dokumentów z telefonu są teraz w paczce pluginu (claude.ai); odesłania poprawione w repo i w narzędziach.
- `harmonogram`: „co mnie czeka” obejmuje otwarte wpisy Notatnika z Kiedy, bez zakupów Dostarczone i Nieaktualne; „Przesunięte”
  tylko dla przesuniętego kroku do potwierdzenia z ekipą (potem „Potwierdzone”), kroki zależne bez zmiany Statusu.
- `etap` B.3: nieodhaczone punkty bramek już wykonanych kroków → pytanie zbiorcze, nie blokada.
- `notatka`: bez Notion zapis do Skrzynki zamiast tabeli do wklejenia; relacja Krok przy wpisie o konkretnym kroku. „Do kogo”:
  opcje Geodeta / geotechnik, Dostawca, Urząd / gestor (mapa i schemat).
- `oferta` (`umowa.md`): zakres do umowy z wybranej oferty ekipy, nie z Cennika.
- `zakupy`: duplikat sprawdzany w widoku „🛒 Do zamówienia”; „zamówiłem” ustawia umówiony dzień dostawy.
- `dokumenty`: „Zmieniona treść” także dla dokumentów z przewodnika (bez .json), kopia przejmuje opis usuniętego oryginału,
  blokada indeksu przy równoległych sesjach, „Fotowoltaika” i „_Kopie umów” w indeksie, pliki tymczasowe Worda poza nim;
  nowa umowa → pole Dokument w Umowach; `_Przychodzące/` jedną linią w A.1.
- `wiedza`: pomiar kart na rdzeniu; dopełnienie karty bez powtórzeń rdzenia; listy podobnych od nowa po przebudowie indeksu
  i bez terminu, gdy poprzedni przebieg ich nie dokończył; tryb głęboki bez „Mac uśpiony”; droga zapasowa pomija Rejestr
  „Nieaktualne”; runbook – zaplanowane zadania claude.ai to martwa droga. `wiedza_karty.py aktualizuj` kończy się kodem 1 przy
  samych błędach modelu (test `tools/test_wiedza_karty.py`).
- `przeglad-tygodnia`: `publikuj --teraz` dopiero przy kopii starszej niż 26 h; `historia_mb` ponad 500 → `publikuj --reset`.
- Kontrola prywatności (`tools/build.py`, hooki): ścieżki z polskimi znakami, treść plików bez względu na rozszerzenie (UTF-16,
  cp1250), commity scalenia, NFC w imionach, słowa bez ogonków i przy wielu spacjach, linie „#” w wiadomości; `.gitignore`
  dla eksportów i multimediów; brak listy słów zakazanych zatrzymuje walidację (świadomie bez listy – `DOM_BEZ_LISTY=1`);
  description z „: ” albo „ #” bez cudzysłowu odrzucany; odesłania `references/` sprawdzane we wszystkich plikach .md
  pluginów; blokada dwóch buildów naraz.

## ja [1.13.6] – 2026-11-12

- `wpisy` (`references/pytania.md`, A): technika zapisu okienka ❓ – blok wpisu zastąpiony w całości blokiem z okienkiem jako
  dzieckiem (sprawdzone 12.11 w Notion: zamiana akapitu na `<p>` z `<callout>` i punkt listy z wciętym okienkiem działają;
  doklejenie wciętego okienka za tekstem akapitu wpisuje znaczniki jako tekst) (D04-12).

## ja [1.13.5] – 2026-11-12

Scalenie gałęzi nocnej samonaprawy z 11/12.11 – jak dom-budowa 3.14.4.
- `rozwoj-harnessu`: odrzucony wpis skrzynki dostaje Status „Odrzucone”; zmiana kodu Apps Script → krok dla inwestora
  w podsumowaniu i CHANGELOG; zgłoszenie obowiązuje w rozmowach od teraz, w automatach Maca po wdrożeniu (A.3–4).
- `zadania` B.2: status kroku Harmonogramu po „zrobiłem” zmienia odbiór / relacja z końca kroku; jak znaleźć pozycję 🛒
  z poziomu zadania; zadanie zakupu budowy „na już” DONE → Status pozycji w 🧱 (Dostarczone albo Zamówione); zadanie „Zamówić
  suple” DONE → Buy = nie wymienionym suplementom, ARCHIVED → Buy zostaje (także `przeglad-dnia` krok 6). Zakupy pkt 4:
  „kupiłem X” bez pozycji w 🛒 – bez zakładania, ślad „zakup bez pozycji na liście”.
- `przeglad-dnia`: godziny przebiegów z launchd; krok 3 dostaje wpisy budowy z kroku 1.
- `przeglad-tygodnia-osobisty`: porządki do zatwierdzenia jako to-do w „❓” Dziennika; archiwum przed zapisem wpisu (jedna edycja).
- `wpisy`: zamiany tylko w przenoszonym bloku i odczyt kontrolny Dziennika po edycji; godziny przebiegów; `skrzynka.md` bez
  obietnicy czyszczenia „Przetworzone” przez przegląd tygodnia.

## dom-budowa [3.14.3] – 2026-11-12

- `koszty` / `tools/wydatki.py gotowka`: kolumna „z rezerwą” nie dolicza rezerwy do etapu 08 (bez rezerwy od rezerwy); materiał i „Inne” etapu obcinane do zera osobno – przekroczony materiał nie zjada niewydanych „Inne”; 2 testy.
- `etap` / `budowa` / `harmonogram`: bez codziennej prognozy w wieczornym przeglądzie – ostrzeżenie (jedna linia, tylko przy przekroczonym progu) w dniu roboty wrażliwej wpisanej z datą w Uwagach kroku i przez 7 dni pielęgnacji betonu.
- `przeglad-tygodnia`: kontrola kroków pomija zadania i kroki w koszu; H2 z wyborem DONE albo ARCHIVED.
- `AGENTS.md`: wariant techniczny asystent wybiera sam – blok 🛑 tylko dla decyzji budowlanych, kolizji i niejasnych wpisów.

## ja [1.13.4] – 2026-11-12

- Pytania do inwestora (`wpisy/references/pytania.md`): sprawy techniczne rozstrzyga asystent; pytania tylko o budowę i czynności, których asystent nie zrobi; każda sprawa czekająca na inwestora ma ślad w „📝 Wpisy”. ZP „Czeka na mnie” → od razu blok 🔔 (`rozwoj-harnessu` D, `przeglad-dnia` uzupełnia brakujące wieczorem).
- `przeglad-dnia` (kontrola spójności): H – kosz pomijany, H2 DONE albo ARCHIVED; R – „porozmawia / pogada / rozmow” w dowolnym miejscu nazwy (Dziecko, Prywatne); Z3 – pytanie ☑ z proponowaną datą, tylko zakupy zmienione od wczoraj; Z4 – „przeniesione do 🧱” → research zamknięty z dopiskiem „zakup przeniesiony”.
- `tools/pomysly_wersje.py`: CHANGELOG z gałęzi main (`git show`), zapas – plik z ostrzeżeniem; testy.
- `tools/kopie.py`: stan kopii dokumentów odczytem z zapasem jak `kopia.py`; zaległy dysk zewnętrzny dla `AI/*` → ⚠; brak gita i uszkodzony rejestr albo stan – komunikat zamiast wyjątku; testy.
- `ja` zasada 8, `rozwoj-harnessu` B.7: przy wdrożeniu tylko sekcje „📘 Instrukcji obsługi”, których dotyczy zmiana; kopia offline raz w miesiącu (`przeglad-tygodnia-osobisty`).

## dom-budowa [3.14.2] – 2026-11-12

- Ponowne scalenie gałęzi pomysłów z main po kolejnej nocy samonaprawy (wydania 3.12.6–3.12.10 niżej). Konflikty tylko w numerach wersji, CHANGELOG i zapisie zwijanych bloków w `wpisy` (zostaje zapis z `<toggle>` z main i krok o rozkminkach z gałęzi pomysłów).

## ja [1.13.3] – 2026-11-12

- Scalenie z main (ja 1.12.5) – jak dom-budowa 3.14.2.

## dom-budowa [3.14.1] – 2026-11-11

- Scalenie gałęzi pomysłów `pom/2026-11-11-razem` (wydanie 3.13.0 niżej) z nocną samonaprawą na main (wydania 3.12.2–3.12.5 niżej). Bez zmian treści poza tym, co wnoszą obie strony. Numer wyżej niż obie strony i wyżej niż numery robocze gałęzi POM (do 3.14.0), żeby się z nimi nie mylił.

## ja [1.13.2] – 2026-11-11

- Scalenie gałęzi pomysłów `pom/2026-11-11-razem` (wydanie 1.13.0 niżej) z nocną samonaprawą na main (wydanie 1.12.4 niżej). Bez zmian treści poza tym, co wnoszą obie strony. Numer wyżej niż obie strony i wyżej niż numery robocze gałęzi POM (do 1.13.1), żeby się z nimi nie mylił.

## ja [1.13.0] – 2026-11-11 (POM-13, POM-11, POM-12, POM-14, POM-20, POM-3, POM-7, POM-21, POM-15)

Wspólne wydanie pomysłów z gałęzi `pom/2026-11-11-*` (scalone na `pom/2026-11-11-razem`); numery robocze z tych gałęzi (1.12.4–1.13.1) nie wychodzą osobno – wpis `ja [1.12.4]` niżej to osobne wydanie nocnej samonaprawy na main.

**POM-13 – kontrola spójności: zadanie budowy ↔ krok Harmonogramu (flagi, bez zmiany dat)**
- `przeglad-dnia`: nowy krok 5a „Kontrola spójności” (wieczorem, na wierszach kroku 5 z relacją Harmonogram) i licznik
  „spójność” w linii „🤖”; reguły H1–H4, odczyt i format flag – nowy `references/kontrola-spojnosci.md` (wspólna tabela
  dla serii „Kontrola spójności”: kolejne grupy dopisuj jako własne wiersze). Tylko pytania „❓” z kluczem `KS-…`;
  zmiana dopiero po ☑ inwestora, Terminów kroków nie zmienia nigdy.
- Warunek wstępny z analizy sprawdzony 11.11: widok TASKS w trybie view zwraca relację Harmonogram (adresy kroków).

**POM-11 – kontrola spójności: zakup Kupione ↔ zadanie „Kupić X” (i „Kupione dnia”)**
- `przeglad-dnia`: nowy krok 5b (wieczorem) i liczniki „zakupy” / „spójność” w linii „🤖”; reguły Z1–Z4, odczyt i format flag –
  nowy `references/kontrola-spojnosci-zakupy.md` (grupa Z serii „Kontrola spójności”, klucze `KS-Z…`). Zakup Kupione / Odpuszczone
  przy otwartym zadaniu i zadanie zamknięte przy zakupie „Do kupienia” → tylko pytanie „❓” (zmiana po ☑ inwestora);
  sam uzupełnia „Kupione dnia” (data ostatniej edycji) i zamyka research przy kupionej rzeczy.
- `zadania` (Zakupy, pkt 4): odesłanie do kroku 5b; `ja/references/notion-mapa.md`: nowy widok bazy 🛒 Zakupy
  „🤖 Spójność – zamknięte zakupy (przegląd dnia)” (utworzony w Notion 11.11).

**POM-12 – kontrola spójności: zadanie „Porozmawiać z…” ↔ temat w „💬 Do przegadania”**
- `przeglad-dnia`: nowy krok 5c (wieczorem) – grupa **R** serii „Kontrola spójności”, nowy
  `references/kontrola-spojnosci-rozmowy.md` (klucze `KS-R…`). Zadanie „Porozmawiać z…” DONE, a temat nadal na liście osoby →
  tylko pytanie „❓” (max 3 odczyty stron osób na przebieg, dopasowanie po dacie When − 3 dni i słowach kluczowych, bez
  jednoznacznego kandydata – bez flagi); po ☑ pod tematem zagnieżdżony punkt „✅ przegadane”, nic się nie przenosi
  (🗄 Archiwum nie przyjmuje wpisów, „💞 Relacja” go nie ma). ARCHIVED nie jest flagowane; treści tematów nie ma w logu.
- `przeglad-tygodnia-osobisty` (pełny przebieg tygodniowy), `ja` zasada 9, `dziecko` pkt 4, README: odesłania do kroku 5c.

**POM-14 – kontrola spójności: suplement z Buy = tak przy statusie BREAK / SUSPENDED (grupa S1)**
- `przeglad-dnia` (krok 6, wieczorem): wstrzymane suplementy z Buy = tak nie wchodzą do licznika „kupić” ani do zadania „Zamówić
  suple”; pokazane osobno jako „do sprawdzenia” (`kupić: n (+ k do sprawdzenia)`) i jedno zbiorcze pytanie „❓ Odznaczyć Buy?”
  z kluczem `KS-S1-…` (propozycja: tak). Buy odznacza się dopiero po ☑ inwestora; bez nowych baz ani pól.
- Nowy `przeglad-dnia/references/kontrola-spojnosci-suple.md` (reguła, odczyt odpowiedzi, wyciszenie, czego nie robić);
  `suple` („Odczyt”): wstrzymane wymieniane osobno.

**POM-20 – instrukcja obsługi całego systemu dla człowieka**
- Nowa strona Notion „📘 Instrukcja obsługi” pod 📌 DASHBOARD (obok 🗺 Mapy Notion): na start, na co dzień, reguły
  z uzasadnieniem, „co się stanie, gdy…”, gdzie co jest, utrzymanie (przebiegi, logi, kody, koszty, tokeny), gdy coś nie
  działa, zmiana harnessu a telefon, odtworzenie od zera, słowniczek, najważniejsze decyzje; każda sekcja z linią „Stan:”.
  Kopia offline poza repo: `AI/Instrukcja obsługi.md` w folderze budowy.
- `ja`, zasada 8, i `rozwoj-harnessu` B.7: instrukcja na liście miejsc aktualizowanych przy każdym wdrożeniu (z kopią offline).
- `przeglad-tygodnia-osobisty`, krok 3: pierwszy przegląd w miesiącu wypisuje sekcje instrukcji z „Stan:” starszym
  niż 60 dni i tokeny wygasające w 30 dni.
- Mapa `ja/references/notion-mapa.md`: nowa strona (ID) na liście stron pod DASHBOARD; README – odnośnik „Dla człowieka”.

**POM-3 – poranny brief w dniu robót – wariant „Jutro + pogoda”**
- `przeglad-dnia`: krok „Budowa” bierze z przeglądu budowy także ostrzeżenie pogodowe; osobny poranny brief z powiadomieniem
  odłożony do startu robót (przebieg launchd, bez zaplanowanych zadań na claude.ai).

**POM-7 – przegląd dnia z rozkminką i czytelnym układem**
- `przeglad-dnia`: nowy krok B.2a – rozkminki tylko na wyraźną prośbę z wpisu (max 2 na wieczór, tylko odczyt, wynik
  w sekcji „🧠 Rozkminka”, zapisy do baz dopiero po „tak” w „❓”); krok 8 – wpis w punktach, pilne na górze.
- Nowy `przeglad-dnia/references/uklad-wpisu.md`: jeden zapis zwijanego nagłówka (`<toggle heading="h2">`, nigdy
  `{toggle="true"}` ani `<details>`), sprawdzenie przed zapisem, układ sekcji i szablon wpisu dnia.
- `wpisy`: prośba o rozkminkę w przebiegu bez inwestora → ślad `→ 🧠 rozkminka wieczorem`; bloki dni i „Szczegóły”
  zapisywane jako `<toggle>` (także w `references/pytania.md`).
- `przeglad-tygodnia-osobisty`: ten sam układ wpisu, cotygodniowa naprawa zepsutych nagłówków dni, propozycja archiwum
  przeglądów dziennych starszych niż 14 dni (za zgodą).

**POM-21 – kopie zapasowe – plan i kontrola**
- Nowy plan kopii `docs/kopie-zapasowe.md`: trzy warstwy (dysk zewnętrzny, chmura, eksport usług), pozycje z terminami,
  rytm inwestora, odtworzenie, decyzje przyjęte do potwierdzenia (`.dom` tylko na zaszyfrowanym dysku zewnętrznym, bez Time Machine
  na nieprywatnym Macu, terminy 7/30/90 dni).
- Nowe narzędzie `tools/kopie.py` (`stan [--cicho|--json]`, `potwierdz <pozycja> [data]`) – kontrola tylko do odczytu:
  kopia dokumentów, repozytoria `AI/*` (zdalne, niewypchnięte, niezacommitowane – bez `fetch`), kopia wartości arkusza,
  rejestr kopii ręcznych, Time Machine i wolne miejsce; testy `tools/test_kopie.py`.
- `przeglad-tygodnia-osobisty`: linia „Kopie” we wpisie tygodnia, pozycje ⚠/✗ jako komunikat 🔔 `kopie-zapasowe`
  (`wpisy/references/pytania.md`, C); `ja`: wiersz mapy „stan kopii”, „zrobiłem kopię na dysk”.
- `CLAUDE.md` (opcja startowa „Zdjęcia i kopia”), README, `docs/zdjecia-i-kopia.md` – odnośniki do planu.

**POM-15 – kontrola spójności: status pomysłu ↔ stan wdrożenia (grupa P)**
- `przeglad-dnia` (krok 2, wieczorem): na wierszach bazy pomysłów, bez dodatkowego odczytu – „Zrobione” bez „Zrobiono w wersji” (P1),
  „Do zrobienia” / „Przeanalizowany” przy wypełnionej wersji (P2) lub wdrożeniu z CHANGELOG (P3), „gałąź … czeka na scalenie”
  już scalona (P4). Pole wersji uzupełnia się tylko z nagłówka CHANGELOG z numerem POM; Status zmienia dopiero ☑ inwestora
  (pytanie „❓”, klucz `KS-P…`). Wdrożenie oznaczone „częściowo” nie jest flagowane.
- Nowy `przeglad-dnia/references/kontrola-spojnosci-pomysly.md` (reguły, przebieg, odpowiedzi, czego nie robić) i
  `tools/pomysly_wersje.py` (+ `test_pomysly_wersje.py`) – wersje z CHANGELOG dla POM-n; tylko biblioteka standardowa.
- `rozwoj-harnessu` (B.4, C): nagłówek wpisu CHANGELOG ma numer POM `(POM-n)`; wdrożenie częściowe – „(częściowo)” w polu wersji.
- README: opis przeglądu dnia i narzędzie. Decyzje z analizy: POM-8 już „Zrobione” (4.11), POM-7 „Zrobione” w gałęzi – bez zmian w Notion.
- Przebieg poza repo potrzebuje uprawnienia `Bash(python3 tools/pomysly_wersje.py:*)` w NARZEDZIA – bez niego czyta CHANGELOG
  bezpośrednio.

**Integracja:** `kontrola-spojnosci.md` (5a) wymienia wszystkie grupy serii (Z, R, S1, P) i ich pliki; linia „🤖” i „Czeka
na Ciebie” mają liczniki wszystkich grup; limit 5 nowych flag `KS-…` na przebieg jest wspólny dla wszystkich grup; kolejność wieczoru: 1–2a, 5, 5a–5c, potem 3, 4, 6–10.

## dom-budowa [3.13.0] – 2026-11-11 (POM-13, POM-3, POM-16, POM-7, POM-5, POM-2, POM-4)

Wspólne wydanie pomysłów z gałęzi `pom/2026-11-11-*` (scalone na `pom/2026-11-11-razem`); numery robocze z tych gałęzi (3.12.2–3.14.0) nie wychodzą osobno – wpisy `dom-budowa [3.12.2]`–`[3.12.5]` niżej to osobne wydania nocnej samonaprawy na main.

**POM-13 – kontrola spójności: zadanie budowy ↔ krok Harmonogramu (flagi, bez zmiany dat)**
- `przeglad-tygodnia` („Spójność”): pełny przebieg kontroli zadania ↔ krok Harmonogramu; `harmonogram`: odesłanie do kontroli
  spójności i zasada podpinania zadań do kroków relacją.

**POM-3 – poranny brief w dniu robót – wariant „Jutro + pogoda”**
- `etap/references/pogoda.md` (nowy): jedna tabela progów pogodowych robót `[opinia]` (do potwierdzenia z kierownikiem i Bazą
  wiedzy) i zasady prognozy na jutro (miejscowość ze ściągi w Notion, tylko miejscowość do wyszukiwania, `[internet]`, brak
  prognozy nie blokuje przeglądu).
- `budowa`, „Wieczorem”: gdy jutro są roboty na budowie, „Jutro – plan” dostaje linię „Pogoda jutro” i ostrzeżenie przy kroku
  „bez odwrotu”; `etap` (A.6, B.6) i `harmonogram` odsyłają do progów z `pogoda.md`.

**POM-16 – przypomnienie o zakupach budowy z wyprzedzeniem wg Rodzaju**
- `budowa` („Wieczorem”, krok 2) i `zakupy`: przypomnienie o zakupie budowy z wyprzedzeniem wg Rodzaju – „Zamówić do” = „kupić
  najpóźniej”, przegląd dnia budowy przypomina Materiał 7 dni, Drobnicę i resztę 2 dni przed terminem (tylko pozycje przed
  zamówieniem; jedna zbiorcza linia dziennie, bez pushu na telefon – decyzja (b) inwestora).

**POM-7 – przegląd dnia z rozkminką i czytelnym układem**
- `budowa` „Wieczorem”: wpis przeglądu dnia budowy w punktach wg `przeglad-dnia/references/uklad-wpisu.md` (plugin `ja`),
  rozkminka tylko przekazana z przeglądu dnia; w tabeli luźnych wpisów – prośba o rozkminkę.
- `przygotowanie`: sekcja „Bez inwestora” – karta do przeglądu dnia, nowe pytania do Notatnika dopiero po „tak”.
- `przeglad-tygodnia`: wpis jako `<toggle heading="h2">` w punktach, naprawa nagłówków na stronie przeglądów dziennych
  budowy, propozycja archiwum wpisów starszych niż 14 dni.

**POM-5 – budżet w czasie – ile gotówki potrzebuję w danym miesiącu**
- `tools/wydatki.py gotowka` – tylko odczyt: kopia arkusza (Etapy, Wydatki „Do zapłaty”, rezerwa z Podsumowania)
  + kroki Harmonogramu z Notion → tabela po miesiącach (do zapłaty, transze ekipy, materiał i inne, razem, z rezerwą,
  „bez daty”, „po terminie”); zapas bez Notion: `--harmonogram PLIK`; testy `tools/test_gotowka.py` na zmyślonych danych.
- `koszty`: D.4 jako widok miesięczny z nowym `references/gotowka.md` (reguły, trzy drogi – skrypt, konektor, eksport –
  i format odpowiedzi); `references/arkusze.md` – proponowany układ zakładki „Płatności” (arkusz bez zmian).
- `budowa`: „ile gotówki potrzebuję w …” w tabeli kierowania do `koszty`. `przeglad-tygodnia`: linia „Gotówka” (bieżący i następny miesiąc); `harmonogram` B: przesunięcie kroku zmienia miesiąc
  płatności; `docs/wydatki-arkusz.md` §5 i README – nowe polecenie.
- Reguły przyjęte nocą bez inwestora (do potwierdzenia): transza w miesiącu końca ostatniego kroku etapu, materiał w miesiącu
  startu, rezerwa na cały miesiąc.

**POM-2 – Książka domu**
- Nowa procedura `ksiazka-domu`: rozdział etapu po odbiorze (stały układ ośmiu sekcji – `references/szablon-rozdzialu.md`),
  część „Gdzie co biegnie” (punkty od dwóch stałych punktów, strefy „nie wiercić / nie kopać”), odczyt, przeglądy
  i spis dokumentów, droga zapasowa bez Notion; nawyki zbierania danych jako propozycja (`references/nawyki.md`).
- Notion: strona „📘 Książka domu” na dole DOM (szkielet z zakładkami, wzmianka w 🗂 Więcej); format główny Notion,
  PDF na razie eksportem z Notion; bez osobnej bazy produktów – sekcja „Dostawy i produkty” w rozdziale etapu.
- `etap` C.8: odbiór całego etapu → szkic rozdziału; B.7 – punkty z miarą zasilają część B.
- `zakupy` C.1: przy dostawie linia „Produkt: producent, typ / klasa, partia” w Uwagach.
- `budowa`, „Luźny wpis z Dziennika”: położenie z miarą z Dziennika i Skrzynki trafia też do `ksiazka-domu` B.
- `AGENTS.md`, `budowa` (mapa procedur), README (procedury, konektory), `notion-mapa.md`, `docs/zdjecia-i-kopia.md`
  (folder `Książka domu/` na Dysku).

**POM-4 – teczka transzy / do banku jednym poleceniem**
- `tools/teczka.py zbierz` (nowy, biblioteka standardowa): wg okresu etapu z Harmonogramu składa `Teczki/<Etap>/RRRR-MM-DD/`
  z działami (protokoły, faktury, wpisy kierownika, dostawy, dodatkowe) i `SPIS.md` z brakami; domyślnie na sucho, nie
  nadpisuje, źródeł nie rusza, pliki bez daty w nazwie wypisuje zamiast zgadywać; zdjęcia tylko jako linki. Testy
  `tools/test_teczka.py` na zmyślonych danych.
- `etap`: sekcja D „Teczka etapu” + `references/teczka.md` (składniki, braki, forma; wymagania banku jako typowe – do
  potwierdzenia z umową kredytową); `koszty` D.3 odsyła do niej; `AGENTS.md` i `budowa` – nowe frazy kierowania.
- `tools/dokumenty.py`: folder `Teczki/` poza indeksem (kopie, nie nowe dokumenty); `Teczki/` poza kopią na Dysk;
  README i `docs/zdjecia-i-kopia.md` – opis folderu i narzędzia.

**Recenzja przed scaleniem (bez zmiany zachowania):** `budowa/SKILL.md` skrócony poniżej limitu 200 linii – kroki „Wieczorem”
w `budowa/references/wieczorem.md`, szczegóły limitu odczytów Notion (zasada 6) w `budowa/references/notion-odczyt.md`;
przywrócony opis pluginu w `plugin.json` (zgubiony przy scalaniu POM-4). Poprawka: `tools/teczka.py --dodaj` sprawdza
wykluczenie `AI/` i plików ukrytych po rozwinięciu ścieżki – pełna ścieżka, `ai/` ani dowiązanie do `.dom` nie trafią już
do teczki; `tools/kopie.py` i `docs/kopie-zapasowe.md` – opis odczytu `.dom` zgodny z kodem (czyta tylko daty).
## dom-budowa [3.12.10] – 2026-11-12

- `docs/wydatki-arkusz.md`, `tools/wydatki.py`: kod Apps Script do schowka przez `LANG=en_US.UTF-8 pbcopy` – bez ustawionego LANG `pbcopy` czyta wejście jako MacRoman i psuje polskie znaki (np. lista typów kosztu), a wklejony kod odrzuca wtedy wydatki z „Materiał”, „Do zapłaty” itp.

## dom-budowa [3.12.9] – 2026-11-12

Nocna samonaprawa, obszar 07-budowa:
- `dziennik` A.1: „?” przy brakujących danych tylko w polach tekstowych – pola liczbowe (Ekipa – osób, Godziny własne) i „Zdjęcia” zostają puste; „?” w polu liczbowym API Notion odrzuca cały wpis dnia, a w „Zdjęciach” pulpit liczy go jako zdjęcie.
- `budowa`, zasada 7: to samo dla wszystkich procedur budowy – „?” tylko w polu tekstowym, pole liczby albo daty puste (daty „?” również odrzucają cały zapis).

## dom-budowa [3.12.8] – 2026-11-12

Nocna samonaprawa, obszar 12-dystrybucja:
- `description` w cudzysłowie w 6 skillach (`zakupy`, `notatka`, `przeglad-tygodnia`, `wiedza`, `dokumenty`, `dziennik`) – „: ” w wartości bez cudzysłowu to niepoprawny YAML frontmatteru; ścisły parser (claude.ai, Gemini CLI) mógł pominąć skill albo jego opis. Treść opisów bez zmian.
- `dokumenty`, opis: głównym wynikiem jest przewodnik na stronie Notion (czyta go claude.ai), paczka `_Do claude.ai/` to kopia awaryjna.
- `przygotowanie/references/sytuacje.md` 6: odesłanie do `etap/references/odbiory.md` (było `references/odbiory.md` – plik nie istnieje w `przygotowanie`).

## dom-budowa [3.12.7] – 2026-11-12

Nocna samonaprawa, obszar 08-wiedza:
- `wiedza/references/karty.md`: wybór inkluzywny w porcjach po ok. 110 tez, jak w kodzie (było 160).
- Runbook 2, `docs/system-wiedzy.md`, README: plik indeksu (ok. 13 MB) nie mieści się w limicie `sync --cicho` – idzie z `publikuj` po wieczornym przebiegu (limit procesu 360 s) i z `aktualizuj --publikuj`.
- `pytanie-do-bazy` 2.5 i `indeks.md`: kolejność końca karty jak w kodzie – Ciekawostki, dopełnienie z szukania, otwarte sprzeczności.
- `docs/system-wiedzy.md`, Znane długi: nocna kolejka sprawdza logowanie MCP przed startem.
- Runbook 5.4 i `indeks-awarie.md`: po przebudowie indeksu listy podobnych odbudowuje `wiedza_sens.py przelicz --pelny`.
- `tools/wiedza.py`: komunikat o odłożonej wysyłce wskazuje `publikuj` (automat po wieczornym przebiegu) albo `sync --publikuj` bez `--cicho`.
- `wiedza/references/ocena-zrodla.md`: „Producent” i „Sprzedawca / dystrybutor” to opcje Typu autora, nie Konfliktu interesów.
- `tools/wiedza_jakosc.py`: `pokaz --help` – `--pytania` domyślnie 30 (`sedzia` bierze wszystkie); „ostatni” zestaw oceny ręcznej wybierany po czasie zmiany, nie po nazwie pliku.

## ja [1.12.5] – 2026-11-12

Nocna samonaprawa, obszar 04-dziennik:
- `przeglad-dnia` A.4: kolejne linie „🤖” tego dnia na górze bloku dnia, nad wcześniejszymi – jak w `wpisy` krok 7 i w Dzienniku (było „pod spodem”).
- `wpisy` krok 6 i schemat: zwijany blok dnia jako `<toggle>` zamiast `<details>`, którego Notion nie przyjmuje (ostrzeżenie „legacy Markdown”).
- `wpisy/references/pytania.md` B: „Szczegóły” w `<toggle>`, treść po pustej linii – dziecko wcięte bez pustej linii zlewa się z tytułem.

## dom-budowa [3.12.6] – 2026-11-12

Nocna samonaprawa, obszar 09-dokumenty:
- `dokumenty` A.2: nowy plik porównywany z przewodnikiem (wpisy z zawartością w `lista`), nie tylko z paczką, która domyślnie jest pusta.
- `tools/dokumenty.py`: zepsute dowiązanie w folderze budowy jest pomijane – wcześniej każdy przebieg kończył się „Błąd skryptu” bez zapisu indeksu (plik bez prawa odczytu nadal daje błąd, indeks zostaje nietknięty).
- `tools/dokumenty.py`: uszkodzony albo zabezpieczony hasłem arkusz `.xlsx` w paczce – „nie sprawdzono – arkusz nieczytelny” zamiast wywrócenia przebiegu.
- `tools/dokumenty.py ustaw`: ścieżka bezwzględna spoza folderu budowy – komunikat i kod 1 zamiast wyjątku z kodem 0.
- `README.md`, schemat: „Dokumenty budowy” daje przewodnik na stronie Notion, paczka `_Do claude.ai/` to kopia awaryjna.

## dom-budowa [3.12.5] – 2026-11-11

Nocna samonaprawa, obszar 03-koszty:
- `docs/wydatki-arkusz.md` 6: komunikaty odłożonych wycen i zwrotów cytowane dosłownie jak w `sync` („N wycen czeka: …”, „N zwrotów czeka: …”).
- `tools/wydatki.py sync --proba`: pełne id strony w liniach „✗” i „→” zamiast 8 pierwszych znaków (wspólnych dla wielu stron).

## dom-budowa [3.12.4] – 2026-11-11

Nocna samonaprawa, obszar 06-dokumentacja (opisy dla człowieka wobec stanu faktycznego):
- `README.md`: plik sekretów – poza czterema zmiennymi indeksu także `ARKUSZ_URL` i `ARKUSZ_SEKRET` (`wydatki.py`), odesłanie do pełnej listy kluczy w runbooku.
- `docs/wiedza-runbook.md` 1.3: lista kluczy pliku sekretów z `ARKUSZ_URL` i `ARKUSZ_SEKRET`.
- `docs/zdjecia-i-kopia.md` 4: link WZ w 🧱 Zakupach budowy w polu „Dokumenty” (url), „Dokumenty dostawy” zaznaczone.
- `README.md` i `wiedza/references/karty.md`: 17 kart pytań (było „ok. 15”).
- `README.md` „Na co dzień”: szybki przebieg co godzinę 8–22 (launchd), nie „co 1–2 h”.
- `docs/wydatki-arkusz.md` 8: plik zmian dla `migruj` to obiekt `{"opis", "operacje"}`, nie goła lista.
- `docs/wiedza-runbook.md`: log przebiegu bez linii „start” (5.1); `.dom/sens.json` tworzy się przy zmianie modelu (5.5).
- `README.md`, tabela konektorów: brak logowania MCP po zalogowaniu daje tylko ślad „ustąpiło” w „Przetworzone”, bez bloku 🔔.

## dom-budowa [3.12.3] – 2026-11-11

Nocna samonaprawa, obszar 05-prywatnosc:
- `tools/build.py`: paczka pluginu bez `.DS_Store` z Findera (spis plików folderu).

## dom-budowa [3.12.2] – 2026-11-11

Nocna samonaprawa, obszar 02-spojnosc (spójność procedur, Notion i narzędzi):
- `koszty`: zapasowe źródło liczb bez kopii JSON – eksport od inwestora (stary kosztorys `.xlsx` już nie istnieje).
- Zaplanowane zadania claude.ai usunięte z opisów kanałów (`wiedza/references/indeks.md`, `indeks-jakosc.md`,
  `pytanie-do-bazy.md`, `budowa/references/notion-mapa.md`, `docs/zdjecia-i-kopia.md`) – przeglądy tylko przez launchd.
- `budowa/references/notion-mapa.md`: widok Rejestru sprzeczności „⏳ Czeka na decyzję” – nazwa jak w Notion.
- `dokumenty` D: numery sekcji `docs/zdjecia-i-kopia.md` (tryby bez aplikacji – 5, przypadki brzegowe – 11).
- `docs/wydatki-arkusz.md`: Rodzaj „Zwrot” na schemacie przepływu (zakładka Wydatki).
- Opisy schematów wg Notion: relacja Rejestru „Karta (Notatnik)” (`notion-wiedza.md`); nowsze pola Notatnika i TASKS
  w `notatka/references/notion-schematy.md`.
- `docs/zdjecia-i-kopia.md`: link WZ w 🧱 Zakupach budowy do pola „Dokumenty” (url); „Dokumenty dostawy” to checkbox.

## ja [1.12.4] – 2026-11-11

Nocna samonaprawa, obszar 02-spojnosc:
- `rozwoj-harnessu` B.6: nowy skill commitowany z dowiązaniami `.claude/skills/` i `.agents/skills/`.
- `suple`: dawki to liczby, formułami są tylko ceny (zakaz zmian bez zmian).

## ja [1.12.3] – 2026-11-11

Wdrożenie po nocnej samonaprawie 10.11 i decyzje inwestora:
- Przeglądy dnia i tygodnia uruchamia wyłącznie launchd na Macu (`przeglad-dnia`, `przeglad-tygodnia-osobisty`,
  `claude-ai-projekt.md`, `AGENTS.md`) – zaplanowanych zadań na claude.ai nie używamy.
- `przeglad-tygodnia-osobisty`: archiwum „Przetworzone” jako obowiązkowy krok; „co mnie czeka w tym / przyszłym tygodniu”
  o sprawy prywatne.
- `przeglad-dnia`: jedna edycja Dziennika na końcu przebiegu (linia „🤖” z kompletem liczb), widok dla zadań po terminie.
- `zadania`: „zrobiłem” przy zadaniu zakupu zamyka też pozycję w 🛒 Zakupach; termin względny bez daty wpisu liczony od daty
  przetwarzania – tak samo w `ja`, zasada 4 (zgodnie z `wpisy`).
- `rozwoj-harnessu/references/dostawcy.md`: Gemini CLI ma oba pluginy, Gem tylko `dom-budowa`.

## dom-budowa [3.12.1] – 2026-11-11

Wdrożenie po nocnej samonaprawie 10.11 (gałęzie `noc/2026-11-10-*` po przeglądzie) i decyzje inwestora:
- Walidator `tools/build.py`: w kopii roboczej (`.claude/worktrees`) lista zakazanych liczona od głównej kopii; nowe wzorce –
  PESEL bez słowa, numer konta, tokeny i klucze API (prefiksy Notion, GitHub, Anthropic, Slack) i kwoty („zł”, „PLN”);
  przykładowe kwoty w `koszty` i `docs/wydatki-arkusz.md` jako „N zł”.
- `tools/wiedza.py publikuj --reset`: nowa historia zachowuje pozostałe pliki repo kopii (tryb głęboki, migawka).
- `tools/wydatki.py`: materiał 02–08 wymaga Ilości i Jedn. (komunikat „bez ilości albo jednostki”).
- `tools/dokumenty.py`: przeniesione pliki o tej samej treści zachowują swoje opisy; raport startowy pokazuje `_Przychodzące/`
  jedną linią; przewodnik bez odwołania do pliku ściągi.
- Ściąga projektu tylko w Notion („📐 Dane projektu”) – bez pliku `Ściąga projektu.md` (`dokumenty`, `budowa`, README).
- `koszty`: pytania o błędy 💸 pod wpisem (otwarty blok aktualizowany, zamknięty → nowe pytanie), plan dopłaty przez kolejkę
  (B3), Skrzynka słowami; `zakupy`: wybór oferty → wyceny znów „Do arkusza”, Płatność wg zapłaty.
- `dziennik` A: dostawa także w 🧱 Zakupach budowy (wydatek raz), relacja „Krok harmonogramu”, puste „Zdjęcia” bez zdjęć;
  roboty dodatkowe przez `dziennik` B (dopłata nie jest wydatkiem).
- `etap`: terminy jako propozycja (`harmonogram` B), usterki z terminem tylko w TASKS.
- 🧱 Zakupy budowy: Status „Nieaktualne” opisany w mapie Notion; przeglądy nie liczą go „po terminie”.
- „Co mnie czeka” o budowę → `harmonogram` E (przegląd tygodnia budowy już nie); README – wiersz pulpitu w tabeli
  konektorów, odesłania do importu wiedzy i nocnej samonaprawy; runbook – `NOTION_TOKEN` z Update content dla 💸 Wydatki.
- Gem: instrukcje mówią wprost, że nie ma procedur `ja`.

## dom-budowa [3.12.0] – 2026-11-11

Zwroty i VAT w Wydatkach:
- Kolejka 💸 Wydatki: Rodzaj „Zwrot” (różnica VAT od wykonawcy, zwrot towaru) – osobny wiersz Wydatków z kwotą ujemną
  (Kwota w Notion dodatnia, bez Ilości); wydatek zostaje bez zmian, WYDANE pozycji = wydatek − zwrot. Pole VAT % także dla
  wydatków (opcjonalne).
- `tools/wydatki.py`: znak zwrotu w jednym miejscu (`na_wiersz`, dopisanie i korekta), zwroty czekają w kolejce, dopóki kod
  Apps Script < 4; VAT % → Wydatki kol. P akcją `zmien` (nowy wiersz, korekta, `wycofaj` czyści).
- Kod Apps Script (docs, sekcja 9) w wersji 4: `dopisz` przyjmuje kwotę ujemną tylko dla Rodzaju „Zwrot”.
- Arkusz (zmienione na żywo konektorem): Wydatki P „VAT %”, Q „Netto (zł)” (formuła), Kontrola N nie żąda ilości przy
  kwocie ujemnej.
- `koszty/SKILL.md` B (krok 4 – VAT %, nowy krok 7a – Zwrot), `arkusze.md`, `notion-schematy.md`, `docs/wydatki-arkusz.md`.

## dom-budowa [3.11.7] – 2026-11-11

Nocna samonaprawa, obszar 09-dokumenty:
- `tools/dokumenty.py`: uruchomiony z kopii roboczej (`.claude/worktrees`) pomija cały katalog folderu budowy z repo (`AI/`),
  nie tylko katalog kopii roboczych – wcześniej liczył pliki z `AI/` jako dokumenty budowy.
- `dokumenty/SKILL.md`: przykład prośby o plik ze ścieżką projektu konstrukcji po reorganizacji folderu budowy (`Projekty/Konstrukcja/`).

## dom-budowa [3.11.6] – 2026-11-11

Nocna samonaprawa, obszar 08-wiedza:
- `tools/wiedza.py` (`--help`): linia użycia `karta` z `--wiecej` i `--bez-ciekawostek` zamiast ukrytej flagi `--ciekawostki`.
- `tools/wiedza_jakosc.py` (`--help`): `przypomnij` uruchamia lista startowa „Indeks wiedzy”, nie „hook startu”.
- `wiedza/references/indeks.md`: nagłówek karty – „(+c ciekawostek ukrytych – bez --bez-ciekawostek)”, jak drukuje narzędzie.
- `wiedza/references/pytanie-do-bazy.md`: `temat` przy kilku dopasowaniach odpowiada „n pasujących – podaj dokładniejszą nazwę”.
- `wiedza/references/indeks-awarie.md`: bez wzmianek o hooku startowym (lista startowa, nocne skrypty).
- `docs/wiedza-runbook.md`: komunikat „okno 5-godzinne limitu wyczerpane” jak w kodzie; `kolejka_zdrowie.py` leży w katalogu kolejki poza repo.

## dom-budowa [3.11.5] – 2026-11-11

Nocna samonaprawa, obszar 06-dokumentacja (opisy dla człowieka):
- `README.md` Start, krok 3: w `/mcp` szukać lokalnego serwera `notion` (krok 5), nie „claude.ai Notion”.
- `README.md`: lista poleceń `tools/wiedza.py` uzupełniona o `zrodla`.
- `README.md`: przegląd tygodnia budowy w niedzielę wieczorem (automat na Macu, z przeglądem osobistym), nie w poniedziałek.
- `tools/wiedza.py`, `tools/dokumenty.py` (`--help`): „hook na starcie” → lista startowa sesji (hooków startowych nie ma).
- `docs/wiedza-runbook.md` 5.9: nocna kolejka wiedzy sprawdza przed startem logowanie MCP `notion` (sieci – nie).
- `docs/wiedza-runbook.md` (tryb głęboki, zapas): lokalna odpowiedź `pytania.py` ląduje w `<folder budowy>/.dom/automaty/`.
- `docs/system-wiedzy.md` (rysunek): zapisy z czatu – konektor Notion zablokowany, zapisy przez Skrzynkę.

## dom-budowa [3.11.4] – 2026-11-11

Nocna samonaprawa, obszar 05-prywatnosc:
- `.gitignore`: zdjęcia (jpg, jpeg, png, heic) – te same typy, które blokują hook `pre-commit` i walidator `tools/build.py`.

## ja [1.12.2] – 2026-11-11

Nocna samonaprawa, obszar 04-dziennik:
- `wpisy` krok 7: po edycji Dziennika na pierwszym poziomie zostaje pięć stałych podstron (lista z definicji nowego wpisu), nie dwie.

## dom-budowa [3.11.3] – 2026-11-11

Nocna samonaprawa, obszar 03-koszty (kolejka 💸 Wydatki → arkusz Google):
- `koszty/references/arkusze.md`: zakresy kolumn zgodne z arkuszem – Etapy A:R, Cennik A:Q.
- `docs/wydatki-arkusz.md`: kody wyjścia `wydatki.py` – błąd pojedynczej strony daje kod 0 (trafia do Notion jako „Błąd”).
- `docs/wydatki-arkusz.md`: `sync --proba` sprawdza tylko pola strony; pozycję wobec Kosztorysu, konflikt planu i wersję
  kodu Apps Script sprawdza dopiero `sync`.
- `budowa/references/notion-mapa.md`: lista pól kolejki 💸 uzupełniona o „VAT %”.
- `docs/wydatki-arkusz.md`, `notatka/references/notion-schematy.md`: odesłania do `koszty` obejmują B3 (plan pozycji).
- `dziennik`: zakup narzędzi – „Pozycja z etapu 16” (kolejka nie ma pola Etap).

## dom-budowa [3.11.2] – 2026-11-11

Nocna samonaprawa, obszar 02-spojnosc (spójność procedur, Notion i narzędzi):
- `notatka/references/notion-schematy.md`: linia widoku „⚠ Błędy do zgłoszenia” rozcinała tabelę kolejki 💸 – pięć pól
  wypadało poza tabelę; przeniesiona pod tabelę.
- `dziennik`: usterka do TASKS z polem „Kto = Ekipa” (TASKS nie ma pola „Do kogo”).
- `oferta`: status karty wykonawcy „Wybrany” (nie „Wybrana”) i pole „Zgodny z projektem” – jak w bazie.
- `budowa/references/notion-mapa.md`: Harmonogram z polami Wykonawca i Uwagi; Porównanie wykonawców – „Ocena technologia”
  i „Ocena ogólna” zamiast „Ocena”.
- Martwe odesłania: `budowa` (indeks.md nie ma zasad – kolejność to zasada 10 `budowa`; przegląd tygodnia – punkt 10
  „Spójność”), `docs/system-wiedzy.md` (zasada 13 `budowa`; runbook – sekcje 2 i 5.1), `README.md` (sędzia – sekcja
  „Zgoda i granice” w `indeks-sedzia.md` zamiast nieistniejącej „zasady 6”).
- `wiedza/references/indeks-jakosc.md`, `indeks-sedzia.md`: „hook startu” → lista startowa sesji (`CLAUDE.md`).
- `.claude-plugin/marketplace.json`: opis „koszty (arkusz Google)” zamiast „(Excel)”.

## ja [1.12.1] – 2026-11-11

Nocna samonaprawa, obszar 02-spojnosc:
- `rozwoj-harnessu` (z `references/dostawcy.md`, `pisanie-procedur.md`): „Excel” → arkusz kosztorysu; opcja skrzynki
  „Zmiana struktury Notion / Excela” zostaje (nazwa opcji w Notion).
- `ja/references/notion-mapa.md`: opcja Zlecenia w Research to „Z wpisu (asystent)”.

## dom-budowa [3.11.1] – 2026-11-11

- Poprawki po próbie sześciu poleceń na świeżej sesji (POM-1, sekcja 17, warunek 3): `docs/zdjecia-i-kopia.md` – jak
  zbudować `.dom/zdjecia/dysk.json` od zera i jego format, wywołania konektora (`contentMimeType` folderu, brak rekurencji,
  `fileSize`), szukanie zdjęć kroku, „aplikacja Dysku nie działa”, kolejność i zapis cofnięcia, rozłożenie paczki kopii
  z listą do zatwierdzenia; tryb „aplikacja” w `kopia.py stan` dopiero po potwierdzeniu inwestora.
- `tools/zdjecia.py cofnij`: oznacza przebieg jako cofnięty (`--wykonaj` lokalnie, `--zrobione` po konektorze) – kolejne
  „cofnij” bierze wcześniejszy przebieg.
- Routing: samo zdjęcie faktury → `dokumenty` (nie wydatek); „wgrałem” rozróżnia paczkę dla claude.ai, kopię na Dysk
  i fakturę z telefonu; frazy w opisach `dziennik` i `dokumenty`, w `AGENTS.md` i routerze `budowa`.
- Pole „Zdjęcia” w Dzienniku budowy: `N zdj.: …` (liczba nadal na początku).

## dom-budowa [3.11.0] – 2026-11-10

- POM-1 (etapy C–F, część harnessu): zdjęcia z budowy na Dysku Google w folderach kroków `Dom/Zdjęcia/<etap>/<krok>/`,
  skrzynka `Zdjęcia/_nowe` z telefonu, dokumenty z telefonu (faktury, WZ, wpisy kierownika) i kopia dokumentów Mac → Dysk.
  Nowy `docs/zdjecia-i-kopia.md`: zasady dla agentów (nic nie kasować, plan na sucho, dziennik ruchów, cofanie), układ,
  pięć trybów pracy (aplikacja Dysku na Macu dziś nie działa – tryb konektora i paczek), tabela „co wolno w którym
  kanale”, przepływy sześciu poleceń, przypadki brzegowe z testami.
- Nowe narzędzia (biblioteka standardowa): `tools/zdjecia.py` (plan rozłożenia z listy konektora albo lokalnie; data
  zrobienia z EXIF, nazwy pliku z telefonu albo daty wgrania z `~`; dopasowanie folderu do kroku, dokumentu albo tematu;
  duplikaty, blokada, `zapisz-ruchy`, `cofnij`, `slad`, `wg-dni`) i `tools/kopia.py` (paczka do `_Na Dysk/<data>`,
  `wgrane`, tryb aplikacji z archiwum starych wersji, kontrola Dysku); testy `tools/test_zdjecia.py`, `tools/test_kopia.py`
  na zmyślonych plikach. `tools/dokumenty.py` pomija `_Na Dysk`, `_Kopie`, `_Archiwum`.
- Notion: Dziennik budowy – „Krok harmonogramu” (relacja, zwrotna „Dziennik budowy” w Harmonogramie), „Ujęcia przed
  zakryciem”, „Dokumenty z dnia”; pole „Zdjęcia” = `n zdjęć: krok (n) link; …` (liczba na początku – pulpit czyta ją
  bez zmian); Harmonogram – „Zdjęcia” (adres folderu kroku); 🧱 Zakupy budowy – „Dokumenty” (link).
- Procedury: `dziennik` (nowa sekcja E – rozkładanie i ślad), `dokumenty` (nowa sekcja D – dokumenty z telefonu i kopia;
  odczyt dokumentu z Dysku konektorem przed prośbą), `etap` B (ujęcia do `przed zakryciem/`), `harmonogram` (folder nowego
  kroku), `zakupy` C (WZ do `Dostawy/<etap>`), `budowa` (licznik `_nowe` wieczorem), `przeglad-tygodnia` („Zdjęcia
  tygodnia”, zaległości, stan kopii); mapa Notion, `zrodla.md`, `AGENTS.md`, `CLAUDE.md` (pozycja startowa „Zdjęcia
  i kopia”), README (struktura, tabela konektorów). Przebiegi automatyczne zdjęć nie rozkładają (do testu T9).

## dom-budowa [3.10.6] – 2026-11-10

- Nowy `docs/decyzje-system-wiedzy.md`: rejestr 29 decyzji o systemie wiedzy (ADR) – kontekst, wybór, odrzucone warianty
  z liczbami z pomiarów, skutki, wersja wdrożenia; na końcu pytania otwarte. Powstał z planów i raportów nocnych
  z 16.10–5.11.2026 przed usunięciem folderu planów. Procedury bez zmian.
- `docs/wiedza-runbook.md`: lokalne README przeniesione z folderu planów do prywatnego folderu importu wiedzy; `README.md`:
  odesłanie do rejestru decyzji.

## ja [1.12.0] – 2026-11-10

- POM-19: komunikaty asystenta – problemy asynchroniczne (przebieg na Macu nieudany lub nieuruchomiony, brak logowania MCP,
  błąd skryptu, błąd kolejki 💸) w jednym miejscu: zwijany nagłówek „🔔 Komunikaty asystenta” na górze „📝 Wpisy”.
  Format, aktualizacja tego samego problemu, „ustąpiło”, obieg odpowiedzi – `wpisy/references/pytania.md`, C; `wpisy`:
  blok 🔔 nie jest wpisem, rozdział pytanie (pod wpisem) / komunikat (🔔) / pytanie spoza wpisów („❓” Dziennika).
- `przeglad-dnia`: lista „Komunikaty z automatów Maca” w poleceniu przebiegu jako szóste źródło trybu szybkiego; blok 🔔
  bez odpowiedzi nie liczy się jako „nowe” (pusty przebieg zostaje tani); wieczorem statusy ZP i licznik „komunikaty: n”
  w przeglądzie i linii „🤖”.
- Nowa baza Notion „🧯 Znane problemy” (ZP-n, 🤖 Asystent AI, widok „🧯 Otwarte”) na sprawy, których przebieg nie
  załatwi – `rozwoj-harnessu`, sekcja D („zrób ZP-n”); mapa Notion `ja`, `ja` (linia startowa), `CLAUDE.md` (opcja „Pomysły”
  liczy też otwarte ZP), `AGENTS.md`, README.

## dom-budowa [3.10.5] – 2026-11-10

- POM-19: `koszty` E – błąd kolejki 💸 to komunikat pod „🔔 Komunikaty asystenta” we „📝 Wpisach” (ten sam format
  okienka, inne miejsce); `docs/wydatki-arkusz.md`.

## dom-budowa [3.10.4] – 2026-11-10

- `koszty` B.8: zakup albo zamówienie u dostawcy z wyceną w kolejce = wybór oferty (Wybrana, reszta pozycji/grupy
  Odrzucona) w tym samym przebiegu; ilość kupiona większa od planu – sygnał w odpowiedzi.
- Grupa kosztów spoza budowy w arkuszu nazywa się „Koszty ogólne” (dawniej „Organizacja”); `arkusze.md`, `oferta/references/etapy.md`
  (plus uwaga: stara numeracja etapów z porównania ofert vs etapy arkusza od 7.11).

## ja [1.11.3] – 2026-11-10

- `wpisy` krok 6 i `przeglad-dnia` A.4: czytelniejszy ślad w „Przetworzone” – wpis rozłożony na kilka miejsc ma podpunkty
  (📓 / 💸 / ✅ / 🧱 / 📅) zamiast jednej długiej linii; linia „🤖” bez wyliczania zapisów.

## dom-budowa [3.10.3] – 2026-11-10

- Kontakty budowy: jedyne miejsce to Notion, DOM → 👷 Wykonawcy → „📇 Kontakty – kluczowe role” (przeniesione z zakładki
  Więcej); `budowa` zasada 8, `oferta`, `zakupy`, schemat Notatnika i mapa Notion odsyłają tam zamiast do nieistniejącego
  arkusza Wykonawcy w Excelu.

## dom-budowa [3.10.2] – 2026-11-10

- `harmonogram` C.4 i `dziennik`: wpis z budowy o tempie prac („nie skończyliśmy, jutro kontynuujemy”) przesuwa termin kroku
  i kroki zależne od razu, także bez inwestora; terminy u innych i kroki „Bez odwrotu” – pytanie.
- Porządki w opisach: arkusz Google zamiast Excela w procedurach (`etap`, `harmonogram`, `zakupy`, `oferta`, `dokumenty`,
  `przygotowanie`, `budowa`), kto robi etap – Harmonogram (pole Kto), README (schemat z automatami na Macu, narzędzia, start).

## ja [1.11.2] – 2026-11-10

- `ja` zasada 8 i `rozwoj-harnessu` B.7: dokumentacja dla człowieka aktualizowana przy każdym wdrożeniu, także gdy zmienia
  się sposób działania (nie tylko miejsce); w podsumowaniu linia „Dokumentacja: …”.
- `przeglad-dnia`: wyjątek dla przesunięć Harmonogramu z relacji inwestora (`harmonogram` C.4).

## dom-budowa [3.10.1] – 2026-11-10

- Kopia arkusza na Macu odporna na wolne Google: odczyt do 300 s, a przebieg szybki ponawia `pobierz --gdy-starsza 12`,
  gdy wieczorna kopia się nie udała (9–10.11 dwa razy timeout, kopia miała 2 dni).
- Zasada w `AGENTS.md`: każde rozwiązanie oparte na konektorze ma drogę zapasową, a brak zapasu jest zgłaszany
  inwestorowi; spis w `README.md`, „Konektory i drogi zapasowe”.

## ja [1.11.1] – 2026-11-10

- `rozwoj-harnessu`: analiza pomysłu ma punkt „Bez konektora” (droga zapasowa albo jawny brak zapasu).

## dom-budowa [3.10.0] – 2026-11-10

- Plan pozycji z wpisów: Rodzaj „Plan” w kolejce 💸 (`koszty` B3) – `sync` wpisuje kwotę w Kosztorys „Plan ręczny”
  (kolumna i wiersz po nagłówkach); cudzego planu nie nadpisuje bez „Nadpisz plan”; `wycofaj` czyści komórkę.
- Błędy kolejki wracają do inwestora: widok „⚠ Błędy do zgłoszenia”, pytanie z okienkiem ❓ we „📝 Wpisach” zakładane
  przez przebieg szybki (`koszty` E), pole Zgłoszono czyszczone przy ponownym wysłaniu.
- Konektor Google Sheets jako szybsza droga z zapasem: liczby najpierw z żywego arkusza, potem z kopii JSON, potem eksport;
  zmiany układu konektorem (zasady jak w skrypcie, formuły ze „;”), bez niego `migruj`. Wydatki, wyceny i plany – tylko kolejka.

## ja [1.11.0] – 2026-11-10

- `przeglad-dnia` A: piąty odczyt – błędy kolejki 💸 i okienka 💸 we „Wpisach”; plan kwoty podany przez inwestora idzie
  do kolejki. `wpisy`: zamykanie okienek 💸.

## dom-budowa [3.9.1] – 2026-11-10

- Płatności spójne z kolejką w całym harnessie: `oferta` (cena dostawcy → wycena w kolejce, kwota umowy ekipy → Etapy
  po podpisaniu; bez nieistniejących arkuszy Oferty i Płatności), opis Dziennika budowy (kwoty → kolejka, nie wklejanie
  do Excela), `zakupy` (odsyłacz do „Gdzie są liczby”), tabela procedur w `AGENTS.md`.

## dom-budowa [3.9.0] – 2026-11-10

- Korekta wydatku już wysłanego: strona „W arkuszu” przestawiona znów na „Do arkusza” poprawia swój wiersz w Wydatkach
  (A:H, J:M), nie dodaje nowego – np. „Do zapłaty” → „Zrealizowane” (`tools/wydatki.py sync`, licznik „poprawione”).
- `koszty` B: płatności z wpisów i z wiadomości do asystenta – kilka płatności = kilka stron, brak daty = dzień zgłoszenia,
  niepewny opis nie blokuje zapisu, wysyłka zależnie od kanału (w Claude Code od razu `sync`), korekta i wycofanie.
- `docs/wydatki-arkusz.md` przepisany dla agentów: przepływ i kanały, obsługa płatności, powiązania formuł, dostęp
  (także konektor Google Sheets – tylko odczyt bez polecenia), problemy, zmiany układu z pułapkami polskich ustawień.

## ja [1.10.1] – 2026-11-10

- `przeglad-dnia`: zakaz zmian w arkuszu kosztów dotyczy układu i planu – wydatki i wyceny z wpisów idą do kolejki
  „💸 Wydatki → arkusz” (`koszty` B/B2).

## dom-budowa [3.8.0] – 2026-11-08

- Arkusz: PLAN liczy się sam (wybrana oferta × ilość plan, a bez oferty „Plan ręczny” w kol. U); grupy materiałów (Kosztorys V,
  Cennik P) – jedna oferta dla kilku pozycji (stal, beton W8); ceny za tonę przeliczane na kg; ★ w grupie albo pozycji.
  `koszty` B2 i `arkusze.md` opisują nowy przepływ.

## dom-budowa [3.7.1] – 2026-11-08

- Cennik: kolumna O „Cena netto” (z ceny i VAT %); VAT wpisany jako liczba (8, 23) liczy się jako procent.

## dom-budowa [3.7.0] – 2026-11-08

- Arkusz: szacunek AI rozbity na materiał / robociznę / razem (Kosztorys Q–S, Etapy P–R, Podsumowanie M–O i tabela wg
  stanów); etap w Kosztorysie powiązany formułą z zakładką Etapy (zmiana nazwy przenosi się sama), stan w nagłówku etapu;
  kontrola: Kosztorys kol. T i „Kontrola powiązań” w Podsumowaniu. `arkusze.md` opisuje nowy układ.
- `koszty` B: typ wydatku zawsze, także poza stanem zero (brakujące typy w arkuszu uzupełnione z pozycji kosztorysu).

## dom-budowa [3.6.1] – 2026-11-08

- `koszty/references/arkusze.md`: faktyczny układ Etapów (Uwagi na końcu, Szacunek AI w P); nowe formuły do Etapów budować po
  nagłówkach żywego arkusza.

## dom-budowa [3.6.0] – 2026-11-08

- Szacunek AI całej budowy (pełna wycena z 10.2026, wszystkie etapy) w zakładce „Szacunek AI 10.2026” z przypisaniem wierszy
  do etapów i pozycji kosztorysu (kol. J–K); kolumny „Szacunek AI” w Kosztorysie (Q), Etapach (P), Podsumowaniu (M) i tabela
  szacunku wg stanów. `koszty` A.4 i C.4: szacunek obok planu i wydanych; przypisywanie wierszy przy nowych pozycjach
  (treść w commicie cfb53c5, wersja podbita tutaj – równoległa sesja wydała 3.5.0).

## dom-budowa [3.5.0] – 2026-11-08

- Decyzja wpisana przez inwestora w pole Decyzja Rejestru sprzeczności albo wpisem „SP-n: …” jest domykana bez rozmowy:
  `wiedza/references/sprzecznosci.md`, nowa sekcja „Bez inwestora” (jasna → Rozstrzygnięte z datą, Konsekwencjami, wpisem
  w Notatniku, statusami wiedzy i „W skrócie” tematu; słowa inwestora zostają bez zmian; bez zadań i zmian w arkuszu;
  niejasna → pytanie ❓). Nowy widok Rejestru „🤖 Decyzja wpisana – do domknięcia” (`notion-mapa.md`).
- `budowa` „Wieczorem”: najpierw domyka decyzje wpisane; przegląd budowy pokazuje domknięte SP. `przeglad-tygodnia` wymienia
  wpisane, a niedomknięte decyzje jako sygnał, że wieczór ich nie zamknął.

## ja [1.10.0] – 2026-11-08

- `przeglad-dnia`: zakaz zapisywania decyzji zawężony do wybierania i zgadywania za inwestora; decyzje, które inwestor sam
  napisał (wpis „SP-n: …” / „decyzja: …”, pole Decyzja w Rejestrze), domykane ze skutkami; licznik „SP: n domknięte” w linii „🤖”.
- `wpisy`: odpowiedź „SP-n: …” trafia do `wiedza`, sekcja C, także w przebiegu bez inwestora.

## dom-budowa [3.4.0] – 2026-11-08

- Kod Apps Script v3 z `@OnlyCurrentDoc`: dostęp wyłącznie do arkusza kosztorysu (bez Dysku). Usunięte kopie na Dysku, kopie
  próbne i eksport `.xlsx`; nowa akcja `dane` – `wydatki.py pobierz` zapisuje wartości wszystkich zakładek do
  `Koszty/Kosztorys_google.json`. Cofanie zmian układu – historia wersji arkusza. `zmien` obsługuje też archiwum szacunku AI.
- `zakupy` 0 i trasa w `budowa`: rzecz do kupienia → 🧱 Zakupy budowy; zadanie w TASKS tylko przy zakupie „na już”.

## dom-budowa [3.3.0] – 2026-11-07

- Arkusz Google nie jest już wgrywany ponownie: kod Apps Script v2 ma akcje `kopia`, `zmien` (układ i wygląd sześciu
  zakładek – wartości, formuły, kolory, listy, szerokości; bez usuwania zakładek, bez formuł IMPORT…/IMAGE/HYPERLINK,
  czyszczenie tylko pustego Cennika) i `kosz` (tylko kopie „test zmian”). `tools/wydatki.py migruj <zmiany.json> [--test]`
  i `kosz`; procedura w `docs/wydatki-arkusz.md`, sekcja 8; `koszty` C bez ponownego importu.
- Cennik: kolumna VAT % (przy cenie netto obowiązkowa, bez niej „⚠ VAT?”); pole „VAT %” w kolejce Notion.
- `sync`: wyceny dopiero przy kodzie v2 i Cenniku w nowym układzie (`ping`: `cennik_ok`); materiał bez ilości blokuje
  tylko w etapach stanu zero 02–08 (jak Kontrola w arkuszu).
- Dokumentacja: aktualizacja kodu krok po kroku (sekcja 7), uprawnienia skryptu opisane wprost.

## dom-budowa [3.2.0] – 2026-11-07

- Cennik = rejestr wycen dostawców przed zakupem (na prośbę inwestora; wycofane automatyczne dopisywanie wydatków z 3.1.0):
  jeden wiersz = jedna oferta, cena netto albo brutto (brutto liczy arkusz), status Oferta / Wybrana / Odrzucona,
  ★ najtańsza w obrębie pozycji. Kosztorys: nowe kolumny N–P (cena wybrana, najniższa oferta, ilość × cena wybrana).
- Kolejka „💸 Wydatki → arkusz”: pola Rodzaj (Wydatek / Wycena), Status wyceny, Cena podana, Ważna do. Wycena idzie do
  Cennika; ponowne wysłanie aktualizuje ten sam wiersz (np. decyzja „Wybrana”). Kod Apps Script w wersji 2 (ping);
  `tools/wydatki.py` wstrzymuje wyceny, dopóki w arkuszu działa starszy kod.
- `koszty` nowa sekcja B2 (wycena), `zakupy` B.4, trasa w `budowa`, `arkusze.md`, `notion-schematy.md`, `notion-mapa.md`,
  `docs/wydatki-arkusz.md`.

## dom-budowa [3.1.1] – 2026-11-07

- `tools/wydatki.py kod`: wypisuje kod Apps Script z dokumentacji (`| pbcopy` – do schowka przy aktualizacji wdrożenia).

## dom-budowa [3.1.0] – 2026-11-07

- Wydatek z ilością dopisuje się automatycznie także do arkusza Cennik (cena za jednostkę, dostawca, pozycja); bez duplikatów
  przy ponownym wysłaniu (kod Apps Script w `docs/wydatki-arkusz.md` – po aktualizacji nowa wersja wdrożenia).
- `tools/wydatki.py wycofaj <id strony>`: czyści wydatek w arkuszu (Wydatki i Cennik, formuły zostają), w Notion ustawia
  „Nie wysyłać”; następny wydatek zajmuje zwolniony wiersz. `sync` liczy dopisane wiersze Cennika.
- `koszty` B (kroki 6–7, zasady), `arkusze.md` (Cennik ⚙): Cennik wypełnia automat, pomyłkowy wydatek – `wycofaj`.

## dom-budowa [3.0.2] – 2026-11-07

- `koszty/references/arkusze.md`: arkusz Etapy bez kolumny Wykonawca (A:O – umowa w C, „Do zapłaty ekipie” w O) i opis
  nowych kolorów arkusza (pastel na etap, zielony znacznik zakończonych pozycji zamiast szarych wierszy).

## dom-budowa [3.0.1] – 2026-11-07

- `tools/wydatki.py`: kolejka bierze też wiersze z pustym polem Arkusz (dodane z telefonu); „Nie wysyłać” wstrzymuje wiersz.
- Kod Apps Script (`docs/wydatki-arkusz.md`): data wydatku w strefie czasowej arkusza (bez przesunięcia o dzień), eksport
  `.xlsx` z wymuszonym zakresem Dysku; w dokumentacji sprawdzenie strefy, daty i `pobierz` przy konfiguracji, zasada
  „jedna droga na wydatek”, nowe wiersze w tabeli problemów.
- `koszty` B, `notion-schematy.md`: puste Arkusz = do wysłania. README, `wiedza-runbook.md`, `indeks-awarie.md`: token
  `NOTION_TOKEN` ma w bazie 💸 Wydatki także prawo zmiany treści.

## dom-budowa [3.0.0] – 2026-11-07

- Kosztorys przeniesiony do arkusza Google „Kosztorys budowy” (źródło prawdy dla liczb, prowadzi inwestor). Nowy układ
  (`koszty/references/arkusze.md`): etapy stanu zero wg umowy z ekipą, jedna kolumna PLAN, ilości plan/kupione, podział
  materiał / ekipa / inne w Etapach i Podsumowaniu, arkusz Cennik; status wydatku „Planowane” zastąpiony „Do zapłaty”.
- Nowa baza Notion „💸 Wydatki → arkusz” (kolejka) i narzędzie `tools/wydatki.py` (`sync`, `pozycje`, `pobierz`,
  `sprawdz`): wydatek z Dziennika albo dopisany ręcznie trafia do arkusza bez ręcznego wgrywania – przez aplikację
  Apps Script przypiętą do arkusza; wynik (W arkuszu / Błąd) wraca do Notion. Dokumentacja i kod Apps Script:
  `docs/wydatki-arkusz.md`.
- `koszty` przepisana: sekcja B zapisuje wydatek w kolejce (pozycja z listy, ilość przy materiale, płatność
  Zrealizowane / Do zapłaty), sekcja C – zmiany arkusza jako instrukcja albo nowy plik, sekcja D – transze z kolumn Etapów.
- `budowa` (zasady 4–5, trasa wydatku, przegląd dnia – błędy kolejki), `dziennik`, `zakupy`, `etap`, `przeglad-tygodnia`,
  `zrodla.md`, `notion-mapa.md`, `notion-schematy.md`: odwołania do arkusza i kolejki zamiast „wierszy do Excela”.

## dom-budowa [2.16.6] – 2026-11-05

- `tools/wiedza_karty.py`: nowe polecenie `ocen` – ocena ścisła tez kart pytań (2 konieczna, 1 pokrewna, 0 nie dotyczy) po `zbuduj`
  (spłata długu Z13; dawniej skrypt poza narzędziem). Ocenia tylko tezy bez oceny, z budżetem USD, limitem tygodnia i cache;
  `--zastosuj` ustawia rdzeń (ocena 2 plus oceny 1 do `--rdzen`, domyślnie 200) i rozszerzenie, z kopią `karty.json.przed-ocena`.
  `aktualizuj` ocenia tą samą drogą nowe tezy dopisane przez wybór (zamiast wpuszczać je do rdzenia bez oceny).
- `wiedza/references/karty.md`: polecenie `ocen` w liście poleceń i w kroku „Nowa karta pytań”.
- Dokumentacja: `docs/system-wiedzy.md` przepisany do stanu 2.16 (karty, praca bez Notion, tryb głęboki, automaty), nowy
  `docs/wiedza-runbook.md` (odtworzenie od zera, komunikaty, pomiary, awarie, tokeny, słowniczek); README linkuje oba pliki (Z11).

## dom-budowa [2.16.5] – 2026-11-05

- `pulpit` krok 5 i `obieg.md`: od pulpitu 0.10.0 publikacja z trzema plikami obok strony (`styl.css`, `skrypt.js`, `dane.js`);
  przed publikacją z nowej sesji lista plików artefaktu; `dane.js` zamiast `dist/dane.json`.

## ja [1.9.0] – 2026-11-04

- HZ-13: przegląd tygodnia nie usuwa bloków dni z „Przetworzone” starszych niż 14 dni, tylko przenosi je na nową podstronę
  Dziennika „🗃 Przetworzone – archiwum” (najpierw kopia, potem zdjęcie z Dziennika); archiwum nie jest wpisem
  (`przeglad-tygodnia-osobisty` D, `wpisy`, `przeglad-dnia`, mapa Notion).
- HZ-11 wdrożone bez zmiany plików – jako nowy wiersz w bazie 🧭 Obszary Dziennika (rozwoj-harnessu B.7).

## dom-budowa [2.16.4] – 2026-11-04

- `harmonogram` B: terminy pochodne (zamówienia, bramki, umówienie ludzi, pogoda) tylko jako propozycja w odpowiedzi
  i przeglądzie – bez zakładania zadań w TASKS (decyzja inwestora z 2.11.2026); przesunięcie kroku zmienia tylko istniejące
  zadania. Odwołania w `budowa` („Jutro”) i `przeglad-tygodnia`.

## ja [1.8.1] – 2026-11-03

- `wpisy`, krok 4: wpis jasny tylko w części – jasna część zapisana (ślad w „Przetworzone”), wpis zostaje we „Wpisach”
  z okienkiem o brakującą część i zamyka się po odpowiedzi.

## ja [1.8.0] – 2026-11-03

- Pytania o niejasne wpisy trafiają pod wpis w „📝 Wpisy” (nie do „❓” w Dzienniku): krótkie okienko ❓ z jednym pytaniem
  i propozycją, linia ✍️ na odpowiedź; przerabia ją następny przebieg godzinowy (`wpisy`, `pytania.md` A). Niejasny blok
  z Dziennika, strona z widgetu i pozycja Skrzynki dostają okienko we „Wpisach”. „❓” w Dzienniku zostaje dla pytań spoza
  wpisów (RES-n, luki w zadaniach); szybki przebieg nie liczy czekających wpisów jako nowych (`przeglad-dnia` A.2).
  Odwołania w `ja`, `emocje`, `zadania`, `suple`, `przeglad-tygodnia-osobisty`, mapie Notion i README.

## dom-budowa [2.16.3] – 2026-11-03

- Wpisy o budowie z pytaniem czekają pod wpisem w „📝 Wpisy” (`budowa`, „Luźny wpis z Dziennika”; `przeglad-tygodnia` 9; mapa Notion).

## dom-budowa [2.16.2] – 2026-11-02

- Mapa Notion: widok „🧱 Do kupienia na budowę” jest w podzakładce 🧱 Budowa zakładki 🛒 Zakupy na ✅ Zadania.

## ja [1.7.1] – 2026-11-02

- Zakładka 🛒 Zakupy na ✅ Zadania ma podzakładki 🏠 Prywatne i 🧱 Budowa (mapa Notion, `zadania`).

## dom-budowa [2.16.1] – 2026-11-02

- `budowa`, „Luźny wpis z Dziennika”: klasa „zakup” (kupić / zamówić / kupiłem X na budowę lub działkę) → `zakupy`, sekcja 0,
  zamiast `notatka` / TASKS.
- `przeglad-tygodnia` 5b: po terminie tylko pozycje przed zamówieniem (bez Zamówione / Potwierdzone / Dostarczone) – drobnica
  przechodzi z „Do kupienia” od razu w „Dostarczone”.

## dom-budowa [2.16.0] – 2026-11-02

- Baza „Zamówienia i dostawy” → **🧱 Zakupy budowy** (ten sam `collection://`): wszystko, co idzie na działkę albo do budynku
  (materiał, drobnica, narzędzia i sprzęt, wynajem, transport) – nawet drobiazg z marketu. Nowe pola: Rodzaj, Specyfikacja,
  Sposób zakupu, Link, Dokumenty dostawy; nowy Status „Do kupienia” (drobnica bez etapu zapytania).
- `zakupy`: granica z 🛒 Zakupy, nowa sekcja 0 (pojedyncza rzecz „kupić X na budowę”, „kupiłem” → Dostarczone + `koszty`),
  bez zadań „zamówić X do” w TASKS (termin w „Zamówić do”, przypomina wieczorny przegląd budowy); braki z dostawy → nowy wiersz.
- Nowa nazwa bazy w `budowa` (router, „Wieczorem”), `harmonogram`, `przeglad-tygodnia`, `zrodla.md`, mapie Notion
  (nowy widok „🧱 Do kupienia na budowę” w zakładce 🛒 Zakupy na ✅ Zadania).

## ja [1.7.0] – 2026-11-02

- 🛒 Zakupy tylko prywatne: Obszar bez opcji „Dom” (Prywatne / Dziecko / Praca); rzeczy na budowę i działkę → `zakupy`
  z `dom-budowa` (`zadania`, router `ja`, mapa Notion, wiersze „Zakup” i „Budowa” w bazie Obszary).
- `zadania`: „kupiłem X” na budowę przekazuje do `zakupy`; „co kupić w markecie” pokazuje też blok „🧱 Do kupienia na budowę”.

## ja [1.6.3] – 2026-11-02

- Instrukcje projektu „Dom” (`rozwoj-harnessu/references/claude-ai-projekt.md`): nowy pkt 4 – bez narzędzi Notion w rozmowie
  odczyty z indeksu i migawki, zapisy do „📥 Skrzynki”, bez odmowy (jak `budowa` zasada 13 i `ja` zasada 11); dawny pkt 4 → 5.
  **Tekst instrukcji się zmienił – wklej na nowo** `dist/claude-ai-projekt/instrukcje.md` w projekcie „Dom” na claude.ai.

## dom-budowa [2.15.1] – 2026-11-01

- `pulpit`, krok 5 i `references/obieg.md`: publikacja strony razem z plikami obok (`styl.css`, `skrypt.js` jako `files`) – pulpit od
  0.5.1 ma cienką stronę, żeby odczyt i publikacja z nowej sesji nie kosztowały ok. 120 tys. tokenów.

## dom-budowa [2.15.0] – 2026-11-01

- Nowa procedura `pulpit` (obieg pulpitu budowy, zadanie 2.2): odczyt bazy strony do `stan.json`, push do Notion z suchym biegiem i obsługą
  konfliktów, pull świeżych danych, testy, publikacja pod stałym adresem, `meta/sync` i zamknięcie prośby, log, podsumowanie w blokach
  ✅ ⏳ 🛑. Tryb „pokaż, co by się zmieniło” bez zapisu. Tylko sesja interaktywna Claude Code. Szczegóły: `pulpit/references/obieg.md`.
- Mapa Notion: Notatnik – pola NT, Pulpit, Dotyczy etapu, Krok (relacja → Harmonogram); Checklista budowy – pole Krok; Harmonogram –
  relacje zwrotne Notatnik i Checklista. Wiersz `pulpit` w mapie procedur (`budowa`), `AGENTS.md` i README.

## dom-budowa [2.14.1] – 2026-10-30

- Spójność z jedną drogą szukania (`budowa`, zasada 10; przegląd Z10): `etap` A.8, `przygotowanie` krok 3 i `analiza-techniczna`
  krok 1 sięgają do Bazy wiedzy przez `pytanie-do-bazy.md` (karty) zamiast „z Informacji” / „tematy” – działa też na telefonie
  bez Notion; `zakupy` krok 2 – drobnica z indeksu (`szukaj --rodzaj "Materiał / produkt" --etap`). `budowa`, „Luźny wpis z Dziennika”,
  krok 3: duplikat wg procedury docelowej (Notatnik – filtr Etap + Branża jak w `notatka`), zamiast sprzecznego „2–3 słowa”.

## dom-budowa [2.14.0] – 2026-10-30

- HZ-12: odpowiedź merytoryczna o budowie (wiedza, analiza techniczna, doradca, przygotowanie, etap, zakupy; każdy kanał) kończy się
  przed blokami domknięcia sekcją „📚 Na czym się opieram” (do ok. 8–10 linii: tezy WI, źródła ZRD z typem autora i wiarygodnością,
  dokumenty projektu, Notatnik i SP, `[opinia]` / `[internet]`); „materiały do tematu” – pełna lista źródeł pogrupowana wg typu autora.
  `budowa/SKILL.md`, zasada 14, nowa `budowa/references/na-czym-sie-opieram.md`; `pytanie-do-bazy.md` (pkt 9 i budżet).
- `tools/wiedza.py zrodla WI-… | --temat "…"` – źródła tez (albo całego tematu) pogrupowane: nasze rozmowy i notatki osobno, potem
  wg typu autora; działa w czacie z kopii indeksu (karta drukuje tezy bez źródeł, więc telefon nie miał ich skąd wziąć). `indeks.md`, README.

## dom-budowa [2.13.2] – 2026-10-30

- Pytanie do bazy: przy zbliżonej liczbie trafień wybieraj kartę bieżącego etapu (strona DOM) przed kartami „Cała budowa” i SSO –
  w okresie stanu zero odpowiedzi mają być skupione na tym etapie.

## dom-budowa [2.13.1] – 2026-10-30

- Karty wiedzy: karta „Kontrola robót i zamknięcie stanu zero” (4–5 części, ponad limit telefonu) podzielona na trzy:
  `stan-zero-kontrola-zakrycie` (przed betonowaniem i zakryciem), `stan-zero-kontrola-zasypka` (izolacje, drenaż, zasypka)
  i `stan-zero-zamkniecie` (odbiór etapu, pokrycie wzorca INW-05 100%); każda mieści się w 3 częściach. Odwołania w `etap`
  i `wiedza/references/karty.md` zaktualizowane. Tezy bazy skrócone (1 055 z 2 199; średnio 304 → 243 znaki), uzasadnienia
  przeniesione do „Szczegóły” – telefon czyta rzetelnie ok. 308 tez zamiast 246.

## ja [1.6.2] – 2026-10-30

- Wpisy: słowa względne bez daty („dziś”, „jutro”, „w piątek”) liczone od daty przetwarzania, bez pytania i bez „❓” – przebiegi idą
  co godzinę, więc wpis jest z tego samego dnia; ślad dostaje „(termin od daty przetworzenia)”. Wyjątek: pierwszy przebieg dnia po
  wpisach z poprzedniego wieczoru. Powód: przebieg 30.10 odłożył trzy „jutro” do „❓” zamiast założyć zadania.

## dom-budowa [2.13.0] – 2026-10-29

- Karty wiedzy: wybór tez do typowych pytań robi Mac, nie czat. Powód (pomiary 28.10.2026): czat na telefonie szukając sam widzi przy
  pytaniach szerokich ok. 60% trafnych tez („dokładnie”: 60% trafnych / 56% Kluczowych), a poziom „cały etap” (330–390 tys. znaków
  w 14–16 częściach) przerasta okno rozmowy – test z telefonu: w całości przeczytane 3 z 16 części. Mocny model czyta więc na Macu całą
  bazę w małych porcjach i zapisuje wynik jako „karty” (listy numerów WI) w tym samym pliku `wiedza.sqlite`, który telefon już pobiera.
  Dwa rodzaje: 15 kart pytań (rdzeń 150–270 tez, 50–90 tys. znaków, 2–4 części, plus rozszerzenie `karta --wiecej` z tezami pokrewnymi;
  pokrycie zmierzone wobec wzorca 598 trafnych tez dla 10 pytań inwestora – 68% samym wyborem modelu (rdzeń do ok. 200 tez; z rozszerzeniem `--wiecej` 89%), a rdzeń kart dla 10 pytań inwestora uzupełniony wzorcem – 100%; Kluczowych 88% (z rozszerzeniem 91%, po uzupełnieniu wzorcem 100%)) i 68 kart czynności (tezy otagowane
  czynnością, zwykle 10–60 tez; pokrycie niemierzone).
- `tools/wiedza.py`: `karty [--do "A" "B" "C"]` (spis kart; z `--do` zamiast spisu dopasowanie do pytania – do 12 kart wg wagi trafień
  szukania i liczba trafień poza kartami) oraz `karta KOD [KOD2 …] --pytanie "A" "B" "C" --czesc k` (treść w częściach po ok. 25 tys.
  znaków: Kluczowe na początku, Ważne wg tematów, dopełnienie z szukania do 20 tez spoza karty, otwarte sprzeczności; w nagłówku
  pokrycie). Działa też w czacie z kopii indeksu; kopia sprzed 2.13.0 → „brak w tej kopii indeksu” i droga zapasowa.
- Nowe `tools/wiedza_karty.py` (tylko Mac): `definicje`, `importuj-tagi`, `taguj`, `zbuduj` (wybór tez modelem Sonnet: cała baza
  w porcjach po ok. 160 tez, dwa przebiegi w różnej kolejności, cache, koszt w USD, stop przy limicie tygodnia; potem ocena ścisła
  każdej tezy – rdzeń do 200 tez i rozszerzenie), `pomiar` (pokrycie
  wobec wzorca), `aktualizuj` (co godzinę z automatu: nowe tezy → tagi czynności i ocena względem kart pytań → zapis → publikacja),
  `zapisz`. Definicje kart i dane pomiarowe leżą poza repo (`.dom/wiedza/karty/`).
- `wiedza/references/pytanie-do-bazy.md` przepisane: karta jest drogą domyślną (`karty --do` → jedna karta pytań albo 2–4 karty czynności
  do ok. 75 tys. znaków → wszystkie części w całości, z dopełnieniem), dawne poziomy szybko / normalnie / dokładnie zostają jako droga
  zapasowa, „cały etap” tylko w Claude Code na Macu; zasięg odpowiedzi podaje kartę, jej pokrycie z nagłówka i liczbę tez z dopełnienia;
  budżet karty ok. 4–6 wywołań. Test całej drogi pytanie → odpowiedź na telefonie: symulacja telefonu 29.10.2026 (Sonnet odpowiada całą drogą, 10 pytań inwestora, 1 przebieg): odpowiedź cytuje 83% trafnych tez i 100% Kluczowych przy 5–6 wywołaniach, dawna droga „dokładnie” tego samego dnia – 50% / 56% przy 10 wywołaniach.
- Nowa `wiedza/references/karty.md` (czym są karty, pokrycie wobec wzorca, utrzymanie, kiedy dodać kartę pytań, czego nie robić);
  `indeks.md`: polecenia `karty` i `karta` w obu kanałach, `wiedza_karty.py`, ograniczenia kopii. `wiedza` E i `budowa` (zasada 10):
  najpierw karta. `etap/SKILL.md`: „co i jak kontrolować” – karta pytań kontroli i zamknięcia etapu zamiast „cały etap” z `--kontrola`
  (na Macu nadal wolno `etap --kontrola`). README: sekcja „Karty wiedzy”.
- Tryb głęboki (nowa `wiedza/references/tryb-gleboki.md`): pytanie złożone, którego nie pokrywa żadna karta (albo „tryb głęboki”), czat zapisuje
  w prywatnym repo kopii indeksu (`pytania/<ID>.json`; token zapisu leży w pliku dostępu, poza repo), Mac czyta całą bazę w małych porcjach
  (dwa przebiegi, Sonnet), pisze pełną odpowiedź (Opus: tezy, otwarte sprzeczności, Notatnik z migawki) do `odpowiedzi/<ID>.md`, a czat odbiera
  ją i przekazuje w całości; wstępna odpowiedź z karty idzie od razu. 3–6 minut, ok. 1–2 USD na pytanie, Mac musi nie spać. W Claude Code na Macu
  – lokalnie skrypt `pytania.py` z katalogu automatów (poza repo), bez prywatnego repo. `pytanie-do-bazy.md` (pkt 2.7), `indeks.md`, `karty.md`
  i `wiedza` E odsyłają do procedury.

## dom-budowa [2.12.2] – 2026-10-28

- `wiedza.py etap`: wszystkie Kluczowe (etapu, „Cała budowa” i innych etapów) w pierwszej sekcji, Ważne wg tematów dalej –
  test z telefonu 28.10.2026 pokazał, że czat czyta w całości tylko 3 z 16 części, a resztę przegląda; to, co najważniejsze,
  ma więc być na początku. `pytanie-do-bazy.md`: zapis tego wyniku i reguła „pierwsze części z Kluczowymi zawsze w całości”.
- `etap/SKILL.md`: „co i jak kontrolować” idzie przez poziom „cały etap” z `--kontrola`, także na telefonie – sam Notatnik
  nie wystarcza (test 28.10: czat odpowiedział tylko z migawki Notatnika, bez bazy wiedzy).

## dom-budowa [2.12.1] – 2026-10-28

- `budowa/SKILL.md`, zasada 13: wpis do Skrzynki słowami, bez pól Notion (uwaga inwestora: struktura baz może się zmienić,
  a bez Notion nie da się jej sprawdzić – pola nadaje Mac).

## ja [1.6.1] – 2026-10-28

- `wpisy/references/skrzynka.md`: pozycja Skrzynki = data, treść dosłownie i „Zrobić” jednym zdaniem (intencja: termin, adresat,
  etap); bez pól, statusów i ID baz – obszar i pola nadaje Mac procedurą `wpisy`. `ja/SKILL.md`, zasada 11 – to samo.

## dom-budowa [2.12.0] – 2026-10-28

- Praca bez konektora Notion na claude.ai (blokada organizacji): nowe `tools/migawka.py` – migawka otwartych wpisów Notatnika
  budowy i zadań TASKS (`migawka.md`) publikowana do kopii dla czatu obok indeksu (Notion tylko odczyt tokenem integracji;
  baza nieudostępniona integracji → „niedostępna”). `wiedza/references/indeks.md`: pola dostępu z pliku „🔑 Dostęp asystenta”
  w wiedzy projektu „Dom”, gdy strona Notion jest nieosiągalna; pobranie `migawka.md`. `pytanie-do-bazy.md`, pkt 5: Notatnik
  z migawki z datą stanu w zasięgu. `budowa/SKILL.md`, zasada 13: bez Notion – odczyty z indeksu i migawki, zapisy do
  Skrzynki (plugin `ja`). README: przebiegi na Macu przez launchd i lokalny serwer MCP Notion.

## ja [1.6.0] – 2026-10-28

- Nowa referencja `wpisy/references/skrzynka.md`: dokument Claude „📥 Skrzynka” jako miejsce zapisów z czatu, gdy w rozmowie
  nie ma narzędzi Notion (format pozycji: data, obszar, treść dosłownie, gotowe pola, procedura; „❓” przy brakach; odpowiedź
  inwestorowi), i jej opróżnianie na Macu (każda pozycja jak wpis Dziennika, ślad w „Przetworzone” i w linii „🤖”).
- `ja/SKILL.md`, zasada 11: Notion niedostępny → Skrzynka, nie odmowa; odczyty z indeksu i migawki. `wpisy/SKILL.md`: Skrzynka
  jako czwarte źródło wpisów. `przeglad-dnia/SKILL.md`: przebiegi także z launchd na Macu (`claude -p`, lokalny MCP Notion);
  tryb szybki – cztery odczyty (Skrzynka pierwsza), „nic nowego” i odpowiedź z licznikiem Skrzynki.

## dom-budowa [2.11.0] – 2026-10-28

- `tools/wiedza.py etap "<etap>" [--czesc k] [--kontrola] [--ciekawostki]` – cała wiedza etapu do przeczytania zamiast szukania:
  tezy Kluczowe i Ważne etapu i „Cała budowa” pogrupowane tematami (pełna teza, bez źródeł; Status, Notatnik, SP-n i 💬 zostają),
  komplet Kluczowych z innych etapów, otwarte SP etapu; `--kontrola` dokłada Ważne rodzaju Kontrola / odbiór i Kolejność prac
  z innych etapów (pytania o zamknięcie etapu); `--czesc k` tnie wynik na części po ok. 25 tys. znaków (narzędzie czatu ucina
  dłuższe), nagłówek podaje liczbę tez, znaków i części. Działa też w czacie z kopii indeksu.
- `wiedza/references/pytanie-do-bazy.md`: czwarty poziom „cały etap” (kiedy: pytanie o cały etap, trafienia w ≥ 3 tematach,
  „cały etap”; jak: wszystkie części po kolei, zasięg „części k z n”, budżet wywołań do 20, dokończenie „dokładnie”, gdy okno
  nie udźwignie). Pomiar 28.10.2026 (10 pytań łączących, wzorzec 598 tez, model czyta i wskazuje): „dokładnie” 60% trafnych /
  56% Kluczowych, „cały etap” 68% / 86%; z `--kontrola` przy pytaniu o zamknięcie etapu 55% → 93% trafnych tez w wejściu. Do sprawdzenia
  testem z telefonu (okno i czas przy 14–16 częściach). `indeks.md`: opis polecenia w obu kanałach; odesłania w `wiedza` E
  i `budowa` (zasada 10); README.

## dom-budowa [2.10.0] – 2026-10-27

- Nowa procedura `wiedza/references/pytanie-do-bazy.md` – jak szukać i odpowiadać na pytanie do bazy (czat na telefonie,
  Claude Code, zaplanowane zadania): kilka sformułowań w jednym `szukaj --krotko`, trzy poziomy głębokości
  (szybko / normalnie / dokładnie – dobór po rodzaju pytania lub słowem inwestora), cały główny temat (`temat --lista --krotko`),
  czytanie długich wyników porcjami (narzędzie ucina wynik powyżej ok. 30 tys. znaków), Notatnik po polach (Etap + „Cała budowa”,
  Typ, Status), „nie ma w bazie” dopiero po całej drodze, internet jako podpora bez propozycji zapisu, forma odpowiedzi
  dwuwarstwowa (skrót ze wszystkimi Kluczowymi → „Rozwinąć?”), budżet wywołań. Pomiar na 15 pytaniach: Kluczowe tezy
  w odpowiedzi 73% → 89% (skrót) → 100% (po rozwinięciu).
- `wiedza/SKILL.md`: sekcja E odsyła do nowej procedury; A.5 – porównanie nowego źródła z całym tematem (numeracja T-n, lista
  relacji przed zapisem) wg nowego `references/porownanie.md`. `references/indeks.md`: kanał czatu pobiera kopię tylko gdy jej
  brak (`test -s`), przykład z kilkoma sformułowaniami.
- `budowa/SKILL.md`, zasada 10: szukanie drogą z `pytanie-do-bazy.md`; informacji z internetu nie proponuje się do zapisu.
  `notatka/SKILL.md`, krok 2: duplikaty w Notatniku sprawdzane filtrem Etap + Branża, nie 2–3 słowami.
- Narzędzia jakości: `tools/wiedza_sedzia.py` – sędzia bez filtra danych osobowych przed modelem Claude (decyzja inwestora
  z 26.10.2026; filtr zostaje dla repo i commitów), zgodność z oceną ręczną liczona regułą „y” ↔ ocena 2 (dawna obok);
  `wiedza_jakosc.py reczna --wczytaj PLIK` (gotowy zestaw par); nowe `tools/wiedza_porownanie.py` (`wiedza_jakosc.py pokaz`
  – lokalny HTML pytanie → indeks → Notion, tylko odczyt). Hook `pre-commit` i `build.py` blokują też `porownanie-*.html`.
  Dokumentacja: `references/indeks-sedzia.md`, `indeks-jakosc.md`, README.

## dom-budowa [2.9.0] – 2026-10-26

- Nowe narzędzie `tools/wiedza_sens.py` – odciski znaczenia informacji Bazy wiedzy (model lokalny bge-m3 przez Ollamę,
  tylko Mac) w osobnym pliku obok indeksu i listy „podobne” (do 10 sąsiadów) w indeksie; liczone przyrostowo przez
  `wiedza.py sync` po publikacji, bez Ollamy krok jest pomijany po cichu.
- `tools/wiedza.py`: `szukaj --krotko` z sekcją „Podobne do trafień (po znaczeniu)” (do 8 linii, działa też w czacie
  z kopii indeksu); `szukaj --sens` (Mac) – ranking po słowach łączony z rankingiem po znaczeniu; `duplikaty` –
  kandydaci z list podobnych (`--slowa` – po staremu); `stan` – stan list podobnych. Tryb pełny `szukaj` bez zmian.
- `wiedza/references/indeks.md`: opis sekcji podobnych, `--sens`, nowych `duplikaty` i działania bez Ollamy.
- `notatka/references/scalanie.md`, pkt 1a: wpis zbierający ustalenia z kilku informacji albo dylemat otwartego SP
  też zostaje. MINOR – nowe narzędzie i flagi wyszukiwania.

## dom-budowa [2.8.1] – 2026-10-26

- `wiedza/references/porzadki.md`: wiersz główny scalenia to najpełniejszy wiersz, nie najdłuższa teza – kolejno ocena
  inwestora, liczba źródeł, relacja Notatnik, wyższa Istotność, dopiero potem długość tezy; wybór inny niż w arkuszu
  odnotuj w logu i raporcie. Sprzeczność: ten sam dylemat co otwarty wpis Rejestru → dopnij wiersz do jego relacji
  Informacje zamiast zakładać nowy SP.
- `notatka/references/scalanie.md`: pkt 1a – nie wycofuj listy kontrolnej (punkty do odhaczenia w treści albo więcej niż
  2 relacje Wiedza); taki wpis zostaje, pomiń z powodem.
- `etap/SKILL.md`, „Otwarte sprawy etapu”: wpisy Typ „Pamiętać” niezależnie od Statusu, poza „Odrzucone”. PATCH – poprawki
  treści po porządkach w bazie wiedzy.

## dom-budowa [2.8.0] – 2026-10-26

- Nowa referencja `wiedza/references/porzadki.md` – reguły porządków w bazie wiedzy po przeglądzie bazy: nigdy nie usuwaj
  stron; bieżący stan każdej grupy przed zapisem i log PRZED/PO poza repo; łańcuchy scaleń z jednym wierszem głównym;
  wycofany wiersz – Status „Nieaktualne” i „Scalone do WI-x (data)” na początku Szczegółów; na główny suma Tematów,
  Sprzeczności i Notatnika, dopisane brakujące szczegóły z warunkami obu tez, Źródła tylko niezależne; Mój komentarz
  inwestora nietknięty; nie wycofuj wierszy w otwartym sporze; SPRZECZNOŚĆ – wpis w Rejestrze bez rozstrzygania; ZŁY TEMAT –
  tylko relacja Tematy; filtry „Status ≠ Nieaktualne” w widokach Informacji. Odesłanie w `wiedza/SKILL.md`.
- Nowa referencja `notatka/references/scalanie.md` (odesłanie w kroku 2 `notatka`): wpis wycofany – Status „Odrzucone”
  i „Scalone do WI-x / <wpis> (data)” na początku treści, bez zmiany struktury bazy; wpisów otwartych nie wycofuj;
  widoki Notatnika z filtrem „Status ≠ Odrzucone”. MINOR – nowe reguły i referencje.

## dom-budowa [2.7.0] – 2026-10-26

- `tools/wiedza.py szukaj` przyjmuje kilka zapytań naraz (`szukaj "q1" "q2" "q3"`): każde szukane osobno, wyniki łączone
  reciprocal rank fusion bez powtórzeń, przy linii znacznik `WI-n [1,3]` (które zapytania ją znalazły). Jedno zapytanie
  działa jak dotąd; w nocy dalej jedno zapytanie w cudzysłowie i linia pełna.
- `--krotko`: zwarta linia dla czatu (teza do 220 zn., tematy, źródła jako ZRD-n typ/wiarygodność, bez tytułów, „Kto” i linków),
  domyślnie 25 linii. Przy jednym zapytaniu z `--krotko` linie pasujące do pojedynczego słowa odpadają, gdy pełnych trafień
  i „co najmniej połowa słów” jest 12 lub więcej; przy kilku zapytaniach bez odcinania.
- `temat NAZWA --lista [--krotko]` – wszystkie widoczne informacje tematu.
- Poziomy dopełnienia: nagłówek i `--json` (`poziom`) podają, ile dopisanych linii pasuje do co najmniej połowy słów,
  a ile do któregokolwiek. Domyślny wynik i `--json` poza tym bez zmian (regresja: 1219/1219 przypadków identycznych).
- `tools/wiedza_synonimy.txt`: 9 grup – formy odmienione w `pf`, `rekuperacja`, `bk`, `wieniec`, `ocieplenie` i nowe grupy
  `betonowanie`, `okno`, `zasypka`, `stempel` (wybrane pomiarem, bez alarmu obserwatora).
- Pomiar na zamrożonym zestawie (53 pytania, ten sam stan bazy): recall@widziane 3 sformułowania + `--krotko` 42,0% wobec
  25,3% dziś (+16,7 pkt) przy 0,62× znaków wyniku; obserwator jakości – 0 alarmów. Opis: `wiedza/references/indeks.md`.
  MINOR – nowe flagi.

## dom-budowa [2.6.2] – 2026-10-20

- Start sesji Claude Code nie uruchamia już niczego sam: hooki `SessionStart` (skan dokumentów, synchronizacja indeksu wiedzy
  z publikacją kopii, przypominacz jakości wyszukiwania) usunięte z `.claude/settings.json`; polecenia zostają jako pozycje listy
  wyboru na starcie sesji („Dokumenty budowy”, „Indeks wiedzy”). `dokumenty` i `wiedza/references/indeks.md` opisują to wprost.
  PATCH – zmiana treści.

## ja [1.5.5] – 2026-10-20

- Lista wyboru na starcie sesji Claude Code (`CLAUDE.md`): Skrzynka zmian, Pomysły, git pull, Dokumenty budowy, Indeks wiedzy –
  domyślnie nic nie zaznaczone; wcześniej skrzynka, pomysły i przewodnik wykonywały się automatycznie. `ja` („Na starcie rozmowy”)
  i `rozwoj-harnessu` (tabela, krok A.4, sekcja C) zgodne z tym; `AGENTS.md` i README opisują nowy start. PATCH – zmiana treści.

## dom-budowa [2.6.1] – 2026-10-20

- `budowa` („Domknięcie każdej rozmowy”) i `etap` (wynik w rozmowie): ten sam stały format odpowiedzi co w `ja` – 🛑 Potrzebuję
  Twojej odpowiedzi (na górze, tylko gdy coś stoi), ✅ Zrobione, ⏳ Niezrobione. PATCH – zmiana treści.

## ja [1.5.4] – 2026-10-20

- Format odpowiedzi po pracy (🛑 / ✅ / ⏳) jest teraz jedną regułą w `AGENTS.md` (czytają ją wszyscy agenci), a nie tylko w `CLAUDE.md`
  i `ja`; `wpisy` (podsumowanie) i `rozwoj-harnessu` (krok B.8) używają go też.
- `rozwoj-harnessu`, B.6: usunięte „obce zmiany zgłoś” – równoległe sesje nie są powodem do uwag w odpowiedzi; kolizję zgłasza się
  tylko, gdy realnie utrudnia zmianę (`CLAUDE.md`, 0a). PATCH – zmiana treści.

## ja [1.5.3] – 2026-10-20

- HZ-10: `przeglad-dnia`, tryb wieczorny, krok 6 – gdy suplement ma Buy = tak, przegląd zakłada jedno zbiorcze zadanie
  „Zamówić suple: <nazwy>” z terminem najdalej za 3 dni (albo dopisuje do istniejącego, bez dublowania); pola Buy i bazy
  Zakupy nie rusza; wzmianka w „Jutro – plan” i w linii „🤖”.
- `ja`, „Domknięcie rozmowy”: stały format odpowiedzi – 🛑 Potrzebuję Twojej odpowiedzi (na górze, tylko gdy coś stoi),
  ✅ Zrobione, ⏳ Niezrobione. PATCH – zmiany treści. (Reguła równoległych sesji i ten sam format w `CLAUDE.md`.)

## dom-budowa [2.6.0] – 2026-10-19

- Nowe polecenie `tools/wiedza_jakosc.py sedzia` (moduł `tools/wiedza_sedzia.py`) – sędzia LLM dla obserwatora jakości: niezależny
  model ocenia, czy wyniki wyszukiwania odpowiadają na ogólne pytania budowlane (0/1/2), z metrykami P@12, MRR, zgodnością z oceną
  ręczną i porównaniem do poprzedniego przebiegu. Domyślnie tylko na sucho; wysyłka wymaga `--wyslij` i jawnego `--model`.
- Do modelu idą tylko pytanie, teza, szczegóły, temat i etap; pola „Kto” i „Z kim” są zablokowane na stałe, a każdy wiersz
  przechodzi filtr danych osobowych i słów zakazanych (normalizacja tekstu, wzorce telefonów, adresów, e-maili, nazw własnych).
  Model działa bez narzędzi, hooków i serwerów MCP (kontrola zdarzenia init), po kanarku na zmyślonej treści; wyniki wracają
  wyłącznie jako liczby, oceny leżą w pamięci poza repo. Hook startu nigdy nie wywołuje sędziego.
- Nowy `wiedza/references/indeks-sedzia.md`; `indeks-jakosc.md` odsyła do niego.

## dom-budowa [2.5.1] – 2026-10-19

- Kolumna statusu w TASKS nazywa się w Notion „Status”, a procedury i mapy pisały „PLANNED” (to tylko nazwa jednej z opcji
  statusu). Ujednolicone w `notatka` (i `notion-schematy.md`), `harmonogram`, `przeglad-tygodnia` i mapie Notion budowy;
  wartości opcji (TO DO, PLANNED, WAITING…) bez zmian. PATCH – poprawka treści.

## ja [1.5.2] – 2026-10-19

- To samo ujednolicenie w `zadania` (tabela pól i statusów, sekcja D) i w mapie Notion `ja`. PATCH – poprawka treści.

## ja [1.5.1] – 2026-10-19

- `przeglad-dnia`, tryb wieczorny: jawna kolejność wykonania – krok 5 (luki w zadaniach) przed budową, żeby zadanie prywatne
  z pustym Obszarem nie trafiło do przeglądu budowy; rozpoznawanie zadań ruszonych przez procedury po linku w śladzie
  „→ <gdzie>: <link>” (format z `wpisy`), nie po zgadywanym słowie. `zadania`, sekcja D: bez reguły opartej na relacjach
  Harmonogram i Dziennik budowy – widok przeglądu dnia ich nie zwraca. PATCH – poprawka treści.

## ja [1.5.0] – 2026-10-19

- `przeglad-dnia`, tryb wieczorny: nowy krok 5 „Zadania – zmiany dnia i luki w kolumnach” – zadania ze wszystkich obszarów
  zmienione tego dnia (także ręcznie w Notion): zamknięte, w toku, dodane lub zmienione, osobno te ruszone przez procedury;
  wynik w nowej linii „Zadania” wpisu w Przeglądach dziennych i w liczniku linii „🤖”. Odczyt przez nowy widok TASKS
  „🤖 Zmiany – od wczoraj (przegląd dnia)”, dzień cięty po czasie polskim. Kolejne kroki przenumerowane (Jutro 6, Research 7,
  wpis 8, linia „🤖” 9, odpowiedź 10).
- `zadania`: nowa sekcja D – reguły uzupełniania pustych kolumn (Obszar, Kto, Priority, Kategoria, Desc; Status i When bez zmian,
  wątpliwości do „❓”); „zrobiłem X” szuka też zadań zamkniętych w ostatnich 7 dniach, żeby ręcznie zamknięte zadanie
  nie dawało fałszywego „nie znalazłem”.
- Mapa Notion `ja`: widok przeglądu dnia z ID. README i `AGENTS.md`: opis przeglądu dnia.

## dom-budowa [2.5.0] – 2026-10-19

- Nowe narzędzie `tools/wiedza_jakosc.py` – obserwator jakości wyszukiwania w indeksie wiedzy (POM-10): zbiór złoty
  (zapytania wyprowadzone z indeksu plus wbudowany zestaw ogólnych pytań z `tools/wiedza_jakosc_pytania.json`), historia
  przebiegów z porównaniem do poprzedniego i do bazy, alarmy regresji utrzymywane do potwierdzenia w `raport`,
  porównanie z wyszukiwarką Notion (`notion`, tylko odczyt, budżet żądań), ręczna ocena trafności (`reczna`), własne
  pytania kontrolne (`dodaj`) i cichy przypominacz tygodniowy (`przypomnij`, hook startu sesji).
- `tools/wiedza.py szukaj`: lokalny dziennik zapytań `szukaj.log.jsonl` (tylko ta maszyna, tryb 600, rotacja 2 MB,
  wyłączany `WIEDZA_LOG=0`); kanał zapytania z `WIEDZA_KANAL` albo środowiska Claude Code.
- Dane obserwatora leżą wyłącznie w `.dom/wiedza/jakosc/` poza repo; `.gitignore`, hook `pre-commit` i `tools/build.py`
  blokują ich nazwy w repo.
- Nowy `wiedza/references/indeks-jakosc.md`; `indeks.md` i `przeglad-tygodnia` (Spójność) odsyłają do raportu jakości.
- `.claude/settings.json`: trzeci hook startu (`wiedza_jakosc.py przypomnij --cicho`) i zezwolenie dla narzędzia.

## dom-budowa [2.4.1] – 2026-10-18

- `tools/wiedza.py szukaj`: poprawka klasy zapytań, które po 2.4.0 wypadały gorzej niż dawniej (pytanie z rzadkim słowem spoza
  tematu, np. czasownikiem, dostawało największą wagę w rankingu). Dopełnienie częściowe włącza się poniżej 12 trafień
  dopasowania wszystkich słów (było 5), wiersze dopełnienia są porządkowane najpierw liczbą pasujących słów, a w części
  z pełnym dopasowaniem wyżej stoją wpisy z dokładną formą wpisanego słowa. Pomiar na 3383 zapytaniach: względem wersji sprzed
  poprawek 616 wygranych i 16 przegranych, względem 2.4.0 – 48 wygranych i 5 przegranych (straty po 1–2 punkty).
- `references/indeks.md`: opis dopełnienia częściowego i pola `pelnych` dostosowany do nowych reguł.

## dom-budowa [2.4.0] – 2026-10-17

- Nowe narzędzie `tools/wiedza.py` – indeks Bazy wiedzy: lokalna kopia czterech baz Notion w SQLite z wyszukiwaniem
  pełnotekstowym, tylko do odczytu (Notion zostaje jedynym miejscem zapisu). Polecenia: `sync`, `szukaj`, `temat`,
  `duplikaty`, `stan`, `publikuj`; kopia dla czatu trafia do prywatnego repo. Synonimy budowlane w `tools/wiedza_synonimy.txt`.
- Nowy `wiedza/references/indeks.md` – trzy kanały użycia indeksu: Claude Code, czat/telefon i przebieg nocny; `szukaj --json` zwraca też `pelnych` (liczba trafień pełnych, reszta to dopełnienie częściowe).
- Odporność kopii indeksu: `publikuj --wymus` i `--reset`, kontrola, że repo kopii jest prywatne, samonaprawa uszkodzonego
  indeksu i uprawnienia 700/600; nowy `wiedza/references/indeks-awarie.md` opisuje komunikaty, odnowienie tokenów i odtworzenie repo.
- `wiedza`: A.5 szukanie w indeksie, A.7 synchronizacja po zapisie, E odczyt przez indeks; `notion-wiedza.md`: krok 7 planu
  zapisu, typy pól Rejestru sprzeczności i dopasowanie pola „Pytanie do” po prefiksie.
- `budowa` (zasady 6 i 10): indeks jako pierwszy sposób szukania w wiedzy; `przeglad-tygodnia` (Spójność): stan indeksu
  i duplikaty; mapy Notion (`budowa/references/notion-mapa.md`, `zrodla.md`) opisują indeks.
- `.claude/settings.json`: drugi hook startu (`sync --publikuj --cicho`) i zezwolenie dla `tools/wiedza.py`.
- Utwardzenie repo: `tools/build.py` pomija katalog `.maister` w kontroli prywatności i traktuje rozszerzenia SQLite jako
  pliki binarne; `.gitignore` i hook `pre-commit` blokują pliki SQLite.

## ja [1.4.3] – 2026-10-17

- Mapa Notion (`ja/references/notion-mapa.md`): podstrona „🔑 Asystent – dostęp” pod „🤖 Asystent AI” (dostęp czatu do indeksu
  wiedzy). PATCH – poprawka mapy.

## ja [1.4.2] – 2026-10-17

- `przeglad-dnia`, tryb szybki: zawsze trzy odczyty (Dziennik, „📝 Wpisy”, strony z widgetu); reguła 15 minut
  ocenia każde źródło osobno – świeża strona nie zatrzymuje już całego przebiegu; sam brak kropki to nie urwany wpis;
  odpowiedź podaje nowe wpisy per źródło („Dziennik n · Wpisy n · widget n”).
- `wpisy`: bloki pisane wprost w treści „📝 Wpisy” to nowe wpisy (ślad `(Wpisy)`, po przetworzeniu treść strony pusta);
  mapa Notion `ja` – opis „📝 Wpisy”. PATCH – poprawka treści.

## ja [1.4.0] – 2026-10-17

- Strona ✅ Zadania w zakładkach (📅 Dziś i tydzień z przełączanymi widokami, 🛒 Zakupy, 🏠 Prywatne, 🏗 Budowa, 👪 Dziecko);
  `zadania`, sekcja C i mapa Notion `ja` z ID widoków; `ja`, zasada 10: zakładki zamiast długich stron.
- HZ-7: zakupy do bazy 🛒 Zakupy (nie do TASKS); zadanie tylko przy terminie lub pilne – `zadania`, sekcja „Zakupy”;
  liczniki zakupów w przeglądach dnia i tygodnia; baza w mapie Notion.
- HZ-8: research RES-n robiony wieczorem (`przeglad-dnia`, krok B.6), odpowiedzi „RES-n” i sprzątanie „❓” (`wpisy`); baza 🔎 Research w mapie.
- HZ-9: format pytań w „❓” – osobny checkbox na pytanie, kontekst w „Szczegółach” (`wpisy/references/pytania.md`);
  zaznaczony checkbox liczy się jako odpowiedź.

## ja [1.3.4] – 2026-10-16

- HZ-5: książka, film/serial i pomysł na prezent to nie zadanie – idą do Books, 🎬 Films i na stronę osoby; zadanie tylko
  przy terminie lub decyzji o zakupie (`zadania`); baza 🎬 Films w mapie Notion `ja`.
- HZ-6: tematy do przegadania z dzieckiem i partnerką zawsze na stronę osoby, po świeżym zdarzeniu także zadanie
  z terminem +3 dni (`ja`, zasada 9; odwołanie w `dziecko`).

## ja [1.3.3] – 2026-10-16

- Strona „🤖 Asystent AI” przeniesiona na najwyższy poziom Private (była pod DOM) i trzyma skrzynkę Zmiany do harnessu
  oraz bazę Pomysły na rozwój – dla budowy i spraw osobistych. Lista stałych stron, mapa `ja`, `rozwoj-harnessu`
  i strona „🗺 Mapa Notion” zaktualizowane (ID stron i baz bez zmian).

## dom-budowa [2.3.3] – 2026-10-16

- Na DOM nie ma już Pomysłów na rozwój ani strony Asystent AI – w „🤖 Dla asystenta” jest odnośnik; mapa Notion
  budowy i `zrodla.md` wskazują nowe miejsce.

## ja [1.3.2] – 2026-10-16

- Baza TASKS przeniesiona z DOM na stronę ✅ Zadania (ID i widoki bez zmian) – mapa Notion `ja` zaktualizowana.

## dom-budowa [2.3.2] – 2026-10-16

- Na DOM zamiast bazy TASKS toggle „✅ Zadania budowy” z widokiem „🏗 Zadania budowy – otwarte” (Obszar Dom/puste)
  i odnośnikiem do strony ✅ Zadania; mapa Notion i `zrodla.md` zaktualizowane.

## dom-budowa [2.3.1] – 2026-10-15

- Sekcja „🔴 Do zamknięcia przed …” na DOM to teraz nagłówek rozwijany z widokiem Notatnika „🔴 Blokady – <etap>”
  (Krytyczne + otwarte + bieżący etap i formalności) zamiast ręcznej listy checkboxów. `budowa` (zasada 12), `notatka`,
  `etap` (A.7), `przygotowanie`, `przeglad-tygodnia` (Spójność) i mapa Notion zaktualizowane.

## dom-budowa [2.3.0] – 2026-10-15

- Zakładka 🏗 Etap na DOM przebudowana: wspólne Harmonogram i „Do zamknięcia” u góry, niżej zakładki etapów
  (Całość, Stan zero, SSO, Deweloperski, Wykończenie, Teren i ogród) z przewodnikiem etapu, widokiem Checklisty i otwartych
  spraw Notatnika. Strona „Etapy budowy – przewodnik” to już tylko odnośnik; mapa Notion, `zrodla.md` i `etap` zaktualizowane.

## ja [1.3.1] – 2026-10-15

- `ja`, zasada 8: generowany przewodnik to wyjątek od zmian punktowych (zastępowany w całości); wersja pluginów tylko
  na stronie „Asystent AI – harness” (Mapa Notion odsyła tam). Wejście z widgetu sprawdzone testową stroną.

## ja [1.3.0] – 2026-10-15

- `wpisy`, `przeglad-dnia` (tryb szybki): nowe wejście Dziennika – strony zakładane widgetem „nowa strona” w telefonie
  na najwyższym poziomie Private. Wpis = każda strona spoza listy stałych stron (porównanie po ID; 🔒 Prywatne na liście,
  nigdy nieotwierana); strona z podstronami/bazą albo wyglądająca na nowy obszar → pytanie w „❓”, bez przenoszenia.
  Po przetworzeniu strona idzie pod „🗃 Przetworzone podstrony”; świeża (< 15 min) czeka na następny przebieg, pusta → pominięta.
  „📝 Wpisy” działa dalej.
- Mapa `ja/references/notion-mapa.md`: komplet stałych stron najwyższego poziomu z ID (doszły DASHBOARD, DOM, Dziennik, ID Prywatnych).
- `ja`, zasada 8: harness i Notion mówią to samo – zmiana miejsca lub struktury obejmuje wszystkie opisy w repo i w Notion
  (lista miejsc); rozbieżność Notion z mapą → propozycja aktualizacji, nie ciche dopasowanie. `rozwoj-harnessu` B.7 odsyła do niej.

## dom-budowa [2.2.2] – 2026-10-15

- Mapa Notion budowy: wiersz Dziennika wymienia wszystkie wejścia wpisów (bloki, „📝 Wpisy”, strony z widgetu w Private).

## dom-budowa [2.2.1] – 2026-10-15

- `etap`, plan etapu krok 7: przy zmianie etapu przestawiany jest też widok „🎯 Na teraz – <etap>” w „✅ Checkliście budowy”.

## dom-budowa [2.2.0] – 2026-10-15

- Nowa baza Notion „✅ Checklista budowy” (strona na dole DOM, wzmianka w zakładce 🏗 Etap): punkty kontroli prac
  ze scalonych checklist kursu, z polami Etap, Element, Faza, Zrobione, Uwagi, Dotyczy nas i widokami na etapy.
  Mapa Notion i procedura `etap` (źródła, bramka krok 2 i 8, odbiór krok 2) korzystają z niej przy bramkach i odbiorach.

## ja [1.2.3] – 2026-10-15

- POM-9 (etap 4): mapa Notion – Relacja i Wesele pod Rodziną, Books w Collections, Quick notes w Archiwum, DASHBOARD
  w zakładkach z podstroną „🗺 Mapa Notion” (opis całości i kroki dla inwestora).

## ja [1.2.2] – 2026-10-15

- POM-9 (etapy 1–3): mapa Notion – nowa struktura najwyższego poziomu (Zadania, Rodzina, Zdrowie, Ja, WORK, Wiedza,
  Collections, Archiwum, Prywatne) z ID w `ja/references/notion-mapa.md`; strony przeniesione w całości (ID bez zmian).

## ja [1.2.1] – 2026-10-15

- `ja`, zasada 5: strona „🔒 Prywatne” i jej podstrony poza zasięgiem asystenta (nie czytać, nie przeszukiwać, nie cytować);
  wpis intymny z Dziennika zostaje w „❓” z pytaniem o ręczne przeniesienie; hasła nigdy nie są przepisywane. Mapa: strona
  „💞 Relacja” (obszar w bazie Obszary – konfiguracja), DASHBOARD jako strona startowa.

## dom-budowa [2.1.2] – 2026-10-15

- `budowa`, zasada 11: „🔒 Prywatne” poza zasięgiem także procedur budowy.

## ja [1.2.0] – 2026-10-15

- Nowy skill `przeglad-tygodnia-osobisty`: tydzień spraw osobistych (zadania prywatne/dziecko/praca, emocje i produktywność
  w liczbach, dziecko, wesele, suple) na stronie „📅 Przeglądy tygodniowe” pod Dziennikiem, z linią i odnośnikiem do przeglądu
  budowy (uruchamia `przeglad-tygodnia` z dom-budowa); czyta przez widoki „🤖 …” (limit zapytań) i przeglądy dzienne;
  przejmuje porządki w Dzienniku oraz przypomnienia o skrzynce zmian i pomysłach. Jedno zadanie tygodniowe poza projektem.
- Strona „💍 Wesele” i obszar „Wesele” w bazie Obszary (procedura ogólna – bez zmian w procedurach; tylko mapa).

## dom-budowa [2.1.1] – 2026-10-15

- `przeglad-tygodnia`: tylko budowa – wpisy o budowie czekające w „❓” Dziennika; porządki w Dzienniku, skrzynka zmian
  i pomysły przeniesione do `przeglad-tygodnia-osobisty` (plugin ja); zwraca link do wpisu, gdy wywołuje go przegląd osobisty.

## ja [1.1.0] – 2026-10-15

- `przeglad-dnia`, tryb wieczorny: budowa i sprawy osobiste mają osobne przeglądy – osobisty w nowej stronie „📆 Przeglądy
  dzienne” pod Dziennikiem (codziennie, bez treści emocji), budowa w „📆 Przeglądy dzienne – budowa” na DOM (pisze `budowa`,
  sekcja „Wieczorem”); w osobistym jedna linia „🏗 Budowa” z odnośnikiem do wpisu budowy z tego dnia. Powód: intensywne dni
  na budowie zasłaniały resztę.
- `wpisy`: wpisy pisane jako osobne strony inwestor zakłada w „📝 Wpisy” (podstrona Dziennika) – jej podstrony to nowe wpisy;
  tryb szybki czyta Dziennik i „Wpisy”. Pola „Gdzie” / „Jak zapisać” w bazie Obszary są nadrzędne także dla obszarów
  obsługiwanych przez skille (konfiguracja z Notion bez zmian harnessu).

## dom-budowa [2.1.0] – 2026-10-15

- `budowa`, sekcja „Wieczorem”: zamiast samego odczytu pisze **przegląd dnia budowy** (dziś, decyzje czekające, jutro) do
  „📆 Przeglądy dzienne – budowa” (strona wróciła na DOM) i zwraca link do przeglądu osobistego; ręcznie „przegląd dnia budowy”.

## ja [1.0.0] – 2026-10-15

POM-8: jeden Dziennik w Notion na wszystko + drugi plugin. Repo przemianowane na `sztalinux/notion-plugin` (marketplace
z dwoma pluginami).
- Nowy plugin `ja`: skill kontekstowy `ja` (kontekst osobisty, skrzynka zmian na starcie rozmowy, mapa procedur, zasady,
  `references/notion-mapa.md`), `wpisy` (router strony „📓 Dziennik” – mechanika dawnego `inbox`, obszary z bazy Notion
  „🧭 Obszary Dziennika”, nowy obszar = wiersz w bazie, nie zmiana harnessu; podstrony też są wpisami), `emocje` (Wpisy emocji,
  Dziennik produktywności, podsumowania na prośbę), `zadania` (wspólna TASKS z polem Obszar, zmiana statusu po „zrobiłem X”),
  `dziecko` (strona dziecka w sekcjach), `suple` (Buy / Status / Last break).
- Przeniesione z `dom-budowa`: `przeglad-dnia` – dwa tryby: szybki (co 1–2 h, nowe wpisy na bieżąco, pusty Dziennik = koniec
  bez zapisów, pomija wpisy świeższe niż 15 min) i wieczorny (ostatni przebieg, podsumowanie dnia i plan na jutro ze wszystkich
  obszarów w Przeglądach dziennych codziennie, część budowlana z `budowa` → „Wieczorem”, analiza pomysłów); oba zadania
  poza projektem i `rozwoj-harnessu` (dwa pluginy, wersje per plugin,
  pole Plugin w skrzynce, changelog z nagłówkiem pluginu).
- Odczyt baz: limit Notion obejmuje też tryb rows (wyczerpany 15.10) – procedury czytają przez zapisane widoki (tryb view, bez
  limitu) i wyszukiwarkę z parametrem bazy; Obszary przez widok „🤖 Aktywne (dla asystenta)” (także `budowa`, zasada 6).
- Wpisy-podstrony w Dzienniku po przetworzeniu przenoszone pod „🗃 Przetworzone podstrony” (nie wycinane z treści – to by je
  skasowało); data podstrony bez daty w treści = data jej ostatniej edycji. Sprawdzone na pierwszym przebiegu 15.10.
- HZ-3 `rozwoj-harnessu`, `ja`: wpisy w skrzynce z pustym Statusem (dodane ręcznie) są do wdrożenia – asystent najpierw
  uzupełnia ich pola; puste pola pomysłów uzupełnia przy analizie.
- Instrukcje projektu „Dom” zmienione (skrzynka opisana w `ja`) – wklej na nowo `dist/claude-ai-projekt/instrukcje.md`.

## dom-budowa [2.0.0] – 2026-10-15

POM-8 – zmiana struktury danych:
- `inbox` usunięty (zastąpiony przez `wpisy` w pluginie `ja`); `przeglad-dnia` i `rozwoj-harnessu` przeniesione do `ja`.
- `budowa`: „Na starcie” odsyła do `ja`; nowe sekcje „Luźny wpis z Dziennika” (klasy wpisu, jednoznaczność, źródło,
  duplikaty, tabela klasa → procedura) i „Wieczorem” (część budowlana przeglądu dnia); mapa procedur bez `inbox`.
- TASKS (dawniej „TASKS (2)”) jest wspólna ze sprawami osobistymi: nowe pole Obszar – procedury budowy ustawiają Obszar = Dom,
  puste = stare wiersze budowy; widoki „🏗 ToDo/Doing – Dom” i „⏳ Czekam na” filtrują Dom/puste (`notatka`, `harmonogram`,
  `przeglad-tygodnia`, schematy, mapa Notion).
- Strona DOM bez Inboxu (odnośnik do „📓 Dziennik”); Przeglądy dzienne przeniesione pod Dziennik; `przeglad-tygodnia` liczy
  i czyści wpisy Dziennika zamiast Inboxu.
- Narzędzia: `tools/build.py` dla wielu pluginów (walidacja per plugin, unikalne nazwy skilli, dowiązania `.claude/skills/`
  i `.agents/skills/` na każdy skill, `dist/<plugin>.plugin`); `tools/dokumenty.py` dokłada do przewodnika drugą mapę Notion
  (sprawy osobiste).

## [1.9.5] – 2026-10-14

- HZ-4 `budowa` (zasada 12), `notatka`: kolumny baz roboczych (Notatnik, TASKS) to krótkie właściwości – Notatka i Desc
  mają jedno zdanie; szczegóły, listy (checkboxy), kontekst, uzasadnienie decyzji i dopiski z datą idą do treści strony.
  Pola Bazy wiedzy i Rejestru bez zmian (opisuje je `wiedza`).

## [1.9.4] – 2026-10-14

- `inbox`, `przeglad-dnia`, `przeglad-tygodnia`: „Przetworzone” pogrupowane dzień po dniu w zwijanych blokach (najnowszy
  na górze, tytuł z datą i skrótem linii „🤖”); linia „🤖” i przetworzone wpisy trafiają do bloku dnia, kolejny przebieg
  tego dnia dopisuje się do niego; przegląd tygodnia czyści bloki starsze niż 14 dni. Ostrzeżenie: edycja Inboxu
  nie obejmuje nagłówka „✅ Zadania” (Notion zdejmuje wtedy zwijanie).

## [1.9.3] – 2026-10-14

- HZ-2 `inbox`, `przeglad-dnia`: po przebiegu pierwszy poziom Inboxu jest pusty (gotowy na wpisy następnego dnia) –
  linia „🤖” idzie na górę „Przetworzone”, nie pod „Jak używać”.
- `przeglad-dnia`, nowy krok 5: wpis w „📆 Przeglądy dzienne” (najnowszy pierwszy); ręczny przebieg = osobny wpis z tą samą
  datą i dopiskiem „(ręczne)”, „(ręczne 2)”…, bez nadpisywania wcześniejszych; sprostowanie starszego wpisu = linia
  z odesłaniem. Cel przeglądu: „krótkie podsumowanie” zamiast „jednej linii”. Strona dodana do mapy Notion.

## [1.9.2] – 2026-10-13

- HZ-1 `wiedza`, sekcja A: jedno źródło (ZRD) na lekcję, artykuł, odcinek lub rozmowę, z powiązaniami autora w polu Kto;
  materiały tego samego autora (kurs, blog, podcast, stare notatki z nich) nie liczą się jako potwierdzenia – powtórzenie
  trafia do „Najważniejsze”, nowy szczegół jako uzupełnienie.

## [1.9.1] – 2026-10-13

- `wiedza`, sekcja B: blok „W pigułce” w odpowiedzi po przetworzeniu źródła – 3–8 najważniejszych tez z całego
  materiału (wszystkie etapy, z WI-x), gdy źródło dało ≥ 3 informacje; inwestor wie, co doszło, bez otwierania Notion.

## [1.9.0] – 2026-10-13

- Nowa procedura `przeglad-dnia` (codzienny wieczorny przegląd bez inwestora): Inbox bez pytań w rozmowie (przeniesione
  z „trybu wieczornego” w `inbox`), analiza nowych pomysłów (max 3 na wieczór), „na jutro” (zadania, kroki, dostawy,
  zamówienia), linia „🤖” z licznikami i punktami „jutro”; sekcja „Rozszerzanie” na kolejne codzienne kroki.
- `inbox`: zamiast trybu wieczornego – odesłanie do `przeglad-dnia`. Zaplanowane zadanie na claude.ai: nowe polecenie
  „Przegląd dnia (skill przeglad-dnia)”.

## [1.8.2] – 2026-10-12

- `budowa`, zasada 6: odczyt baz najpierw trybem rows (filtr strukturalny – działa mimo wyczerpanego limitu SQL), potem
  view, SQL tylko do zliczeń/łączeń; rollupy w rows/view to odnośniki – pobieraj strony albo zaznacz brak.

## [1.8.1] – 2026-10-12

- `przeglad-tygodnia`: przypomnienie przed krokiem już po 7 dniach (w tygodniu tuż przed krokiem); pod koniec etapu
  (następny za ≤ 8 tygodni) do „Wiedzy na teraz” wchodzi następny etap, a widok „🎯 Na teraz” obejmuje oba.
- Notion, Baza wiedzy: blok „🗂 Wiedza wg etapu” z zakładką na każdy etap.
- `budowa`, zasada 6: limit zapytań SQL w Notion – czytaj widokami (tryb view), przy limicie przejdź na view.

## [1.8.0] – 2026-10-12

- `wiedza`: Etap informacji = **kiedy wiedza będzie potrzebna** (najwcześniejszy etap decyzji / zamówienia / przewidzenia),
  nie etap tematu; po przetworzeniu źródła podział „Na teraz” (bieżący etap) i „Na później” (liczniki etapów).
- Notion, Informacje: pole „Pokazano”; zakładki „🎯 Na teraz – Stan zero” (bieżący etap + Cała budowa) i „🗂 Wg etapu”.
  Przegląd etapów istniejących informacji: 15 przeniesionych do etapu, w którym trzeba działać.
- `przeglad-tygodnia`: sekcja „Wiedza na teraz” – max 6 informacji, najpierw pod kroki z 14 dni i otwarte decyzje,
  potem niepokazane; „Pokazano” zapobiega powtórkom z tygodnia na tydzień, reszta licznikiem.
- `etap`: przy zmianie etapu przestawienie widoku „🎯 Na teraz”; wiedza etapu wpleciona w plan.

## [1.7.1] – 2026-10-12

- `inbox`: trzy strefy – na wierzchu tylko nowe wpisy, niejasne z pytaniem przenoszone do „❓ Czeka na Twoją odpowiedź”
  (tam odpowiedź pod pytaniem), załatwione do „Przetworzone”; linia „🤖” z ostatniego przebiegu jest zastępowana, nie dopisywana.
  Strona DOM: nowy zwijany nagłówek „❓ Czeka na Twoją odpowiedź” i nowa podpowiedź „Jak używać”.

## [1.7.0] – 2026-10-12

- Notion, Informacje: pola **Istotność** (Kluczowe / Ważne / Ciekawostka) i **Mój komentarz** (pole inwestora); na stronie
  Baza wiedzy zakładki „🆕 Do przejrzenia” (wg Istotności), „⭐ Kluczowe i ważne”, „💬 Z moim komentarzem”.
- `wiedza`: propozycja Istotności przy zapisie (po przejrzeniu decyduje inwestor), Ciekawostki w odpowiedziach tylko
  licznikiem, komentarz inwestora pokazywany przy informacji; sekcja H – sprzeciw/wątpliwość w komentarzu → jedno
  proponowane działanie (pytanie do projektanta, SP, „Nieaktualne”). „Przejrzałem nowe” przyjmuje ocenę i komentarz.
- `przeglad-tygodnia`: nowa wiedza bez ciekawostek, Twoje komentarze z ostatnich 7 dni.

## [1.6.0] – 2026-10-12

- Notion: baza „💡 Pomysły na rozwój” na stronie DOM (rozwijana sekcja nad „Dla asystenta”, widok „💡 Tablica”) –
  pomysły na harness i cały setup (Notion, Excel, zdjęcia, automatyzacje), ID POM-n.
- `rozwoj-harnessu`, sekcja C: zapis pomysłu, analiza (co jest, co trzeba zrobić, ograniczenia i zgody, nakład,
  zależności, decyzje, rekomendacja; niejasne → „Pytania do mnie”), wdrożenie tylko na polecenie „zrób POM-n”.
- `inbox`: „pomysł: …” → baza pomysłów; tryb wieczorny analizuje też nowe pomysły. `przeglad-tygodnia`: licznik pomysłów.
- Claude Code na starcie: jedna linia o pomysłach (nowe do analizy, „Do zrobienia”), bez wdrażania.

## [1.5.1] – 2026-10-12

- `inbox`: wpis = każdy blok pierwszego poziomu pod „📥 Inbox” (akapit lub punkt, także zaczynający się od daty),
  poza „Jak używać” i „Przetworzone”; jeden blok może zawierać kilka spraw.

## [1.5.0] – 2026-10-12

Planowanie i obsługa budowy: harmonogram, „czekam na”, zamówienia, umowy i gwarancje, płatności.
- Nowa procedura `harmonogram`: ułożenie harmonogramu (kroki z numerami etapów jak w Excelu, Kto, zależności, „bez odwrotu”,
  pewność terminu), terminy pochodne (zamówienia z wyprzedzeniem, zadanie bramki, umówienie kierownika/geotechnika,
  pogoda, transza), przesunięcia z przeliczeniem zależnych kroków, „czekam na”, „co mnie czeka”.
- Notion: bazy Harmonogram (widok „📅 Oś czasu”), Zamówienia i dostawy („🛒 Do zamówienia”), Umowy i gwarancje
  („🛡 Gwarancje”); TASKS: pole „Kto”, relacja Harmonogram, widoki „⏳ Czekam na” i „📆 Kalendarz”. Strona DOM:
  Harmonogram i Zamówienia w zakładce Etap, Umowy w zakładce Wykonawcy.
- `zakupy`: lista i dostawy w bazie Zamówienia; `oferta`: po podpisaniu wiersz w Umowach; `etap`: po odbiorze krok
  „Zrobione”, daty gwarancji/rękojmi; `dziennik`: status kroku, przesunięcia → `harmonogram`; `notatka`: TASKS z „Kto”.
- `koszty`: arkusz Płatności (proponowany układ w `references/arkusze.md`, dodaje inwestor) zamiast Wydatków „Planowane”.
- `inbox`: zadania i cudze terminy → `harmonogram`; tryb wieczorny (zaplanowane zadanie bez inwestora: tylko jednoznaczne
  wpisy, decyzje i terminy kroków zostają z pytaniem).
- `przeglad-tygodnia`: harmonogram 14 dni, „bez odwrotu”, czekam na, zamówienia, gwarancje 60 dni.

## [1.4.4] – 2026-10-12

- `inbox`: Notion nie zapisuje daty dopisania punktu – data zdarzenia tylko z wpisu (`@today` albo data tekstem);
  „dziś/wczoraj” bez daty → pytanie z propozycją daty, nie zgadywanie. Podpowiedź w Inboxie na stronie DOM.

## [1.4.3] – 2026-10-12

- Strona DOM uproszczona: Inbox i Zadania u góry; zakładki Etap (checklista „Do zamknięcia” + bramki, plan przepustów,
  etapy budowy), Notatnik, Dziennik, Wiedza, Wykonawcy, Więcej; na dole zwinięta sekcja „🤖 Dla asystenta” (przewodnik,
  harness, ściąga „📐 Dane projektu”). Nazwy sekcji używane w procedurach bez zmian; mapa Notion i `projekt.md` zaktualizowane.

## [1.4.2] – 2026-10-12

- Strona DOM: Inbox i Zadania jako rozwijane nagłówki, reszta w zakładkach (Do zamknięcia, Notatnik, Dziennik, Wiedza,
  Wykonawcy, Projekt ze ściągą, Rzadko) – mapa Notion zaktualizowana.

## [1.4.1] – 2026-10-12

- `inbox`: Inbox to sekcja „📥 Inbox” (toggle, wolny tekst) na stronie DOM, nie baza – inwestor pisze punkt pod punktem;
  pytania asystenta jako punkt „❓ asystent (data)” pod wpisem, odpowiedź pod spodem; załatwione wpisy przenoszone do
  „Przetworzone” (ślad z linkiem), które czyści przegląd tygodnia. Baza Inbox z 1.4.0 usunięta (decyzja inwestora).
- Strona DOM: kolejność Inbox → Zadania → reszta bez zmian; sekcja „📐 Dane projektu” wróciła na poziom główny
  (była zagnieżdżona pod „Asystent AI”); podstrony Stan zero i Plan przepustów w „Strony i materiały”; prototypy układu usunięte.
- `przeglad-tygodnia`, `notion-mapa.md`, `zrodla.md`, README: zgodnie z powyższym.

## [1.4.0] – 2026-10-12

Inbox, spójność przy ręcznych zmianach w Notion, mniej miejsc z tą samą informacją.
- Nowa procedura `inbox` + baza Notion „Inbox” (DOM): luźne wpisy inwestora; asystent przetwarza je na „przerób inbox” –
  wpis niejednoznaczny albo bez źródła wraca z pytaniami (Status „Do wyjaśnienia”, pola Pytania asystenta / Odpowiedź),
  jednoznaczny trafia przez właściwą procedurę do Notatnika / Bazy wiedzy / Dziennika / TASKS / Excela („Trafiło do”).
- `budowa`, zasada 11 (dawna 11 → 12): Notion jest źródłem prawdy i inwestor edytuje go ręcznie – czytaj przed zapisem,
  nie poprawiaj ręcznych zmian bez pytania; ściąga ma jedno źródło: Notion „📐 Dane projektu” (plik w folderze = kopia).
- `przeglad-tygodnia`: liczniki Inboxu (w tym pytania czekające na inwestora) i sekcja „Spójność” – rozjazdy między
  Notatnikiem, Bazą wiedzy, checklistą „Do zamknięcia”, Dziennikiem i TASKS, proponowane w „Porządkach”.
- Notion: strona „Asystent AI – harness budowy” skrócona do ramki z wersją + skrzynka (opis procedur jest w README repo);
  opcja `inbox` w polu Procedura skrzynki; mapa Notion z Inboxem.
- `rozwoj-harnessu`: krok 7 aktualizuje tylko linię „Wersja”.

## [1.3.0] – 2026-10-11

Bez wgrywania plików na claude.ai; kolejność szukania odpowiedzi; wiedza zawsze ze źródłem.
- Przewodnik po dokumentach i mapa Notion na stronie Notion „📑 Przewodnik po dokumentach i Notion” – Claude Code
  aktualizuje ją sam (`tools/dokumenty.py` generuje `.dom/przewodnik-notion.md`, raport mówi, kiedy przepisać stronę;
  `dokumenty.py notion-ok`). Claude Code nie może zapisywać plików w wiedzy projektu na claude.ai, ale Notion claude.ai
  czyta na żywo. Paczka `_Do claude.ai/` – tylko kopia awaryjna. `CLAUDE.md`: synchronizacja na starcie sesji bez pytania.
- `budowa`: przewodnik z Notion raz na rozmowę; nowa zasada 10 – kolejność szukania odpowiedzi: materiały inwestora →
  sprawy nierozstrzygnięte (Notatnik, sprzeczności, rozmowy, dziennik, archiwum) → internet z oznaczeniem `[internet]`,
  źródłem, datą, typem autora i oceną wiarygodności (zasady 10–11 przenumerowane; odwołania w `etap`, `przeglad-tygodnia`).
- `wiedza`: każda informacja ma źródło (Źródła albo Notatnik); sekcja F – ustalenie z Notatnika → Informacja z relacją
  do wpisu; sekcja G – notatki własne i archiwum jako źródło („Notatki własne”); odpowiedź „co wiemy” podaje źródła.
- `notatka`: ustalenie z wiedzą techniczną → od razu także Informacja w Bazie wiedzy (krok 6).
- Notion: Informacje ↔ Notatnik (relacja „Notatnik” / „Wiedza”), Forma „Notatki własne” w Rozmowach i źródłach.
- **Instrukcje projektu zmienione – wklej ponownie** (`dist/claude-ai-projekt/instrukcje.md`); wiedza projektu może być pusta.

## [1.2.0] – 2026-10-11

- Nowa procedura `przygotowanie`: karta przygotowania do spotkania, rozmowy lub decyzji (cel, 3 najważniejsze rzeczy,
  co wiemy u nas, pytania z „dobrą odpowiedzią” i czerwonymi flagami, macierz decyzji przy wyborze, co zabrać,
  czego nie obiecywać, słowniczek, zapis po spotkaniu); `references/sytuacje.md` – kierownik budowy, wybór wykonawcy
  z finalistów (rozmowa finałowa, referencje), konstruktor/architekt, węzeł betoniarski, hurtownia, odbiór, urząd.
  „Kogo wybrać” przechodzi z `oferta` do `przygotowanie` (liczby nadal z `oferta`).
- Nowy `budowa/references/notion-mapa.md`: struktura Notion z perspektywy „czego szukasz” (strony, bazy, widoki, pola,
  słowniki); `tools/dokumenty.py` dołącza ją do przewodnika `00_SPIS.md`, więc jest w kontekście każdej rozmowy
  w projekcie „Dom”. `rozwoj-harnessu`: zmiana struktury Notion = aktualizacja mapy.
- Instrukcje projektu bez zmian (nie trzeba wklejać ponownie); `00_SPIS.md` – wgraj nową wersję.

## [1.1.0] – 2026-10-11

Lekki projekt „Dom” na claude.ai: przewodnik po dokumentach zamiast pełnych dokumentów w kontekście każdej rozmowy.
- `tools/dokumenty.py`: nowe pole `--zawartosc` (na jakie pytania odpowiada dokument, gdzie szukać); `00_SPIS.md` to teraz
  **przewodnik po dokumentach** – każdy dokument z opisem zawartości lub eksportem, z informacją, czy jest w wiedzy projektu,
  czy tylko na komputerze; przepisywany tylko przy zmianie treści (wcześniej codziennie lądował na liście „podmień”);
  raport startowy liczy dokumenty bez opisu zawartości.
- `dokumenty`: paczka = przewodnik + ściąga; pełne dokumenty i Excel tylko na wyraźną prośbę inwestora (decyzja inwestora);
  nowa sekcja „Prośba o dokument” – gdy brakuje treści, asystent jawnie prosi o konkretny plik (nazwa, ścieżka,
  strona/arkusz, po co) i nie odpowiada z pamięci; w Claude Code czyta plik z folderu.
- `budowa` (zasada 7), `projekt.md`, `zrodla.md`, `koszty`: to samo zachowanie; Excel na claude.ai zawsze załączany aktualny.
- `claude-ai-projekt.md`: instrukcje projektu skrócone do odnośników (zasady są w skillach, więc rzadko trzeba je wklejać
  ponownie). **Wklej instrukcje na nowo** (`dist/claude-ai-projekt/instrukcje.md`). Aktualizacja pluginu: opcja
  odświeżenia marketplace'u, jeśli jest; inaczej usuń i dodaj marketplace ponownie (opcji „Check for updates” może nie być).
- `marketplace.json`: opis pluginu zgodny z `plugin.json` (claude.ai pokazywał stary opis).

## [1.0.3] – 2026-10-10

- `rozwoj-harnessu/references/claude-ai-projekt.md`: sekcja „Wiedza projektu a kontekst” tylko opisuje działanie
  (kontekst / RAG, wskaźnik pojemności) – o zawartości paczki decyduje wyłącznie `dokumenty` (usunięta sprzeczna reguła z 1.0.2).
  Tekst instrukcji projektu bez zmian.

## [1.0.2] – 2026-10-10

claude.ai na co dzień: instrukcje projektu zamiast `START.md`, ręczna aktualizacja pluginu.
- Nowy `rozwoj-harnessu/references/claude-ai-projekt.md`: tekst instrukcji projektu „Dom” (przy każdej wiadomości skill
  `budowa` → procedura, raz na rozmowę skrzynka „Zmiany do harnessu”, dane z Notion i wiedzy projektu, bez „/”;
  gdy skille są niedostępne – powiedz to i nie zgaduj procedur), aktualizacja pluginu przez „Check for updates”,
  wiedza projektu a kontekst. **Wklej instrukcje na nowo** (`dist/claude-ai-projekt/instrukcje.md`), usuń `START.md`.
- `tools/build.py`: generuje `dist/claude-ai-projekt/instrukcje.md` z numerem wersji.
- `rozwoj-harnessu`: po wdrożeniu przypomnienie o „Check for updates” (i o ponownym wklejeniu instrukcji, gdy się zmieniły).
- README, `dostawcy.md`, `zrodla.md`: aktualizacja pluginu nie jest automatyczna (organizacja może blokować synchronizację);
  hooki pluginu działają w Cowork i Claude Code, nie w czacie; `/` tylko do wymuszenia procedury.

## [1.0.1] – 2026-10-10

Poprawki po testach na sucho procedur 1.0.0.
- `etap`: sprawy etapu obejmują też wpisy Typ „Pamiętać” niezależnie od Statusu („Ustalone”); bramka sprawdza poprzednie bramki
  i pogodę na dzień kroku.
- `dziennik`: data względna → data, sprawdzenie duplikatu wpisu z tego dnia, zasada pola „Przed zakryciem OK”.
- `zakupy`: bez pliku Excela – prośba o plik i lista tego, co zostanie policzone.
- `oferta`: „Sam czy ekipa” – przeliczenie brutto → netto i format wyniku (tabela ekipa vs sam, różnica w zł i dniach).
- `wiedza`: tryb odczytu pokazuje Status decyzji i zgłasza nakładające się tematy.
- `analiza-techniczna`: praca własna – ilości na jednostkę przy braku wymiarów, kontrole z `etap/references/odbiory.md`.

## [1.0.0] – 2026-10-10

Pierwsza stabilna wersja – baza do dalszego rozwoju. Harness obejmuje teraz także fazę wykonywania budowy (budowa mieszana: część prac sam, część ekipy).
- Nowa procedura `etap`: plan etapu (zależności sam/ekipa, blokady, ludzie, pogoda), bramki „bez odwrotu” z listą
  zdjęć przed zakryciem, odbiór z protokołem i płatnością dopiero po odbiorze; `references/odbiory.md` (co sprawdzać
  krok po kroku), `references/formalnosci.md` (urzędy, dziennik, kierownik, kto musi być obecny).
- Nowa procedura `dziennik`: wpis z dnia na budowie (kto, co, pogoda, dostawy, godziny własne, problemy, zdjęcia),
  roboty dodatkowe tylko na piśmie przed wykonaniem; schemat bazy Notion „Dziennik budowy” (`references/notion-dziennik.md`).
- Nowa procedura `zakupy`: lista zakupów na etap z kosztorysu + drobnica + zapas, zapytania i porównanie ofert hurtowni,
  terminy zamówień; `references/wyprzedzenia.md` (wyprzedzenia, czasy technologiczne, okna pogodowe).
- `oferta`: sekcje „Sam czy ekipa” i „Po wyborze – zakres do umowy”; `references/umowa.md` – lista kontrolna umowy z wykonawcą.
- `koszty`: sekcja D „Płatności, transze, kredyt” (transza tylko po protokole odbioru, roboty dodatkowe osobno).
- `analiza-techniczna`: tryb „Praca własna – jak to zrobić” (materiały, narzędzia, kroki z kontrolą, błędy, BHP).
- `budowa`: zasada 3 – 8% VAT obejmuje usługę z materiałem, porównania brutto do brutto; opis inwestora (Sam/Ekipa z Excela).
- `notatka`: „Pamiętać” ze Statusem „Ustalone” (nie zaśmieca „otwartych”), wraca w checkliście etapu.
- `przeglad-tygodnia`: poprawiona numeracja źródeł; sekcje „Budowa w tym tygodniu” i „Zamówić / zapłacić do 14 dni”.
- `rozwoj-harnessu`: po wdrożeniu aktualizacja strony przewodnika w Notion (wersja, tabela procedur).
- `dokumenty` / `tools/dokumenty.py`: foldery `Zdjęcia*` pomijane (zdjęcia nie trafiają do indeksu ani paczki).
- `wiedza`: tryb odczytu „co wiemy o…” (stan wiedzy, co obowiązuje u nas, otwarte sprzeczności, luki).
- `notatka`: przy duplikacie nie powstaje drugi wpis ani link – zostaje jedno źródło prawdy; nowe źródło dopisuje się do pola Źródło.
- `CLAUDE.md`, `rozwoj-harnessu`: jedna sesja Claude Code w repo naraz; commit tylko własnych plików.
- Notion: baza „Dziennik budowy”, opcje `etap`/`dziennik`/`zakupy` w skrzynce, pulpit DOM i strona przewodnika zaktualizowane.
- README: tabela procedur.

## [0.4.5] – 2026-10-10

- Zasada prywatności doprecyzowana (decyzja inwestora): imię i nazwisko inwestora w historii gita dozwolone;
  dane innych osób i e-maile – nigdy. Audyt całej historii publicznego repo (wszystkie obiekty): czysto.
- `CLAUDE.md`: nie przepisuj opublikowanej historii (force push zostawia stare commity po SHA), chyba że wyciekły
  dane – wtedy zatrzymaj się i zapytaj inwestora.

## [0.4.4] – 2026-10-09

- `dokumenty` / `tools/dokumenty.py`: dane osobowe w paczce dla claude.ai są dozwolone (paczka trafia tylko do prywatnego
  projektu – decyzja inwestora); kontrola PESEL/konta/kontaktów tylko informuje, raz na wersję pliku.
  Repo publiczne – bez zmian: hooki blokują dane osobowe.

## [0.4.3] – 2026-10-09

Pełna kontrola prywatności przed GitHubem (prośba inwestora).
- `.githooks/pre-commit`: oprócz plików sprawdza autora i commitera (imię z listy zakazanych, e-mail inny niż noreply).
- `.githooks/commit-msg`: wiadomość commita bez danych osobowych/projektowych.
- `.githooks/pre-push`: ostatnia kontrola każdego wysyłanego commita – metadane, wiadomość, treść zmienionych plików,
  także commitów zrobionych z `--no-verify`. Logika w `tools/build.py` (`--tozsamosc`, `--wiadomosc`, `--commity`).
- `rozwoj-harnessu`, `CLAUDE.md`, README: hooki i anonimowy autor commitów.

## [0.4.2] – 2026-10-09

- `tools/dokumenty.py`: kontrola danych wrażliwych nie przepuszcza plików, gdy brak `pypdf`/`openpyxl`
  (blokada „nie sprawdzono”, bez zapamiętania wyniku); `dokumenty`: skany oceniaj samodzielnie (skrypt czyta tylko tekst).

## [0.4.1] – 2026-10-09

Porządek w Notion przy rosnącym projekcie (prośba inwestora z Claude Code).
- `budowa`, zasada 10: na pierwszym planie bieżący etap (sekcja „Do zamknięcia przed …” na stronie DOM), sprawy
  krytyczne, terminy 14 dni i decyzje; zamknięte i odległe – drugi plan (licznik). Każdy wpis z Etapem i Priorytetem,
  aktualizacja zamiast dublowania, porządek statusami (bez usuwania), przestawienie strony DOM przy zmianie etapu.
- `przeglad-tygodnia`: nowa sekcja „Porządki” (duplikaty, braki pól, sprawy bez ruchu, stara „Nowa” wiedza,
  sprawy zakończonego etapu) – propozycje do zatwierdzenia jednym „tak”; wynik z „Na później” i „Porządki”.

## [0.4.0] – 2026-10-09

Folder budowy jako centrum dokumentów + repo publiczne bez danych osobowych
(scalone z wersją 0.4.0 przygotowaną na claude.ai).
- Nowe publiczne repo `sztalinux/dom` z czystą historią (claude.ai dodaje publiczny marketplace bez konektora GitHub).
- Nowa procedura `dokumenty`: pliki od projektantów i wykonawców trafiają do folderu budowy na komputerze;
  agent je klasyfikuje (kategoria, wersja, czy przydatne agentom), a `tools/dokumenty.py` buduje paczkę
  `_Do claude.ai/` z aktualnymi wersjami i spisem `00_SPIS.md` – do wgrania w wiedzy projektu „Dom” na claude.ai.
- Hook SessionStart w `.claude/settings.json`: przy każdym starcie Claude Code skan folderu budowy, przebudowa
  paczki i raport (nowe pliki, zmiany, co wgrać). Skrypt blokuje w paczce pliki z PESEL, numerem konta
  i kontaktami w arkuszach oraz pliki powyżej limitu claude.ai.
- Repo publiczne: usunięte dane osobowe (imię inwestora → „inwestor”, lokalizacja, numery działek, zespół);
  ściąga projektu przeniesiona do folderu budowy i paczki, `budowa/references/projekt.md` to teraz odnośnik
  (Notion / folder budowy / projekt na claude.ai); przykłady w `etapy`, `wiedza`, `notatka` uogólnione.
- `tools/build.py`: kontrola prywatności we wszystkich plikach tekstowych (telefon, e-mail, działka, kod pocztowy,
  adres, PESEL, pliki dokumentów w repo) + lista słów zakazanych poza repo (`.dom/zakazane-w-repo.txt` w folderze budowy).
- Hook `.githooks/pre-commit` blokuje commit z danymi (`git config core.hooksPath .githooks`).
- Zasada 9 w `budowa`, `AGENTS.md`, `CLAUDE.md`, `pisanie-procedur.md`: harness publiczny, przykłady na zmyślonych danych;
  `rozwoj-harnessu`: dane z wpisów skrzynki uogólniaj („Firma A”), konkret zostaje w Notion.
- `koszty`, `zrodla.md`, `dostawcy.md`, README: Excel i dokumenty w folderze budowy zamiast `dane/` w repo;
  nazwa repo `sztalinux/dom`.
- `.claude/settings.local.json` (lokalnie): wyłączona synchronizacja pluginów z claude.ai w folderze repo.

## [0.3.0] – 2026-10-09

Repo jako marketplace + skrzynka zmian w Notion.
- Repo = prywatny marketplace (`.claude-plugin/marketplace.json`), plugin w `plugins/dom-budowa/`. claude.ai (czat, telefon,
  Cowork) pobiera go z GitHuba z automatyczną synchronizacją – bez ręcznego wgrywania.
- Skrzynka „Zmiany do harnessu” w Notion: zgłoszenia z dowolnego miejsca obowiązują od razu (`budowa`, „Na starcie”),
  Claude Code wdraża je do repo na starcie każdej sesji (`CLAUDE.md`, `rozwoj-harnessu` sekcja B) i robi push.
- `.claude/settings.json`: zezwolenia na git i build; plugin z konta wyłączony w folderze repo (bez dublowania skilli).
- `koszty`: w Claude Code Excel z lokalnego katalogu poza gitem, w czacie – plik załączony.
- `przeglad-tygodnia`: przypomina o zmianach czekających na wdrożenie.

## [0.2.0] – 2026-10-09

Wiedza z filmów + Excel jako źródło prawdy.
- Nowa procedura `wiedza`: transkrypcje filmów/artykułów → Notion (Źródła, Baza wiedzy, strony tematyczne);
  klasyfikacja nowe / potwierdzenie / uzupełnienie / sprzeczność; ocena wiarygodności i konfliktu interesów;
  „Dotyczy nas” z przekazaniem działań do Notatnika; Rejestr sprzeczności jak ADR – rozstrzyga tylko inwestor.
- Nowa procedura `przeglad-tygodnia` (+ zaplanowane zadanie w poniedziałki).
- `budowa`, zasada 6: zapisy do Notion wsadowo (jak najmniej zatwierdzeń), ale nigdy kosztem jakości.
- `koszty` i `oferta`: rezygnacja z generatora i plików JSON – Excel prowadzi inwestor, asystent pracuje na
  załączonym pliku i zmienia go tylko na prośbę. Usunięto `koszty/scripts/generuj.py` i schematy JSON.
- Notion: istniejąca Baza wiedzy (Tematy + Rozmowy i źródła) rozszerzona o bazy Informacje i Rejestr sprzeczności;
  Rozmowy i źródła dostały pola Link, Typ autora, Konflikt interesów, Wiarygodność, ID (ZRD); rollupy liczą potwierdzenia i datę informacji.
- `wiedza` obsługuje też relacje z rozmów („dzwoniłem do konstruktora…”) – jeden przepływ dla filmów i rozmów.

## [0.1.0] – 2026-10-09

Pierwszy szkielet harnessu.
- Procedury: `budowa` (kontekst, zasady, mapa), `oferta`, `koszty`, `notatka`, `analiza-techniczna`, `rozwoj-harnessu`.
- Adaptery: plugin Claude, `CLAUDE.md`, `GEMINI.md`, `gemini-extension.json`, `.agents/skills`, `.claude/skills`.
- `tools/build.py`: walidacja (nazwy, opisy, wersje, odwołania, brak telefonów) + paczki `dist/`.
- `koszty/scripts/generuj.py`: generowanie Excela z JSON + przeliczenie + kontrola błędów formuł.
- Zasady pracy przeniesione z dokumentu „jak-pracujemy-z-plikami” (projekt Claude „Dom”).

## Do zrobienia

- [ ] Po ~10 filmach: przegląd jakości ekstrakcji (czy nic ważnego nie ginie, czy nie ma duplikatów) i korekta procedury `wiedza`.
- [ ] Pierwszy przegląd tygodnia uruchomiony z claude.ai (zadanie zaplanowane) – sprawdzić format i czas.
