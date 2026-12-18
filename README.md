# dungeons & dRAGons

**Wielojęzyczny RAG do odpowiadania na pytania o zasady gry D&D 5e**

## Zespół
- Damian Raczyński (s29745)
- Oskar Tarka (s30563)

## 1. Temat i problem

### Zastosowanie

- **Odbiorca:** polskojęzyczni gracze i mistrzowie gry (DM), zwłaszcza początkujący lub słabiej znający angielski.
- **Sytuacja użycia:** w trakcie sesji lub podczas przygotowań do niej pojawia się pytanie o konkretną zasadę. Podręczniki są obszerne, a znalezienie w nich właściwej reguły zajmuje dużo czasu. Dodatkowo oficjalny, darmowy dokument z zasadami gry, czyli SRD (*System Reference Document*), jest dostępny wyłącznie po angielsku.
- **Czynność, którą ułatwia:** szybkie znalezienie właściwej reguły i jej wyjaśnienie po polsku, ze wskazaniem fragmentu źródła, na którym opiera się odpowiedź.

### Wejście i wyjście

- **Wejście:** pytanie w języku naturalnym, po polsku.
- **Wyjście:** odpowiedź po polsku, wygenerowana na podstawie odnalezionych fragmentów anglojęzycznego SRD, wraz z odwołaniem do źródła (nazwa sekcji / fragment). Jeśli w źródłach nie ma odpowiedzi, system jasno to komunikuje zamiast zgadywać.

### Przykład

> **Wejście:** „Co się stanie, kiedy punkty życia mojej postaci spadną do 0?”
>
> **Oczekiwany wynik:** „Postać traci przytomność. Na początku każdej swojej tury wykonuje rzut obronny przed śmiercią (*Death Saving Throw*) kością k20. Wynik 10 lub więcej to sukces, poniżej 10 to porażka. Trzy sukcesy stabilizują postać, a trzy porażki oznaczają śmierć. Naturalna 20 natychmiast przywraca postaci 1 PŻ, a naturalna 1 liczy się jako dwie porażki.
> *Źródło: SRD 5.2.1, sekcja Death Saving Throws.*”

## 2. Granice projektu

### W zakresie projektu

- **Dziedzina:** asystent do zasad gry Dungeons & Dragons 5e. System odpowiada na pytania o mechaniki gry i potrafi poprowadzić gracza krok po kroku przez proces opisany w zasadach (np. jak zacząć grę czy jak stworzyć pierwszą postać).
- **Język (cross-lingual RAG):** zapytania po polsku, wyszukiwanie w anglojęzycznej bazie wiedzy, odpowiedzi po polsku. Nazwy własne i terminy systemowe D&D podawane są w oryginalnym, angielskim brzmieniu (samodzielnie lub w nawiasie obok polskiego opisu).
- **Dane:** wyłącznie dane tekstowe z oficjalnego dokumentu SRD 5.2.1, udostępnionego na otwartej licencji CC BY 4.0.
- **Kontekst rozmowy:** system pamięta przebieg bieżącej sesji czatu, co umożliwia zadawanie pytań doprecyzowujących.

### Poza zakresem projektu

- Generowanie scenariuszy i fabuły kampanii.
- Tworzenie, edycja i parsowanie kart postaci.
- Analiza obrazów, map taktycznych i innych danych nietekstowych.
- Zasady domowe (*homebrew*), materiały spoza SRD oraz systemy RPG inne niż D&D.
- Prowadzenie sesji, odgrywanie postaci niezależnych (NPC) i podejmowanie decyzji za mistrza gry.

## 3. Wstępne sprawdzenie danych

### Źródło i dostęp

- **Zbiór:** System Reference Document 5.2.1 (SRD 5.2.1), Wizards of the Coast.
- **Link:** https://www.dndbeyond.com/srd
- **Licencja:** Creative Commons Attribution 4.0 (CC BY 4.0). Pozwala na legalne wykorzystanie i przetwarzanie tekstu pod warunkiem podania atrybucji (patrz niżej). Pozostałe podręczniki D&D są płatne i chronione prawem autorskim, dlatego nie są wykorzystywane w projekcie.

### Charakterystyka danych

- **Język:** angielski.
- **Format i rozmiar:** PDF, ok. 364 strony.
- **Zawartość:** podstawowe zasady gry oraz wybór klas, zaklęć, przedmiotów i potworów. SRD obejmuje tylko część materiału z podręczników, dlatego system musi informować o braku odpowiedzi w źródłach.
- **Sprawdzone fragmenty:** Death Saving Throws, stan Grappled, zaklęcie Fireball. Tekst jest kompletny i czytelny, a tabele wymagają starannej ekstrakcji z PDF-a.
- **Etykiety:** korpus nie wymaga etykietowania. Tekst SRD jest dzielony na fragmenty i indeksowany, a odpowiedź generowana na podstawie fragmentów odnalezionych dla danego pytania. Etykiety będą potrzebne wyłącznie do ewaluacji: przygotujemy własny zestaw pytań po polsku z oczekiwaną odpowiedzią i sekcją źródłową (częściowo na podstawie oficjalnego FAQ *Sage Advice Compendium*, wykorzystywanego jedynie jako punkt odniesienia).

### Ryzyko i plan awaryjny

- **Dostęp:** pewny, ponieważ dokument jest oficjalny, darmowy i na nieodwołalnej licencji.
- **Ryzyko:** trudności z czystą ekstrakcją tekstu i tabel z PDF-a.
- **Plan awaryjny:** gotowe konwersje SRD 5.2.1 do formatu Markdown/JSON przygotowane przez społeczność, na tej samej licencji. W ostateczności SRD 5.1 (edycja 2014, również CC BY 4.0) jako *zamiennik* korpusu, bez mieszania obu edycji.
