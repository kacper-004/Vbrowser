# Vbrowser

Prywatna przeglądarka na Androida zbudowana na bazie **Iceraven** (fork Firefoksa / Fenix 162, silnik GeckoView). Budowana automatycznie przez GitHub Actions do pliku APK.

## Co dostajesz

- **Silnik Firefoksa** (GeckoView) - pełna przeglądarka, nie nakładka na WebView
- **Blokada reklam i śledzenia**: Enhanced Tracking Protection + **uBlock Origin** i ~250 innych dodatków do zainstalowania jednym kliknięciem (Ustawienia -> Dodatki; lista pochodzi z kolekcji Iceraven, uBlock jest pierwszy na liście)
- **Minimum śledzenia**: telemetria Glean wyłączona na stałe (nic nie jest wysyłane do Mozilli), brak raportów crash, **Nimbus działa w trybie offline** - serwer eksperymentów Mozilli odcięty, zero pobierania konfiguracji eksperymentów, domyślnie wyłączone wszystkie zgody, sponsorowane sugestie i reklamowe treści Pocket wyłączone
- **Styl Material 3 "expressive"**: kompletna fioletowa paleta `#7C4DFF` na całym UI (jasny + ciemny motyw, wszystkie powierzchnie, przyciski, dashboard ochrony, splash), zaokrąglenia expressive (karty 12dp, dialogi 32dp, dolne arkusze 16dp), własna ikona z gradientem w kolorach Firefoxa (pomarańcz->fiolet) i logo wordmark
- **Naprawiony błąd upstream**: Iceraven miał uszkodzony `dimens.xml` (zabłąkany cudzysłów, który psuje kompilację) - patch naprawia go przy okazji
- **Tweaki z Iceravena**: about:config, wyszukiwarki Startpage i Brave, strona startowa bez "Najczęściej odwiedzane", szeroka lista dodatków

## Jak działa workflow

`.github/workflows/build.yml` przy każdym pushu / kliknięciu "Run workflow":

1. Pobiera kod Iceraven (przypięty commit `c204883...` z gałęzi `iceraven`) razem z submodyłem android-components
2. Uruchamia oficjalne skrypty budowania Iceravena (Android SDK, patche A-C, wyszukiwarki)
3. Nakłada patche Vbrowser z `patches/` (nazwa, ID aplikacji, prywatność, debloat, kolory, zaokrąglenia)
4. Podmienia wszystkie teksty "Firefox"/"Iceraven" na "Vbrowser" w tłumaczeniach (aplikacji i android-components)
5. Usuwa oryginalne loga i kopiuje ikony i logo Vbrowser z `branding/`
6. Buduje 3 APK (arm64-v8a, armeabi-v7a, x86_64), podpisuje je i publikuje jako artifact (przy tagu `v*` - jako Release)

## Instalacja krok po kroku (pierwszy raz)

### Sposób A - przez stronę GitHub (najprostszy)

1. Zaloguj się na [github.com](https://github.com), kliknij **+** -> **New repository**
2. Nazwa: np. `vbrowser`, typ **Public**, bez zaznaczonego "Add a README"
3. Na ekranie "Quick setup" kliknij **uploading an existing file**
4. Przeciągnij do okna przeglądarki **całą zawartość** tego folderu: `.github`, `patches`, `branding`, `README.md`, `LICENSE`, `.gitattributes`
   (folder `.github` jest ukryty - w Eksploratorze włącz Widok -> Pokaż -> Ukryte elementy)
5. Kliknij **Commit changes**
6. Wejdź w zakładkę **Actions** i potwierdź "I understand my workflows, go ahead and enable them"
7. Kliknij workflow **Build Vbrowser (APK)** po lewej -> przycisk **Run workflow** -> **Run workflow**
8. Poczekaj na zakończenie (pierwszy build: ~30-90 min; kolejne szybsze dzięki cache)
9. Otwórz zakończony run -> sekcja **Artifacts** -> pobierz `Vbrowser-1.0-apk.zip`
10. Rozpakuj i prześlij `Vbrowser-1.0-arm64-v8a.apk` na telefon (arm64 to praktycznie wszystkie telefony z ostatnich ~10 lat), otwórz plik i zezwól na instalację z nieznanych źródeł

### Sposób B - przez gita (PowerShell)

```powershell
cd "C:\Users\Zuzia\Documents\Qoder\2026-12-24\1a322af5\vbrowser"
git init
git add .
git commit -m "Vbrowser: pierwsza wersja"
git branch -M main
git remote add origin https://github.com/TWOJ_LOGIN/vbrowser.git
git push -u origin main
```

Potem kroki 6-10 jak wyżej.

## Aktualizacja bazy (nowszy Firefox)

1. Otwórz [fork-maintainers/iceraven-browser](https://github.com/fork-maintainers/iceraven-browser) (gałąź `iceraven`) i skopiuj SHA najnowszego commita (przycisk "Copy commit SHA" przy ostatnim commicie)
2. W `.github/workflows/build.yml` podmień wartość `ref:` na nowy SHA
3. Uruchom build. Jeśli któryś patch przestanie się nakładać, log Actions pokaże dokładnie w którym miejscu (`git apply` zwróci błąd) - wtedy popraw patch albo napisz do mnie.

## Ważne uwagi (przeczytaj)

- **Klucz podpisu jest tymczasowy** - generowany świeżo przy każdym buildzie. Android nie pozwala zainstalować nowej wersji "na" starej, jeśli mają inne podpisy. Przed aktualizacją **odinstaluj poprzednią wersję Vbrowser** (zakładki i hasła zostaną - profil jest trzymany osobno... nie, profile też zostaną usunięte - zapisuj ważne rzeczy na koncie/zakładkach). Jeśli zależy Ci na płynnych aktualizacjach, wygeneruj własny keystore i dodaj go jako sekret repo - mogę pokazać jak.
- **Google Play**: nie publikuj tam tego APK. Nazwa "Firefox" należy do Mozilli, a Play wymaga stałego klucza i zgód. Vbrowser jest do własnego użytku (sideload).
- **Licencja MPL-2.0** (Mozilla): kod bazowy pochodzi z mozilla-mobile/fenix i fork-maintainers/iceraven-browser. MPL wymaga udostępniania źródeł - to repo z patchami to zapewnia.
- **Koszty**: publiczne repo = darmowe minuty GitHub Actions (bez limitu dla repo publicznych).
- **Prywatność a serwery Mozilli**: silnik pobiera wyłącznie listę wyszukiwarek przez "Remote Settings" (zwykłe żądania GET bez danych o przeglądaniu). Cała telemetria (Glean), crash reporty, atrybucja reklamowa i **eksperymenty Nimbus są wyłączone** - Nimbus nie pobiera już niczego. Sponsorowane sugestie (Firefox Suggest) i sponsorowane treści Pocket są domyślnie wyłączone.

## Struktura repo

```
vbrowser/
├── .github/workflows/build.yml   # workflow budujący APK
├── patches/
│   ├── 0001-branding.patch       # nazwa, appId org.vbrowser.vbrowser, deep linki vbrowser://
│   ├── 0002-privacy.patch        # Glean off, crash reporty off
│   ├── 0003-material3.patch      # fioletowy M3 expressive na całym UI + naprawa dimens.xml
│   └── 0004-debloat.patch        # Nimbus off, sponsorowane treści off
├── branding/                     # ikony (wszystkie gęstości) i logo wordmark
├── LICENSE                       # MPL-2.0
└── .gitattributes                # LF dla patchy (ochrona przed CRLF z Windowsa)
```

## Jak przetestować / debugować

- Wszystkie logi: zakładka **Actions** -> wybrany run -> krok (kliknij w nazwę kroku)
- Błąd `git apply` = baza Iceraven zmieniła się względem patchy (aktualizuj SHA i patche)
- Błąd w Gradle = najczęściej problem z siecią/serwerami Maven - kliknij "Re-run jobs" (buildy są powtarzalne)
- Chcesz zmienić wersję? W `build.yml` zmień `-PversionName=1.0` i nazwy plików wyjściowych w kroku podpisu

## Plan na przyszłość (pomysły)

- Stały klucz podpisu przez sekret repo (płynne aktualizacje)
- Preinstalowany uBlock Origin (trzeba dodać własny kod instalatora rozszerzeń - obecnie uBlock jest 2 kliknięcia stąd)
- Własny fioletowy motyw dla wszystkich ikon wariantów (gradienty)
- Automatyczny build co tydzień (cron) z najnowszą bazą
