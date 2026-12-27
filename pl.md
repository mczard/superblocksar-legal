---
title: Polityka prywatności - Super Blocks AR
lang: pl
---

[English](./) · [Español](es.html)

# Polityka prywatności

**Super Blocks AR** (pakiet `com.superblocks.ar`), gra na Meta Quest 3 i Meta Quest 3S
Data wejścia w życie: 2026-12-27

## 1. Kim jesteśmy
Aplikację wydaje **Dantek Solutions Mateusz Czardybon** (twórca: Mateusz Czardybon), administrator danych, dalej „my”.
Kontakt w sprawach prywatności i wniosków o usunięcie danych: **mateusz.czardybon@gmail.com**

Polityka dotyczy aplikacji Super Blocks AR na Meta Quest, nie strony internetowej.

## 2. W skrócie
- **Aplikacja zbiera i przetwarza dane użytkownika z konta Meta** za pomocą funkcji platformy Meta Horizon **User ID** (identyfikator użytkownika) i **User Profile** (profil użytkownika) oraz **Friends** (znajomi), wyłącznie na potrzeby internetowych tabel wyników i osiągnięć. Sekcja 3 wymienia dokładnie, jakie dane są zbierane i jak są używane.
- Aplikacja przetwarza też dane skanu pokoju, śledzenia dłoni oraz pozycji głowy i kontrolerów, wyłącznie na headsecie, aby działała gra (sekcja 4).
- Bez reklam, analityki i śledzenia, bez własnych kont użytkowników i bez własnego serwera. Nie sprzedajemy ani nie udostępniamy danych użytkowników.
- **W każdej chwili możesz zażądać usunięcia swoich danych** e-mailem (sekcja 7).

## 3. Dane zbierane przez funkcje platformy Meta Horizon
Aplikacja korzysta z Meta Platform SDK i konta Meta, na które jesteś zalogowany na headsecie. Za jego pomocą aplikacja zbiera i przetwarza następujące dane użytkownika.

### 3.1 Identyfikator użytkownika (funkcja platformy USER_ID)
- **Zbierane dane:** Twój identyfikator użytkownika Meta Horizon (numeryczny identyfikator konta) oraz identyfikatory innych graczy widocznych w otwartej przez Ciebie tabeli wyników.
- **Do czego służą:**
  - do rozpoznania Cię jako tego samego gracza w kolejnych sesjach, aby Twój wynik został zapisany w tabeli wyników na Twoim koncie Meta;
  - do zapisywania i odczytywania Twoich osiągnięć na koncie Meta;
  - do znalezienia i wyróżnienia Twojego wiersza i miejsca na ekranie Wyniki.
- **Nie służą do:** reklam, analityki, profilowania ani żadnego innego celu niż tabele wyników i osiągnięcia.

### 3.2 Profil użytkownika (funkcja platformy USER_PROFILE)
- **Zbierane dane:** Twoja nazwa użytkownika Meta Horizon (nazwa wyświetlana) oraz nazwy innych graczy widocznych w otwartej przez Ciebie tabeli wyników. Funkcja daje też dostęp do zdjęcia profilowego; **aplikacja nie pobiera ani nie wyświetla zdjęć profilowych.**
- **Do czego służą:** do pokazania nazw graczy obok miejsc i wyników w tabeli na ekranie Wyniki.
- **Nie służą do:** reklam, analityki, profilowania ani żadnego innego celu niż pokazanie tabeli wyników.

### 3.3 Znajomi (funkcja platformy FRIENDS)
- **Zbierane dane:** informacja, którzy gracze w tabeli wyników są Twoimi znajomymi w Meta (ich identyfikator, nazwa użytkownika, wynik i miejsce).
- **Do czego służą:** widok „Znajomi” tabeli wyników i ikona znajomego na ekranie Wyniki.

### 3.4 Dane wysyłane przez aplikację do Meta
- **Wynik w tabeli:** po ukończonej rundzie (nie w trybie Zen) Twój wynik i nazwa tabeli, czyli tylko poziom trudności (`sb_spokojny`, `sb_normalny`, `sb_szybki`). Meta zapisuje go z Twoim identyfikatorem użytkownika, aby porównać go z wynikami innych graczy.
- **Odblokowane osiągnięcia:** nazwa osiągnięcia, gdy je zdobędziesz (np. „ukończ 50 rund na stole”); aplikacja odczytuje też, które osiągnięcia już odblokowałeś.

Nic więcej nie jest wysyłane: żadnych danych skanu pokoju, kamery, śledzenia dłoni i głowy, lokalizacji ani urządzenia.

### 3.5 Gdzie te dane się znajdują
Powyższe dane wymienia z serwerami Meta wbudowany w aplikację Meta Platform SDK. Wpisy w tabelach wyników i osiągnięcia przechowuje Meta na Twoim koncie Meta. Identyfikatory, nazwy użytkowników i dane znajomych, które otrzymuje aplikacja, są trzymane wyłącznie w pamięci headsetu, gdy ekran Wyniki jest otwarty; nie zapisujemy ich i nie kopiujemy na żaden nasz serwer ani do żadnej naszej bazy danych. Bez internetu oczekujący wynik lub osiągnięcie czeka w prywatnej kolejce na headsecie (zawiera tylko wynik, nazwę tabeli lub nazwę osiągnięcia, bez identyfikatora użytkownika) i zostaje wysłany później.

Podstawa prawna (RODO, gdy ma zastosowanie): wykonanie usługi, o którą prosisz (art. 6 ust. 1 lit. b). Możesz nie wysyłać wyniku, grając w trybie Zen, który nic nie wysyła do tabeli wyników.

## 4. Dane przetwarzane tylko na headsecie
| Dane | Do czego służą | Zapisywane | Opuszczają urządzenie |
|---|---|---|---|
| Dane skanu pokoju (sceny): stoły, podłoga, ściany, sufit | Odczytywane tylko w trybach rzeczywistości rozszerzonej, za Twoją zgodą, aby postawić planszę na powierzchni, a w trybie podłogowym, aby spadające kostki odbijały się od pokoju | Tylko wybrana przez Ciebie pozycja planszy, jako kotwica przestrzenna przechowywana przez system na headsecie | Nie |
| Śledzenie dłoni (opcjonalne) | Odczyt gestów kciuka przy sterowaniu dłońmi | Nie (tylko pamięć) | Nie |
| Pozycja głowy i kontrolerów oraz sterowanie | Działanie gry i ustawianie paneli | Nie (tylko pamięć) | Nie |
| Ustawienia, najlepsze wyniki, odblokowane skórki, postępy, pozycja planszy | Twoje preferencje i postępy | W prywatnej pamięci aplikacji na headsecie, wyłączone z kopii w chmurze i przenoszenia urządzenia, usuwane przy odinstalowaniu | Nie |

Aplikacja nie ma dostępu do obrazu z kamer (passthrough rysuje system Quest) i nie nagrywa dźwięku ani wideo.

## 5. Jak długo przechowujemy dane
- Identyfikatory, nazwy użytkowników i dane znajomych otrzymane od Meta: tylko w pamięci, gdy ekran Wyniki jest otwarty; usuwane po jego zamknięciu lub zamknięciu aplikacji.
- Wpisy w tabelach wyników i osiągnięcia: przechowuje je Meta na Twoim koncie Meta do czasu ich usunięcia (sekcja 7).
- Dane lokalne na headsecie (w tym kolejka offline): do wysłania, do odinstalowania aplikacji lub wyczyszczenia jej danych.

## 6. Udostępnianie i podmioty przetwarzające
Nie sprzedajemy ani nie udostępniamy danych użytkowników i nie korzystamy z analityki, reklam ani innych podmiotów przetwarzających. Jedynym odbiorcą jest Meta Platforms, dostawca platformy i operator tabel wyników i osiągnięć, na podstawie własnego regulaminu i polityki prywatności Meta.

## 7. Jak zażądać usunięcia danych
**Wniosek e-mailem:** wyślij e-mail na **mateusz.czardybon@gmail.com** z tematem **„Super Blocks AR - delete my data”** i swoją nazwą użytkownika Meta, abyśmy mogli znaleźć Twoje wpisy. Nie wysyłaj haseł. My:
1. potwierdzimy otrzymanie w ciągu 7 dni;
2. usuniemy wszystkie Twoje wpisy ze wszystkich tabel wyników Super Blocks AR oraz usuniemy wszystkie Twoje osiągnięcia i postępy osiągnięć Super Blocks AR, korzystając z serwerowych API Meta dla deweloperów tej aplikacji (usuwanie wpisu w tabeli wyników i usuwanie osiągnięć dla Twojego identyfikatora użytkownika);
3. potwierdzimy wykonanie w ciągu 30 dni od wniosku.
Nie mamy żadnej innej kopii Twoich danych. E-mail z wnioskiem przechowujemy tylko tak długo, jak to potrzebne do jego obsługi i odpowiedzi.

**Dane lokalne na headsecie:** odinstaluj aplikację albo wyczyść jej dane w ustawieniach aplikacji na headsecie. To usuwa ustawienia, lokalne wyniki, skórki, pozycję planszy i kolejkę offline.

**Twoje konto Meta:** możesz też zarządzać kontem Meta i danymi, które przechowuje o Tobie Meta, lub je usunąć w Centrum kont Meta (accountscenter.meta.com).

W zależności od miejsca zamieszkania (np. w UE/EOG na mocy RODO) przysługuje Ci też prawo dostępu, sprostowania, usunięcia, ograniczenia przetwarzania, sprzeciwu i przenoszenia danych oraz prawo skargi do organu ochrony danych (w Polsce: Prezes Urzędu Ochrony Danych Osobowych, UODO). Aby z nich skorzystać, napisz na powyższy adres e-mail.

## 8. Dzieci
Aplikacja jest przeznaczona dla wszystkich (PEGI 3, ESRB Everyone). Dane użytkownika opisane w sekcji 3 są przetwarzane przez konto Meta gracza i podlegają zasadom wiekowym i ustawieniom konta Meta. Jeśli jesteś rodzicem lub opiekunem i chcesz usunąć dane dziecka, skorzystaj z procedury w sekcji 7.

## 9. Bezpieczeństwo
Dane użytkownika z Meta są wymieniane przez własne połączenie Meta w Platform SDK i trzymane wyłącznie w pamięci headsetu. Lokalne dane gry zostają w prywatnej pamięci aplikacji na headsecie.

## 10. Zmiany polityki
Jeśli sposób przetwarzania danych przez aplikację się zmieni (np. nowa funkcja online), zaktualizujemy tę stronę i datę wejścia w życie przed wydaniem zmiany.

## 11. Kontakt
**Dantek Solutions Mateusz Czardybon**, e-mail: **mateusz.czardybon@gmail.com**
