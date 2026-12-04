# Polskie pytania, angielskie zasady: wielojęzyczny RAG nad podręcznikiem D&D

Projekt końcowy z Przetwarzania Języka Naturalnego (PJATK, PJN 2026/27).

## Zespół

- Damian Raczyński (s29745)
- Oskar Tarka (s30563)

## O projekcie

Gracze RPG w Polsce zadają pytania o zasady po polsku, ale otwarte, oficjalne podręczniki istnieją tylko po angielsku, są darmowe oraz istnieją bezpłatne rozszerzenia, zarówno oficjalne jak i fanowskie. Polskie materiały istnieją, ale są płatne i bardzo często niedostępne w fizycznych wersjach.
Chcemy zbudować system RAG, który odpowiada po polsku na pytania o zasady gry
na podstawie angielskiego podręcznika i wskazuje fragment źródłowy.

**Pytanie badawcze:** jak skutecznie wyszukiwać informacje, gdy pytanie jest
po polsku, a dokumenty po angielsku?

## Planowane podejście

- porównanie kilku strategii wyszukiwania (m.in. tłumaczenie zapytania
  vs wielojęzyczne modele embeddingowe),
- generowanie odpowiedzi otwartymi polskimi modelami językowymi (rodzina Bielik),
- ewaluacja na ręcznie przygotowanym zbiorze polskich pytań o zasady.

Szczegóły będziemy uzupełniać w trakcie pracy.
