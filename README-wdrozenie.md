# DOMEL - strona odchowu i sprzedaży drobiu

Strona wizytówka dla **DOMEL Dominik Blanda**, Spytkowice 473a, 34-745 Spytkowice
(tel. 518 178 466, 571 267 261; e-mail domel6666@interia.pl; NIP 7352895229, REGON 388157070).

Zakres: odchów i sprzedaż drobiu - przepiórki, indyki, gęsi, kaczki, brojlery, perlice, kury nioski.

Wersja: 1.8 (2026-12-15)

---

## 1. Co jest w paczce

```
index.html                       strona główna (HTML + CSS + JS + zdjęcia + fonty + favicony w jednym pliku)
og-image.jpg                     grafika do podglądu w social media (1200x630)
favicon-32.png                   favicon 32 px
favicon-192.png                  favicon 192 px (Android, PWA)
favicon-512.png                  favicon 512 px (PWA, duże DPI)
apple-touch-icon-180.png         ikona dla iOS (180 px)
polityka-prywatnosci.html        polityka prywatności + sekcja cookies (#cookies)
regulamin.html                   regulamin sprzedaży
sitemap.xml                      mapa strony dla Google (3 adresy)
robots.txt                       zezwolenie na indeksowanie + wskazanie sitemapy
README-wdrozenie.md              ten plik
logo-domel-256.png               logo (kura + wstęga DOMEL), PNG z przezroczystym tłem, 256 px
logo-domel-512.png               to samo w 512 px - social media, pieczątki, wizytówki
logo-domel-1024.png              to samo w 1024 px - druk
```

**Wszystkie pliki leżą obok siebie - nie ma żadnych podkatalogów.** Dlatego wgrywa się je jednym
przeciągnięciem, bez tworzenia folderów na GitHubie. Strona nie odwołuje się do plików logo ani faviconów
z zewnątrz (są osadzone w `index.html`) - te pliki są w paczce jako materiał źródłowy do druku i innych zastosowań.

`index.html` jest samowystarczalny: zdjęcia, fonty i favicon są w nim osadzone.
Jedyne zewnętrzne połączenie to mapa Google - i ładuje się dopiero po zgodzie na cookies.

---

## 2. Wdrożenie (GitHub Pages)

1. Utwórz repozytorium, np. `domel-strona` (może być publiczne).
2. Wgraj do katalogu głównego **wszystkie pliki z paczki** (są płasko, bez folderów): `index.html`, `og-image.jpg`, cztery favicony, `polityka-prywatnosci.html`, `regulamin.html`, `sitemap.xml`, `robots.txt` i pliki logo. Nic nie trzeba grupować w katalogi.
3. Repozytorium → **Settings → Pages** → *Source: Deploy from a branch*, branch `main`, katalog `/ (root)` → **Save**.
4. Po 1-2 minutach strona działa pod `https://<konto>.github.io/<repo>/`.
5. Domena: **Settings → Pages → Custom domain** → wpisz np. `domel.pl` → **Save**; u dostawcy domeny ustaw:
   - rekordy `A` dla `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - rekord `CNAME` dla `www`: `<konto>.github.io`
6. Po propagacji DNS zaznacz **Enforce HTTPS**.

Inny hosting (FTP, DirectAdmin, Netlify): wgraj te same pliki do katalogu publicznego - również bez podkatalogów.

---

## 3. Konfiguracja po wgraniu

### 3.1. E-mail i wysyłka formularzy - obiekt `CFG` w `<script>` na końcu `index.html`

```js
var CFG = {
  phone: "+48518178466",
  phoneLabel: "518 178 466",
  email: "domel6666@interia.pl",   // adres hodowli (potwierdzony)
  endpoint: "",       // TODO: endpoint formularza (Formspree, Basin, własny skrypt)
  mapEmbed: "https://www.google.com/maps?q=Spytkowice%20473a%2C%2034-745%20Spytkowice&output=embed&hl=pl&z=15",
  cookieKey: "domel_ck_v1",
  cookieDays: 365
};
```

- `email` - ustawiony na domel6666@interia.pl: formularz otwiera program pocztowy z gotową treścią
  (gatunek, ilość, sposób dostawy, adres, termin, wiadomość).
- `endpoint` - zalecane: formularz wyśle dane bezpośrednio (POST), bez klienta poczty.
- Gdy oba pola są puste, formularz waliduje dane, kopiuje treść do schowka i prosi o telefon - nic nie ginie po cichu.
- `mapEmbed` - można podmienić na `src` z „Udostępnij → Umieść mapę” dla własnej pinezki.

### 3.2. Domena w meta tagach i plikach

Adres `https://domel.pl/` występuje w: `canonical`, `og:url`, `og:image`, `twitter:image`, JSON-LD w `index.html`,
w `sitemap.xml` i `robots.txt`. Jeśli domena będzie inna - podmień wszystkie wystąpienia.

### 3.3. Godziny pracy

Sekcja Kontakt zawiera pole **„Godziny pracy - do potwierdzenia”**. Po ustaleniu wpisz godziny i usuń `<span class="tbc">`.

---

## 4. Co strona zawiera

1. **Hero** - zdanie o odchowie i sprzedaży drobiu, telefon i przycisk „Zapytaj o dostępność”, zdjęcie z hali z przyciemnieniem.
2. **Pasek atutów** - własna hala, nadzór weterynaryjny, terminowość, transport.
3. **Oferta** - działa jak menu z listy piskleta.pl: po lewej pionowa lista typów pogrupowana po gatunku (kury 4, gęsi 2, indyki 2, kaczki 8, perlice 1 - razem 17), po prawej widok wybranego typu: zdjęcie, nazwa, opis sprzedażowy, krótkie parametry i przycisk **„Zapytaj o dostępność”**, który ustawia typ w formularzu. Wejście w typ nie przeładowuje strony; adres zmienia się na `#typ-<nazwa>`, więc działa odnośnik do konkretnego typu i przycisk wstecz w przeglądarce. Klawiatura: Tab po liście, strzałki góra/dół, Home/End, Enter otwiera, „Wróć do listy” na telefonie. Bez JavaScriptu wszystkie opisy są widoczne pod listą, a odnośniki przewijają do wybranego typu.
4. **Dlaczego DOMEL** - 4 punkty z numeracją + zdjęcie.
5. **Transport i odbiór** - odbiór w hodowli i dowóz **do 400 km**, pas zdjęciowy.
6. **Jak zamówić** - 4 kroki + **formularz zapytania**: imię i nazwisko, telefon, **rodzaj drobiu** (17 typów, pogrupowane: kury, gęsi, indyki, kaczki, perlice), **ilość w sztukach**, **sposób dostawy**, **adres dostawy** (ulica, kod pocztowy, miejscowość - pojawia się po wybraniu transportu), preferowany termin, wiadomość, zgoda RODO.
7. **Galeria** - 12 zdjęć z hali i wybiegu, lightbox (klawiatura: strzałki, Esc).
8. **FAQ** - 10 pytań (m.in. o brojlera zagrodowego, gołoszyjkę, start kur niosek i rasy kaczek), akordeon, jedno otwarte naraz.
9. **Kontakt** - dane firmy, dwa klikalne telefony, **formularz kontaktowy** (imię, telefon, e-mail opcjonalnie, wiadomość, RODO), mapa po zgodzie.
10. **Stopka** - dane rejestrowe, linki do polityki prywatności, regulaminu, polityki cookies i ustawień cookies.

Dodatkowo: sticky nawigacja, pasek CTA na telefonie („Zadzwoń” / „Zapytaj o dostępność”), baner cookies z panelem trzech kategorii.

Strony prawne (`polityka-prywatnosci.html`, `regulamin.html`) mają spójną szatę graficzną, przycisk powrotu, spis treści, wersję do druku (`@media print`).

---

## 5. Logo

Na stronie jest **oryginalne logo hodowli** - dokładnie ten rysunek, który przekazał klient (kura z podniesionym
kciukiem, czerwone koło, żółta wstęga z napisem DOMEL), a nie uproszczona kopia ani zamiennik.

Co zrobiono z plikiem (`logo-domel-*.png` na stronie, `index.html` ma je osadzone):

- wycięte białe tło i czarne pasy z przesłanego JPEG-a - logo ma przezroczyste tło i leży czysto na kremowym,
  na zieleni i na zdjęciach, bez jasnoniebieskiej płachty z ulotki;
- odszumione, delikatnie wyostrzone i powiększone 2x (do 1892 px szerokości); źródłowy plik ma 946 px, więc to
  granica jakości, jaką da się z niego wyciągnąć;
- wersje PNG 256 / 512 / 1024 px - do social mediów, pieczątek, wizytówek i druku;
- nagłówek: logo + napis DOMEL + „hodowla drobiu” - napis na wstędze w rysunku jest mały i przy wysokości
  nagłówka (72 px) byłby nieczytelny, dlatego nazwa stoi obok znaku;
- stopka i strony prawne: logo na kremowej płytce - na ciemnej zieleni ciemnobrązowy kontur rysunku traci kontrast;
- favicony (`favicon-32.png`, `favicon-192.png`, `favicon-512.png`, `apple-touch-icon-180.png`): logo na kremowym
  kwadracie z zaokrąglonymi narożnikami;
- `og-image.jpg` (1200x630): logo na kremowej płytce w lewym górnym rogu.

Czego warto dopytać w hodowli: **plik źródłowy logo** (SVG, AI, EPS, PDF albo duży PNG bez tła). Obecny JPEG ma
946 px i przycięty czubek prawego skrzydła przy prawej krawędzi - widać to dopiero przy dużym powiększeniu, na
stronie nie rzuca się w oczy. Plik wektorowy dałby ostrzejszą faviconę 16-32 px i czyste nadruki na duże formaty.

Kolory z rysunku: czerwień `#92111B` (akcenty w CSS), żółć `#F7B324` / `#F0A32A` (wstęga, dziób, łapy), korpus
`#FBF3E1`, kontur `#2B1608`, głęboka zieleń `#16351F` jako kolor bazowy strony.

---

## 6. Zdjęcia

- Hero: kadr z dorosłymi kurami (brązowa i biała, zbliżenie głów) - zdjęcie od klienta z 2026-12-15.
- Galeria: 12 kadrów - gołoszyjki i kury, indyki białe, gąsięta, brojlery w skrzynce, gęsi białe, perliczka, indyk brązowy, mularda, kaczka dworka, kaczka ruańska, kura nioska i pisklęta kurcząt.
- Obróbka jak poprzednio: balans bieli, auto-levels, kontrast 1.04, delikatne wyostrzenie, kadry ujednolicone do 4:3 (galeria) i 21:9 (hero).
- Format WebP osadzony w `index.html` (base64) - strona działa bez katalogu `assets`.

### Zdjęcia do potwierdzenia praw
Trzy kadry wyglądają na zdjęcia z internetu, nie z hali hodowli - są na stronie, ale przed publikacją warto potwierdzić, że hodowla ma do nich prawa:
- `n2.jpg` - perliczka na trawie (galeria: „Perliczka”),
- `n3.jpg` - gęsi białe na wybiegu (galeria: „Gęsi białe”),
- `n6.jpg` - indyk brązowy (galeria: „Indyk brązowy”).

### Zdjęcia pominięte
- `n1.jpg` - zrzut ekranu z telefonu (niskiej jakości kadr piskląt, białe marginesy),
- `d5.jpg` - ma znak wodny Dreamstime, nie użyty nigdzie,
- `d1.jpg` - kaczka staropolska: słabe światło i brudne tło, nie weszła do galerii,
- `d4.jpg` - mulard albinos: niska rozdzielczość i czarne pasy letterbox.

### Zdjęcie przy typie w Ofercie
Kafle zdjęć są dopasowane do typów według listy od klienta:

| Typ | Zdjęcie |
| --- | --- |
| Kury nioski | `n0` (kura nioska na pniu) |
| Gołoszyjka (siedmiogródka) | `n8` |
| Brojler zagrodowy, Brojlery Ross 308 | `n7` (jedno zdjęcie na oba typy - do rozdzielenia, jeśli klient dośle) |
| Gęś biała kołudzka | `n3` |
| Indyk biały | `n5` |
| Indyk brązowy BBB | `n6` |
| Kaczka Pekin Maximus | `n9` (kaczątka Pekin w hali) |
| Mularda | `d0` |
| Mulard albinos | `d4` (kadr oczyszczony z czarnych pasów) |
| Kaczka staropolska | `d1` |
| Kaczka dworka | `d2` |
| Biegus indyjski | `d3` |
| Kaczka ruańska (Rouen) | `d6` |
| Perliczki brojlery | `n2` |

### Bez zdjęcia
Dwa typy nie mają kadru - w Ofercie stoją z pustym polem i podpisem „zdjęcie wkrótce”. Nie podstawiamy zdjęcia innego gatunku:
- **Gęś landes (szara)** - brak kadru,
- **Piżmówka (kaczka piżmowa)** - `d5` ma znak wodny Dreamstime, nie użyty.

### Przypisanie zdjęć kaczek do ras
Kadry `d0` (mularda), `d1` (staropolska), `d2` (dworka), `d3` (biegus), `d4` (mulard albinos) i `d6` (ruańska) są podpisane na podstawie wyglądu - to **szacunek**, wymaga potwierdzenia u hodowli.

## 7. Cookies, zgody i dokumenty prawne

**Baner cookies** (dół strony, nie blokuje treści, bez wstępnie zaznaczonych zgód):

- przyciski: „Tylko niezbędne”, „Akceptuję wszystkie”, „Ustawienia”;
- linki do polityki prywatności i regulaminu;
- panel ustawień: **Niezbędne** (zawsze aktywne, bez przełącznika), **Analityka i wydajność** (domyślnie OFF), **Marketingowe** (domyślnie OFF);
- zapis w `localStorage`: klucz `domel_ck_v1`, wersja zgody `v: 2`, data; **ważność 365 dni**; zmiana wersji wymusza ponowną zgodę;
- ponowne otwarcie panelu: link **„Ustawienia cookies”** w stopce oraz dowolny element z atrybutem `[data-ck-open]`;
- dostępność: pułapka focusu w modalu, obsługa `Esc`, `aria-live` na banerze, kontrast AA.

**Blokowanie skryptów do czasu zgody.** Skrypt wstawiony jako

```html
<script type="text/plain" data-consent="analytics">/* np. GA4 */</script>
<script type="text/plain" data-consent="marketing">/* np. Meta Pixel */</script>
```

nie wykona się, dopóki użytkownik nie zaakceptuje danej kategorii. Po zgodzie strona zamienia go na zwykły `<script>`.
Mapa Google działa na tej samej zasadzie (kategoria analityczna) - przed zgodą nie ma żadnych zewnętrznych zapytań.

**Dokumenty prawne** to osobne podstrony: `legal/polityka-prywatnosci.html` (z sekcją cookies pod `#cookies`)
i `legal/regulamin.html`. Oba zawierają oznaczenie „Dokument wzorcowy” oraz pola `[do uzupełnienia]`.
Przed publikacją trzeba je przejrzeć i uzupełnić; nie są poradą prawną.

---

## 8. Testy wykonane

- **Responsywność**: 360 px, 768 px, 1440 px - bez przewijania w poziomie.
- **Kontrast**: WCAG AA (najniższy wynik ~4,5:1 dla tekstu pomocniczego).
- **Zewnętrzne zapytania**: zero przed zgodą; po zgodzie tylko mapa Google.
- **Interakcje**: lightbox (klik, strzałki, Esc), akordeon FAQ (jedno otwarte), oferta (wejście w typ, adres `#typ-...`, wstecz, „Wróć do listy”, strzałki na liście, przycisk ustawiający typ w formularzu), walidacja obu formularzy (puste pola, telefon, kod pocztowy `34-745`, e-mail, zgoda), baner cookies (zapis, ponowne otwarcie, panel, wersja zgody), sticky nav, płynne przewijanie.
- **`prefers-reduced-motion`**: wyłącza animacje wejścia sekcji i płynne przewijanie.
- **Semantyka i a11y**: `header/nav/main/section/footer`, kolejność nagłówków, `aria-*`, skip link, pułapka focusu w modalu.
- **Waga**: `index.html` ~2,0 MB (26 zdjęć w base64 + fonty), strony prawne ~380 kB każda.
- **Druk**: strony prawne mają wersję do druku.

---

## 9. Dane do potwierdzenia

1. **Plik źródłowy logo** - wektor (SVG/AI/EPS/PDF) albo duży PNG bez tła; obecny JPEG 946 px wystarcza do strony, ale nie do dużego druku i ostrej favicony.
1a. **Prawa do zdjęć z internetu** - `n2.jpg` (perliczka), `n3.jpg` (gęsi), `n6.jpg` (indyk brązowy) wyglądają na zdjęcia spoza hali; jeśli hodowla ich nie ma, podmienimy na własne kadry, a do tego czasu można je usunąć z galerii jedną zmianą.
1b. **Przypisanie zdjęć kaczek do ras** - `d0` (mularda), `d1` (staropolska), `d2` (dworka), `d3` (biegus), `d4` (mulard albinos), `d6` (ruańska) to szacunek; jeśli kadr nie zgadza się z rasą, podmienimy podpis albo zdjęcie.
1e. **Zdjęcia brakujące** - gęś landes i piżmówka stoją z podpisem „zdjęcie wkrótce”; po dosłaniu kadrów podmienimy je w Ofercie. Przydałby się też osobny kadr brojlera zagrodowego (dziś ten sam co Ross 308).
1c. **Rasy kaczek w hali** - które z ośmiu są realnie dostępne i w jakich partiach (mularda, mulard albinos, staropolska, dworka, biegus indyjski, piżmówka, ruańska, Pekin Maximus).
1d. **Pole „rodzaj drobiu” w formularzu** - lista ma dokładnie 17 typów podanych przez klienta; nie ma w niej pozycji „kilka gatunków” ani „inny drób”, a przepiórki (osobny gatunek) są tylko w ofercie z telefonem. Jeśli klient chce, dorzucimy „inny drób / kilka gatunków” jako dodatkowe pozycje.
2. **Rasy i linie** dla poszczególnych gatunków (przepiórki, indyki, gęsi, kaczki, brojlery, perlice, kury nioski).
3. **Partie i terminy** - czy sprzedaż jest ciągła, czy sezonowa; co jest w hali w danym miesiącu.
4. **Minimalna partia** - od ilu sztuk, osobno dla każdego gatunku.
5. **Koszt transportu** - zasięg ustalony (do 400 km), do potwierdzenia cennik dowozu.
6. **Godziny odbioru i pracy** - dni i godziny.
7. **Ceny** - czy publikować na stronie, czy podawać tylko telefonicznie (dziś strona ich nie podaje).
8. **Forma płatności** - gotówka, przelew, faktura z terminem.
9. **Domena** - docelowy adres do wpisania w meta tagach, `sitemap.xml` i `robots.txt`.
10. **Dane rejestrowe** - NIP 7352895229 i REGON 388157070 z wizytówki; warto potwierdzić formę działalności (CEIDG), bo wpływa na treść stopki i regulaminu.
11. **Regulamin i polityka prywatności** - akceptacja treści wzorów, uzupełnienie pól `[do uzupełnienia]`, weryfikacja prawna (m.in. wyłączenie prawa odstąpienia dla zwierząt).
12. **Zdjęcia** - czy dosłać kadry dla przepiórek, indyków, gęsi i perlic; czy któreś z obecnych usunąć.
13. **Numer telefonu** - potwierdzenie, który numer jest główny (518 178 466 czy 571 267 261), oba są na stronie.

---

## 10. Lista zmian (v1.0)

- Nowa strona od zera, jeden plik `index.html` (bez szablonu i CMS).
- Oferta przebudowana na 7 gatunków z materiałów klienta (przepiórki, indyki, gęsi, kaczki, brojlery, perlice, kury nioski) + kafel „inny drób”, z przejściem do formularza ustawionym na wybrany gatunek.
- Logo hodowli: znak, wersja ze wstęgą, wersja pozioma, wersja na ciemne tło, favicon, PNG 512/1024.
- Paleta: kość słoniowa + głęboka zieleń jako baza, czerwień i żółć z logo jako akcent.
- Typografia: Fraunces + Inter Tight, fonty osadzone, polskie znaki sprawdzone.
- Formularz zapytania (gatunek, ilość, sposób dostawy, adres dostawy, termin) i formularz kontaktowy - walidacja po polsku, zgoda RODO.
- Galeria z lightboxem, akordeon FAQ, animacje wejścia sekcji z `prefers-reduced-motion`.
- Baner cookies z trzema kategoriami, wersjonowaniem zgody, blokowaniem skryptów i panelem ustawień.
- Osobne strony prawne: `polityka-prywatnosci.html` (z sekcją cookies) i `regulamin.html`, spójne wizualnie, z wersją do druku; wszystkie pliki w jednym katalogu, bez podfolderów.
- Meta tagi, Open Graph, Twitter Card, JSON-LD, `og-image.jpg` 1200x630, `sitemap.xml`, `robots.txt`.
- Obróbka i ujednolicenie 12 zdjęć z hali.
- Dwa telefony (518 178 466, 571 267 261) oraz e-mail domel6666@interia.pl w kontakcie i stopce; adres Spytkowice 473a.
- Transport: dowóz do 400 km od Spytkowic (hero, pasek atutów, sekcja Transport, FAQ, regulamin).
- Logo: skrzydło poprawione na czytelny gest „kciuk w górę”.
- Wersja 1.2: czerwień znaku zmieniona na głębszą `#93101A` - znak, wersje logo, favicony, og-image i akcenty w CSS.
- Wersja 1.4: dłoń przerysowana (okrągła pięść, krótki kciuk z boku).
- Wersja 1.8: Oferta przebudowana na wzorzec z listy piskleta.pl - pionowa lista 17 typów w pięciu gatunkach i widok wybranego typu (zdjęcie, opis, parametry, „Zapytaj o dostępność”), bez przeładowania strony, z adresem `#typ-...`, obsługą klawiatury i wstecz oraz wersją bez JavaScriptu; przy każdym typie zdjęcie z listy klienta, dwa typy bez zdjęcia z podpisem „zdjęcie wkrótce”; doszły kadry kaczek `d0-d4`, `d6`.
- Wersja 1.7: nowa oferta od klienta - 17 typów drobiu w pięciu grupach w sekcji Oferta (kury, gęsi, indyki, kaczki, perlice), 8 ras kaczek, formularz z pełną listą 17 typów, hero z dorosłymi kurami, galeria 12 kadrów, 4 nowe pytania FAQ, nowa karta podglądu (`og-image.jpg`) z logo. Zdjęcia do potwierdzenia praw i przypisanie ras opisane w sekcji 6.
- Wersja 1.6: użyte oryginalne logo klienta (przesłany plik) zamiast wcześniejszego rysunku - wycięte tło, wersje PNG 256/512/1024, nowe favicony i og-image, logo w nagłówku, stopce i na stronach prawnych; `logo` dodane do danych strukturalnych.
- Wersja 1.5: logo z nowej wektoryzacji (wariant wybrany przez hodowlę) - kura z kciukiem w kole z jasną obwódką, głęboka czerwień `#92111B`; nowe favicony PNG 32/192/512 i apple-touch 180, nowa wersja pozioma (znak + DOMEL + hodowla drobiu) na jasne i ciemne tło, og-image przeliczony.

---

## 11. Gdzie szukać rzeczy do zmiany

| Co | Gdzie |
| --- | --- |
| Telefon, e-mail, endpoint, mapa | `var CFG = {` na końcu `index.html` |
| Godziny pracy | sekcja Kontakt, `<dt>Godziny pracy</dt>` |
| Gatunki i opisy w ofercie | sekcja `id="oferta"`, klasa `.sp` |
| Pytania FAQ | sekcja `id="faq"` |
| Adres i dane rejestrowe | `<footer class="ftr">` |
| Domena | `<head>`, `sitemap.xml`, `robots.txt` |
| Treść polityki prywatności | `polityka-prywatnosci.html` |
| Treść regulaminu | `regulamin.html` |
| Zgody cookies | `polityka-prywatnosci.html#cookies` + skrypt w `index.html` (`CK_VERSION`) |
