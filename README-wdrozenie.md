# DOMEL - strona odchowu i sprzedaży drobiu

Strona wizytówka dla **DOMEL Dominik Blanda**, Spytkowice 473a, 34-745 Spytkowice
(tel. 518 178 466, 571 267 261; e-mail domel6666@interia.pl; NIP 7352895229, REGON 388157070).

Zakres: odchów i sprzedaż drobiu - przepiórki, indyki, gęsi, kaczki, brojlery, perlice, kury nioski.

Wersja: 1.5 (2026-12-14)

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
logo-domel-znak.svg              znak (kura w kole) - favicon/awatary, źródło wektorowe
logo-domel-znak-na-ciemnym.svg   to samo, do ciemnych teł (znak ma jasną obwódkę)
logo-domel-znak-wstega.svg       znak + żółta wstęga DOMEL (napis jako ścieżki)
logo-domel-poziome.svg           wersja pozioma: znak + DOMEL + "hodowla drobiu"
logo-domel-poziome-ciemne.svg    wersja pozioma na ciemne tło
logo-domel-znak-512.png          znak PNG 512
logo-domel-znak-wstega-512.png   znak ze wstęgą PNG 512
logo-domel-znak-na-ciemnym-512.png  znak na ciemne tło PNG 512
logo-domel-poziome-1024.png      wersja pozioma PNG 1024
logo-domel-poziome-ciemne-1024.png  wersja pozioma na ciemne tło PNG 1024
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
3. **Oferta** - 8 kafli: przepiórki, indyki, gęsi, kaczki, brojlery, perlice, kury nioski + „inny drób”. Klik w kafelek przenosi do formularza i ustawia gatunek.
4. **Dlaczego DOMEL** - 4 punkty z numeracją + zdjęcie.
5. **Transport i odbiór** - odbiór w hodowli i dowóz **do 400 km**, pas zdjęciowy.
6. **Jak zamówić** - 4 kroki + **formularz zapytania**: imię i nazwisko, telefon, **gatunek drobiu** (7 gatunków + kilka/inny), **ilość w sztukach**, **sposób dostawy**, **adres dostawy** (ulica, kod pocztowy, miejscowość - pojawia się po wybraniu transportu), preferowany termin, wiadomość, zgoda RODO.
7. **Galeria** - 8 zdjęć z hali, lightbox (klawiatura: strzałki, Esc).
8. **FAQ** - 6 pytań, akordeon, jedno otwarte naraz.
9. **Kontakt** - dane firmy, dwa klikalne telefony, **formularz kontaktowy** (imię, telefon, e-mail opcjonalnie, wiadomość, RODO), mapa po zgodzie.
10. **Stopka** - dane rejestrowe, linki do polityki prywatności, regulaminu, polityki cookies i ustawień cookies.

Dodatkowo: sticky nawigacja, pasek CTA na telefonie („Zadzwoń” / „Zapytaj o dostępność”), baner cookies z panelem trzech kategorii.

Strony prawne (`polityka-prywatnosci.html`, `regulamin.html`) mają spójną szatę graficzną, przycisk powrotu, spis treści, wersję do druku (`@media print`).

---

## 5. Logo

Oryginalny znak (kreskówkowa kura w czerwonym kole + żółta wstęga DOMEL) odtworzony jako czysty wektor SVG:

- **wersja kwadratowa** - czytelna przy 32 px, używana jako favicon (osadzone PNG 32/192/512 oraz apple-touch 180);
- **wersja ze wstęgą** - znak + żółta wstęga DOMEL (napis jako ścieżki) do druku i dużych zastosowań;
- **wersja pozioma** - znak + napis DOMEL (Archivo Black) + „hodowla drobiu” - nagłówek i stopka;
- **wersja na ciemne tło** - ta sama grafika z jasną obwódką (plik `logo-domel-znak-na-ciemnym.svg` jest identyczny ze znakiem, bo znak ma jasną obwódkę w rysunku).

Kolory: czerwień `#92111B`, żółć `#F7B324` / `#F0A32A` (dziób i łapy), korpus `#FBF3E1`, kontur `#2B1608`.
Na stronie nie ma jasnoniebieskiego tła z oryginalnych zdjęć - logo jest wektorem, a dwa zdjęcia z wklejonym logiem nie zostały użyte.

Uwaga: w materiale od klienta (ulotka) logo ma czerwoną plamę za kurą i węższą wstęgę - na stronie użyta jest wersja
z czerwonym kołem, zgodna z plakatem i zdjęciami z hali. Skrzydło ma wyraźny gest „kciuk w górę” (poprawione na prośbę z 14.12).

---

## 6. Zdjęcia

- Wykorzystano zdjęcia z hali przekazane przez hodowlę (pisklęta kurcząt, kacząt, kury).
- Obróbka: balans bieli, jaśniejsze światła, delikatny kontrast, wyostrzenie.
- Kadry ujednolicone: galeria 4:3, hero 21:9, pas transportu 3:1, zdjęcie w sekcji „Dlaczego” 4:3.
- Brak ludzi, brak zdjęć stockowych. Zdjęcia z wklejonym logotypem na jasnoniebieskim tle nie zostały użyte.
- Format WebP osadzony w `index.html` (base64) - strona działa bez katalogu `assets`.

Zdjęć nie mamy dla przepiórek, indyków, gęsi i perlic - dlatego oferta jest typograficzna (kafle), bez zdjęć gatunków.
Po dosłaniu zdjęć można je dodać do kafli i galerii.

---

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
- **Interakcje**: lightbox (klik, strzałki, Esc), akordeon FAQ (jedno otwarte), klik w kafelek gatunku → formularz z ustawionym gatunkiem, walidacja obu formularzy (puste pola, telefon, kod pocztowy `34-745`, e-mail, zgoda), baner cookies (zapis, ponowne otwarcie, panel, wersja zgody), sticky nav, płynne przewijanie.
- **`prefers-reduced-motion`**: wyłącza animacje wejścia sekcji i płynne przewijanie.
- **Semantyka i a11y**: `header/nav/main/section/footer`, kolejność nagłówków, `aria-*`, skip link, pułapka focusu w modalu.
- **Waga**: `index.html` ~1,4 MB (głównie zdjęcia w base64), strony prawne ~375 kB każda (fonty).
- **Druk**: strony prawne mają wersję do druku.

---

## 9. Dane do potwierdzenia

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
- Odtworzone logo w wektorze: znak, wersja ze wstęgą, wersja pozioma, wersja na ciemne tło, favicon, PNG 512/1024.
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
