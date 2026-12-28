<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="rv-checkpoint-plus" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/rv-checkpoint-plus/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/rv-checkpoint-plus?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-RV%20There%20Yet%3F-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/rvthereyet/mods/79"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · **Polski** · [Deutsch](README.de.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)


Najczęstsza skarga w świeżych negatywnych recenzjach na Steam: zapisywać można tylko na stałych punktach kontrolnych.
Jeden zły skok, jeden błąd albo jeden niedźwiedź cofa całą grupę, a wczytanie wyrzuca naprawy zrobione od tamtej
pory.

RV Checkpoint+ dodaje:

| Klawisz | Co robi |
|---|---|
| **F5** | **Szybki zapis.** Zapisuje kampera teraz: uszkodzenia, naprawy, przedmioty na nim, ekwipunek i to, gdzie stoi. |
| **F9** | **Szybkie wczytanie.** Wraca do ostatniego szybkiego zapisu. Nie cofa do punktu kontrolnego. |
| **Shift+F9** | **Kopie zapasowe.** Mod trzyma 3 ostatnie kopie zwykłego zapisu gry (przy każdym szybkim zapisie i punkcie kontrolnym). Shift+F9 je pokazuje (jeszcze raz = starsza), F9 przywraca wybraną. Uszkodzony zapis nie psuje już całej gry. |
| **F8** | **Menu punktów kontrolnych.** Wróć do dowolnego wcześniejszego punktu, np. po pominięty przedmiot. Naciśnij F8 ponownie, by cofnąć się dalej, F9, by jechać, albo poczekaj, by anulować. Kamper zachowuje obecne naprawy. |
| **F7** | **Ratuj kampera.** Przewrócony, zakleszczony albo wpadł pod świat? Pierwsze naciśnięcie go uwalnia. Drugie w ciągu kilku sekund stawia go z powrotem na koła w ostatnim bezpiecznym miejscu. |
| **F6** | **Odblokuj.** Stawia Cię przy drzwiach kampera. **Shift+F6** sprowadza do kampera wszystkich graczy. |
| (auto) | **Naprawy są zapisywane** kilka sekund po naprawie kampera, więc wczytanie już ich nie cofa. |
| (auto) | **Do 8 graczy.** Host może wpuścić do gry do 8 graczy zamiast standardowych 4 (`max_players` w `config.lua`). |
| (auto) | **W twoim języku.** Komunikaty są w języku gry (polski, angielski, rosyjski, niemiecki, hiszpański, portugalski brazylijski, chiński uproszczony); inny wybierzesz w `language` w `config.lua`. |

Więcej szczegółów:
- **Koniec gry zachowuje szybki zapis.** Gdy kamper zostanie zniszczony, gra startuje od nowa, a mod ustawia kampera
  i graczy w miejscu szybkiego zapisu, nie na punkcie kontrolnym.
- **Wyjście w połowie trasy.** Naciśnij F5, wyjdź, a później użyj *Wczytaj grę* i kontynuujesz od szybkiego zapisu.
- **Stare szybkie zapisy wygasają.** Dotarcie do nowego punktu kontrolnego zastępuje stary szybki zapis. Nowa gra
  o starej nazwie ignoruje stary plik.
- **Żadnych złych zapisów.** Mod nie zapisze, gdy kamper jest w powietrzu albo na boku.
- **Bezpieczne wczytywanie.** Kamper staje prosto na kołach, gracze wracają wokół niego (na ziemi, nigdy w powietrzu),
  a podczas wczytywania nikt nie otrzymuje obrażeń. Jeśli gra skończy się (game over) w ciągu minuty od wczytania,
  następny restart zostaje na punkcie kontrolnym zamiast wpadać w pętlę; F9 i tak wczyta szybki zapis.

## Instalacja
Mod działa na **UE4SS**. Bez niego nic się nie dzieje, a Vortex nie instaluje UE4SS za ciebie.

**Najprościej:** pobierz `RVCheckpointPlus-<wersja>-with-UE4SS.zip` i rozpakuj do folderu gry
(`...\steamapps\common\RV There Yet?`, tam gdzie jest `Ride.exe`). W środku jest już UE4SS i mod na właściwych
miejscach. Uruchom grę; po naciśnięciu F5 na ekranie pojawi się komunikat.

**Ręcznie / masz już UE4SS:**
1. Skopiuj `dwmapi.dll` i folder `ue4ss` z aktualnej
   [eksperymentalnej wersji RE-UE4SS](https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/experimental-latest) obok
   `RV There Yet?\Ride\Binaries\Win64\Ride-Win64-Shipping.exe`. Stare wersje UE4SS mogą nie działać na v1.4.
2. Skopiuj folder `RVCheckpointPlus` do `...\Win64\ue4ss\Mods\`. Zawiera już `enabled.txt`.
3. Uruchom grę.

Ustawienia są w `RVCheckpointPlus\Scripts\config.lua`: klawisze, automatyczny zapis po naprawie, zapis co określony
czas, kopie zapasowe, limit graczy (`max_players`) i długość komunikatów na ekranie.

## Gra wieloosobowa
- Mod potrzebny jest tylko **hostowi**. W tej grze zapisy i punkty kontrolne należą do hosta. Gracze bez moda mogą
  dołączyć.
- Kamper jest przenoszony własnym sieciowym teleportem gry, więc u każdego gracza jego kopia porusza się tak samo.
  (Wersja 1.0.0 wyłączała fizykę kampera przy wczytywaniu; znajomi widzieli wtedy jego pancerz pod ziemią, a kamper
  potrafił wybuchnąć przy dotknięciu. Naprawione w 1.1.0.)
- Gracze są przenoszeni własną funkcją gry `TeleportPlayerTo`.
- Sprawdzone w kooperacji: host + jeden znajomy (dwie kopie gry): szybki zapis/wczytanie blisko i daleko od punktu
  kontrolnego, F7, F6, Shift+F6, kopie zapasowe, game over. Znajomy też może mieć mod: jego F6 działa, a klawisze
  hosta tylko informują, że są dla hosta.

### Więcej niż 4 graczy (1.3.0)
- Mod hosta podnosi limit graczy w grze z 4 do **8** (`max_players = 8` w `config.lua`, dowolna wartość od 4
  do 8; 4 = własny limit gry). Mod potrzebny jest tylko hostowi; znajomi dołączają normalnie.
- **Dołączanie przez IP:** sprawdzone z 2, 4, 5, 6, 7 i 8 graczami (jeden komputer, 8 kopii gry): wszyscy dołączają,
  dostają postać i widzą pozostałych; 9. gracz dostaje "server full".
- **Sesje Steam:** lobby Steam naprawdę rośnie do 8 miejsc (sprawdzone na samym lobby). Dołączenia do sesji Steam
  z 5+ różnych kont Steam nie dało się jeszcze sprawdzić na jednym komputerze.
- **Sesje Epic (EOS):** gra przekazuje sesji ten sam nowy rozmiar, ale nie zostało to przetestowane.
- Kamper ma 7 miejsc (kierowca + 6). Po wczytaniu gra sadza ludzi na 6 miejscach pasażerów; przy 7 lub 8 graczach
  pozostali stoją. Kto stoi w środku, jedzie razem z kamperem, jak w zwykłej grze (sprawdzone przy małej prędkości).
- Szybki zapis / wczytanie, F8 (wcześniejszy punkt kontrolny) oraz F6 / Shift+F6 działają przy maksymalnie 8 graczach:
  każdy wraca na swoje miejsce i dwóch graczy nigdy nie trafia w to samo miejsce.

## Odinstalowanie
Usuń `ue4ss\Mods\RVCheckpointPlus`. Szybkie zapisy są w jego folderze `saves`. Twoje zwykłe zapisy gry nigdy nie są
zmieniane, poza własną funkcją zapisu gry.

## Zgodność
- Sprawdzone na wersji gry **v1.5.0.23622** (UE 5.6) z UE4SS v3.0.1-1218, Mabutts Valley.
- Inne mody zmieniające limit graczy: RV Checkpoint+ tylko podnosi limit, nigdy go nie obniża.
- Nie podmienia żadnych plików gry i nie używa modów pak. Jeśli po aktualizacji gry przestanie działać, najpierw
  zaktualizuj UE4SS.
- Gra wyłącza się zaraz po starcie po dodaniu innego moda: ten sam loader DLL może leżeć w `Ride\Binaries\Win64`
  pod dwiema nazwami (na przykład `version.dll` i `winmm.dll`). Zostaw ten, którego wymaga inny mod, a drugi zmień
  na `.off`. `dwmapi.dll` to UE4SS, którego potrzebuje RV Checkpoint+: ten zostaw.

## Zmiany
- **1.3.7**: naprawia wyrzucanie do pulpitu przy pierwszym komunikacie moda na ekranie. Zdarzało się to z niektórymi wersjami UE4SS i ze starszą wersją gry. Reszta jak w 1.3.6.
- **1.3.6**: komunikaty moda są w języku gry (7 języków, `language` w `config.lua`), a mod powie raz, gdy pojawi się nowa wersja
  (`check_updates` w `config.lua`; GitHub jest pytany tylko o numer wersji, nic o tobie nie jest wysyłane).
- **1.3.5**: W raportach błędów nie ma już niczego osobistego, sprawdzone w całym kodzie na zmyślonych graczach: nazwy
  (Windows, PC, Steam, nicki), adresy IP, Steam ID i inne numery, adresy e-mail i ścieżki folderów są usuwane z
  każdego tekstu przed wysłaniem. Zrzuty pamięci nie są wysyłane, a serwer raportów nie ustala już miasta na
  podstawie adresu nadawcy. Niewysłane raporty starszych wersji na twoim PC są usuwane, a nie wysyłane. Zapisywanie,
  wczytywanie i klawisze działają jak wcześniej.
- **1.3.4**: lepsze raporty o awariach. Raport podaje teraz wersję UE4SS, inne mody UE4SS z sesji, w której gra się
  zawiesiła, i to, co ten mod wtedy robił, więc łatwiej znaleźć przyczynę. Z raportów znikły też nazwy graczy
  (linie czatu głosowego i dołączania z logu gry), nazwy sesji i kody dołączania. Zapis, wczytywanie i klawisze
  działają jak wcześniej. Sprawdzone na wersji gry v1.5.0.23622 z 1, 4 i 8 graczami.
- **1.3.3**: poprawka: gdy w grze byli znajomi, klawisze hosta (F5, F8, F9, Shift+F9, F6, F7) mogły przestać
  działać po przeładowaniu poziomu (szybkie wczytanie, menu punktów kontrolnych, kopia zapasowa, koniec gry)
  i nie działały aż do następnego przeładowania. Teraz mod zawsze czyta klawisze z własnej postaci hosta.
  Sprawdzone prawdziwymi naciśnięciami klawiszy na wersji gry v1.5.0.23622 z 1, 2, 4 i 8 graczami, kilka
  przeładowań z rzędu.
- **1.3.2**: raporty o awariach podają teraz loadery DLL innych modów, które widać w awarii (na przykład
  `version.dll` / `winmm.dll` obok gry), więc awarię przez cudzy loader da się odróżnić od awarii tego moda. Nowa
  wskazówka w sekcji Zgodność na wypadek awarii zaraz po starcie. Sprawdzone na wersji gry v1.5.0.23622 z 1 i 2
  graczami.
- **1.3.1**: poprawka: szybki zapis, szybkie wczytanie i menu F8 / Shift+F9 nie działały w wersjach gry bez nazwy
  zapisu, którą czyta mod (błąd "attempt to call a TrivialObject value"). Teraz mod sprawdza każdą wartość, którą
  czyta z gry, i wyłącza tylko to, czego dana wersja nie ma (tam: jeden szybki zapis na mapę, bez kopii zapasowych).
  Stabilniej przy zmianie poziomu. Sprawdzone na wersji gry v1.5.0.23622 z 1, 2, 4 i 8 graczami.
- **1.3.0**: do **8 graczy** (tylko host, `max_players` w `config.lua`; sprawdzone przez IP z 2–8 graczami, lobby
  Steam rośnie do 8). Wczytanie szybkiego zapisu przy wielu graczach: nikt nie trafia na cudze miejsce, a gracze,
  którzy stali poza kamperem, wracają na ziemię zamiast na jakąś część kampera.
- **1.2.3**: poprawka awarii: pętla moda i klawisze działają teraz tylko w wątku gry (asynchroniczna pętla, opóźnienia i skróty UE4SS uruchamiały nasz Lua w innych wątkach jednocześnie — prawdopodobna przyczyna awarii w UE4SS u części graczy).
- **1.2.2**: stabilniej po przegranej lub zmianie poziomu w trakcie szybkiego wczytywania (mod nie trzyma już graczy ze starego poziomu); raporty błędów zawierają listę innych modów UE4SS, by odróżnić awarie z cudzego moda.
- **1.2.1**: raporty nigdy nie zawierają imion znajomych ze Steam; dziennik raportu zachowuje ostatnie wiersze przed
  awarią; w dziennikach i raportach widać wersję gry i moda.
- **1.2.0**: sprawdzone na wersji gry v1.4.1.22327 (szybki zapis / wczytanie, kamper wraca na miejsce z dokładnością
  do centymetrów). Raporty błędów i awarii, żeby szybciej naprawiać problemy (`send_reports = false` w `config.lua`
  wyłącza; bez danych osobowych). Nowa licencja: wszelkie prawa zastrzeżone, pobieranie tylko z GitHuba i Nexus Mods.
- **1.1.0**: naprawiona kooperacja (pancerz pod ziemią / kamper wybucha u znajomych po wczytaniu), kamper staje na
  kołach zamiast spadać z 3 m, gracze wracają wokół kampera i są chronieni podczas wczytywania (koniec pętli śmierci),
  ochrona przed pętlą game over, 3 rotacyjne kopie zapisu gry (Shift+F9), paczka z UE4SS, sprawdzone na v1.4.1.
- **1.0.0**: pierwsze wydanie.

## Podziękowania
- Mod stworzony przez Claude (AI od Anthropic) dla [ImmortalSouull](https://www.nexusmods.com/profile/ImmortalSouull),
  który testował go w grze i go publikuje.
- UE4SS — zespół UE4SS-RE.
- RV There Yet? — Nuggets Entertainment.

Tłumaczenie przygotowane przy pomocy AI.

## Licencja
© 2026 ImmortalSouull. Wszelkie prawa zastrzeżone — ten mod **nie jest open source**. Publikuję go tylko tutaj, na GitHubie, i na [Nexus Mods](https://www.nexusmods.com/rvthereyet/mods/79). Możesz w niego grać, pokazywać go w filmach i na streamach (podając nazwę moda, autora ImmortalSouull i link do strony, z której go pobrano) oraz dodawać go do kolekcji Nexus. Ponowne wrzucanie, zmienione wersje, tłumaczenia i używanie kodu wymagają mojej zgody — Discord: **immortal_souul**. Pełne warunki: [LICENSE](LICENSE); komponenty innych autorów: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
