# Gdzie uciekają moje pieniądze? — strona sprzedażowa

Responsywny landing page w czystym HTML/CSS/JS dla e-booka „Gdzie uciekają moje pieniądze? | 30-dniowy system”.

## Uruchomienie lokalne
Otwórz `index.html` w przeglądarce. Nie wymaga instalowania zależności ani procesu budowania.

## Publikacja na Netlify
Repozytorium jest przygotowane jako statyczna strona:
- Build command: pozostaw puste
- Publish directory: `.`

Plik `netlify.toml` zawiera te ustawienia.

## Przed uruchomieniem sprzedaży
1. W `index.html` znajdź `const CHECKOUT_URL = "";`.
2. Wklej tam prawdziwy adres koszyka/checkoutu z Naffy, Easycart lub innej platformy.
3. Uzupełnij cenę w sekcji oferty.
4. Uzupełnij dane sprzedawcy, kontakt, regulamin, politykę prywatności i informacje konsumenckie w stopce.
5. Skonfiguruj automatyczne, bezpieczne dostarczanie PDF w platformie sprzedażowej. Pełny plik nie może być umieszczony w publicznym repozytorium.

## Ważne
- Przycisk zakupu działa demonstracyjnie do czasu ustawienia `CHECKOUT_URL`; nie pobiera płatności.
- Nie dodano fikcyjnych opinii ani niepotwierdzonych wyników.
- Cena nie została ustalona.
- Podgląd arkusza na stronie jest ilustracją demonstracyjną, a nie pełnym plikiem produktu.
- Projekt używa wbudowanych SVG i nie wymaga zewnętrznych bibliotek.
