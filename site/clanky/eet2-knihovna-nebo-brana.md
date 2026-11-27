---
title: Knihovna, nebo brána: jak zapojit EET 2.0 do pokladny
description: Dva způsoby, jak připojit pokladní software k EET 2.0: knihovna přímo v aplikaci, nebo samostatná brána s HTTP API. Co který znamená pro provoz, kde se může tržba ztratit a jak se rozhodnout.
date: 2026-11-27
author: Bedřich Malý
---
# Knihovna, nebo brána: jak zapojit EET 2.0 do pokladny

Pokladní software se dá k EET 2.0 připojit dvěma způsoby. Buď zprávu podepíše a odešle sám pomocí knihovny, nebo tržbu předá samostatné bráně, která podpis a odeslání udělá za něj. Fungují oba a liší se v tom, co musíte u zákazníků provozovat a kde se může tržba ztratit, když se něco pokazí.

Píšu knihovnu [EetKit](https://kazalax.github.io/eetkit/) pro .NET, takže jeden z těch přístupů je můj.

## Knihovna v aplikaci

Knihovna běží přímo v procesu pokladny. Aplikace jí předá tržbu, knihovna sestaví datovou zprávu, podepíše ji certifikátem poplatníka (WS-Security), odešle na server finanční správy, ověří podpis odpovědi a vrátí POK.

U zákazníků tak neinstalujete ani neaktualizujete žádnou další službu a mezi pokladnou a odesláním není další síťové spojení, které by mohlo vypadnout. Tržbu jde také uložit do databáze pokladny ve stejné transakci jako samotný prodej, což je důležité kvůli výpadkům (viz níže).

Nevýhoda je, že knihovna je vždy pro jeden jazyk. EetKit je jen pro .NET. Pokladna v PHP nebo v Pythonu potřebuje jinou knihovnu, nebo bránu. A samotná knihovna obvykle tržbu jen odešle: co s tržbou, která kvůli výpadku neprošla, kde ji uložit a kdy ji poslat znovu, musí vyřešit aplikace sama nebo nějaká nadstavba.

## Samostatná brána

Brána je samostatný program, typicky v Dockeru, který běží vedle pokladny nebo na serveru. Pokladna jí pošle tržbu přes HTTP, nejčastěji jako JSON, a brána udělá zbytek včetně fronty a opakování po výpadku. Příkladem je open-source [EET Gateway](https://github.com/hospodskej-cz/eet-2-0) (licence MIT), která má hotové klienty pro PHP, Python, C# a Javu a tržby si ukládá do SQLite.

Brána se hodí, když pokladny píšete v jazyce, pro který knihovna není, nebo když máte víc aplikací v různých jazycích. Certifikáty, podpis a komunikace s EET jsou na jednom místě a pokladna mluví jen jednoduchým HTTP.

Cenou je další služba. U každého zákazníka, kde brána běží, ji musíte nainstalovat, aktualizovat a hlídat, jestli běží. Mezi pokladnou a bránou je další spojení a pokladna se bráně musí prokázat API klíčem, takže je tu další věc k nastavení a zabezpečení.

## Kde se může tržba ztratit

Pokladna uloží prodej do své databáze a pak tržbu odešle, ať už sama, nebo předáním bráně. Mezi těmi dvěma kroky je krátká chvíle. Když pokladna právě v ní spadne nebo vypadne proud, prodej v databázi je, ale tržba nikam neodešla a nikdo o ní neví. Lhůta 48 hodin na dodatečné odeslání mezitím běží.

Tuhle mezeru nezavře brána ani knihovna bez fronty: brána se o tržbě dozví až ve chvíli, kdy jí ji pokladna pošle. Zavře ji až to, že pokladna uloží tržbu do své databáze ve stejné transakci jako prodej a teprve odtud ji odesílá. Buď se tak uloží obojí, nebo nic. Tomu se říká fronta (outbox) a můžete ji mít s knihovnou i s bránou, jen ji v případě brány musíte napsat na straně pokladny sami.

## Jak se rozhodnout

Pokud píšete pokladnu v .NET a běží u zákazníků, dává smysl knihovna: nic dalšího neinstalujete a tržbu uložíte ve stejné transakci jako prodej.

Pokud píšete v jiném jazyce, nebo máte jeden centrální server, přes který posílají tržby všechny vaše pokladny, dává smysl brána. Jednu službu na vlastním serveru udržujete snáz než službu u každého zákazníka.

## EetKit

EetKit je zdarma pod licencí MIT a na NuGetu jako `EetKit`. Odešle tržbu, ověří odpověď a při výpadku vrátí výsledek, podle kterého tržbu pošlete znovu. Frontu ve stejné transakci jako prodej a obnovu pokladních certifikátů obsahuje placené rozšíření [EetKit Pro](https://kazalax.github.io/eetkit/pro/). Jak má pokladna zacházet s tržbou, která neprošla, popisuje článek [Výpadek spojení v EET 2.0](https://kazalax.github.io/eetkit/clanky/eet2-vypadek-spojeni-co-s-trzbou/).
