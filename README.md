# Ile kosztuje mnie siłownia

Licznik, który pokazuje, ile kosztuje jedno wejście na siłownię. Wpisujesz cenę karnetu, klikasz „Byłem na siłowni”, a koszt spada. Jeden plik `index.html`, bez bibliotek.

Projekt z odcinka 4 serii „Nie rób tego sam” na kanale Pomysłowy Promptomir. Kod napisał Claude Code.

**Zobacz, jak działa:** https://koszt-silowni.vercel.app

## Jak uruchomić

1. Pobierz projekt: zielony przycisk **Code**, potem **Download ZIP**. Rozpakuj.
2. Otwórz plik `index.html` w przeglądarce. Nic nie trzeba instalować.

Cena i liczba wejść zapisują się tylko w Twojej przeglądarce. Strona nie ma serwera ani kluczy i niczego nie wysyła.

## Co podmienić na swoje

- **Przerwa między wejściami:** w pliku `index.html` znajdź `const COOLDOWN = 60000;`. To minuta w milisekundach.
- **Tytuł i napis na przycisku:** „Ile kosztuje mnie siłownia” i „Byłem na siłowni”. Każdy jest w pliku dwa razy.

Możesz też poprosić o to Claude'a: „Zmień siłownię na basen”.

## Jak wrzucić do internetu

1. Zrób kopię tego projektu na swoim koncie: przycisk **Fork**.
2. Na [vercel.com/new](https://vercel.com/new) wybierz swoją kopię i kliknij **Deploy**. Ustawień nie zmieniaj.

## Polecenia z filmu

Pierwsza wersja:

```
Zrób stronę "Ile kosztuje mnie siłownia". Jeden plik .html bez dodatkowych bibliotek. Użytkownik wpisuje cenę karnetu. Duży przycisk "Byłem na siłowni" dodaje jedno wejście. Wielkimi cyframi pokaż koszt jednego wejścia, czyli cenę karnetu podzieloną przez liczbę wejść. Liczbę wejść zapisuj w przeglądarce. Wygląd jak tablica wyników na hali sportowej. Stronę przetestuję sam.
```

Opis błędu:

```
Kliknąłem szybko dwa razy przycisk "Byłem na siłowni". Widzę dwa wejścia. Powinno być jedno. Następne wejście można dodać dopiero po minucie od poprzedniego, także po odświeżeniu strony. Zmień plik zwykłą edycją, bez skryptów. Przetestuję sam.
```

Nietrafiona zmiana, cofnięta przez `/rewind`:

```
Zrób, żeby wyglądało bardziej motywująco. Zmień plik zwykłą edycją, bez skryptów. Przetestuję sam.
```

Ostatnia zmiana:

```
Po każdym wejściu pokaż pod kosztem, o ile złotych spadła cena jednego wejścia. Reszty wyglądu nie zmieniaj. Zmień plik zwykłą edycją, bez skryptów. Przetestuję sam.
```
