BLUSH • RÓŻOWY DZIENNIK KALORII Z AI
=====================================

Co działa
---------
- rozpoznawanie dania ze zdjęcia darmowym modelem Food-101 (Transformers.js),
  lokalnie w przeglądarce telefonu, bez płatnego API i abonamentu;
- 5 propozycji AI do wyboru i ręczne poprawianie wyniku;
- baza 101 dań Food-101 + dodatkowe polskie produkty;
- gramatura oraz przeliczanie kcal, białka, węglowodanów i tłuszczu;
- dziennik z nawigacją po dniach, edycją i usuwaniem posiłków;
- historia z wykresem 7 / 30 dni;
- kalkulator PPM/CPM i opcjonalny własny cel;
- kopia zapasowa danych w pliku JSON;
- zapisywanie posiłków lokalnie na telefonie.

Ważne o AI
----------
Przy pierwszym rozpoznawaniu aplikacja pobiera model o rozmiarze ok. 93 MB,
najlepiej przez Wi-Fi. Potem przeglądarka zwykle przechowuje go w pamięci
podręcznej. Zdjęcie jest analizowane na telefonie.

AI rozpoznaje rodzaj dania, ale nie zna dokładnej gramatury, ilości sosu,
tłuszczu ani wszystkich składników. Wynik kalorii jest szacunkiem — zawsze
sprawdź nazwę i gramaturę przed zapisaniem.

Jak zainstalować na Androidzie
------------------------------
PWA trzeba otworzyć z adresu HTTPS, żeby Chrome pozwolił ją zainstalować
jak aplikację. Sam plik ZIP na telefonie nie wystarczy.

Najprostszy darmowy sposób:
1. Rozpakuj ZIP na komputerze.
2. Wejdź na https://app.netlify.com/drop (darmowe konto) albo użyj
   GitHub Pages / innego darmowego hostingu statycznego.
3. Wrzuć cały folder z plikami aplikacji (index.html, manifest.json, sw.js
   i ikony) — nie sam ZIP, jeśli hosting nie rozpakowuje archiwów.
4. Otwórz otrzymany adres HTTPS w Chrome na Androidzie.
5. Menu Chrome (trzy kropki) -> „Zainstaluj aplikację” albo
   „Dodaj do ekranu głównego”.
6. Otwórz aplikację z ekranu głównego, dodaj zdjęcie posiłku i kliknij
   „Rozpoznaj posiłek ze zdjęcia”. Pierwsze pobranie modelu może potrwać.

Dane
----
Posiłki i ustawienia zapisują się tylko w przeglądarce na tym telefonie
i pod tym adresem strony. Jeśli zmienisz hosting/adres, dane nie przeniosą się
same — użyj w Profilu opcji „Pobierz kopię zapasową”, a potem wczytaj ją
w nowej lokalizacji.

Model i licencje
----------------
- Transformers.js: https://huggingface.co/docs/transformers.js
- Model: onnx-community/swin-finetuned-food101-ONNX (Apache-2.0)
  https://huggingface.co/onnx-community/swin-finetuned-food101-ONNX
