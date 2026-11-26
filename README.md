# DocExposureStudy

Repozytorium informacyjne narzędzia badawczego **DocExposureStudy**, użytego w pracy inżynierskiej o ekspozycji informacji w metadanych publicznie dostępnych dokumentów.

*English summary below.*

## Skąd ten adres w logach serwera

Narzędzie przedstawiało się nagłówkiem User-Agent:

```
DocExposureStudy/<wersja> (+https://github.com/tomek-019/DocExposureStudy)
```

Jeśli ten identyfikator pojawił się w logach Twojego serwera, Twój serwis znalazł się w losowo dobranej próbie badania. Dokumenty pobierano w październiku 2026 r., a niewielką próbkę pobrano ponownie w listopadzie 2026 r. do sprawdzenia trafności.

## Co robiło narzędzie

- Pobierało wyłącznie pliki dostępne publicznie, bez logowania i bez omijania zabezpieczeń.
- Przed pobraniem z danego hosta sprawdzało plik `robots.txt` tym samym User-Agentem i przestrzegało jego reguł (RFC 9309). Odpowiedzi 401 i 403 przy `robots.txt` traktowało jak zakaz całości.
- Między żądaniami do jednego hosta zachowywało odstęp co najmniej 5 sekund. Na jedną instytucję wysyłało najwyżej 1500 żądań.
- Każde przekierowanie obsługiwało jako osobne żądanie, z tymi samymi kontrolami.
- Z pobranych plików odczytywało tylko metadane (np. autor, program, daty). Treści dokumentów nie analizowało ani nie przechowywało.
- Pobrane pliki usuwało po odczycie metadanych. Zostawał tylko adres URL i skrót SHA-256.
- Wartości identyfikujące osoby zamieniało na pseudonimy. Dane robocze były przechowywane wyłącznie lokalnie i nie są publikowane.
- W tekście pracy instytucje występują tylko jako kody i typy (np. „gmina”, „uczelnia”), bez nazw i adresów.

## Jak wyłączyć serwis z podobnych badań

Narzędzie respektowało reguły `robots.txt` dla swojej nazwy, np.:

```
User-agent: DocExposureStudy
Disallow: /
```

## Kontakt

Pytania i prośby można zgłaszać przez zakładkę *Issues* tego repozytorium.

---

## English summary

This repository describes the research tool **DocExposureStudy**, used in an engineering thesis on information exposure in the metadata of publicly available documents.

If the User-Agent `DocExposureStudy/<version> (+https://github.com/tomek-019/DocExposureStudy)` appears in your server logs, your website was part of a randomly selected sample. Documents were collected in October 2026; a small sample was downloaded again in November 2026 to check accuracy. The tool downloaded only publicly available files, checked and obeyed `robots.txt` (RFC 9309) with the same User-Agent, kept at least 5 seconds between requests to a single host and sent at most 1500 requests per institution. It read only file metadata, deleted the downloaded files after extraction and replaced values identifying people with pseudonyms. Working data are stored locally and are not published. Institutions are not named in the thesis.

To exclude your site, add `User-agent: DocExposureStudy` with `Disallow: /` to `robots.txt`.

Questions can be submitted via *Issues*.
