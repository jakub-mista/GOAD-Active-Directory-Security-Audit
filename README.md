# Active Directory Security Audit - GOAD

## Podsumowanie projektu
Audyt bezpieczeństwa środowiska Active Directory (GOAD) przeprowadzony w styczniu 2026 roku. Testy w modelu Grey Box wykazały krytyczny poziom ryzyka dla całej infrastruktury.

## Wyniki techniczne
* **Skala:** Zidentyfikowano 19 podatności (6 Krytycznych, 8 Wysokich).
* **Zakres:** Pełna kompromitacja domen north, sevenkingdoms oraz essos.
* **Główne wektory:**
    * Ataki na ADCS.
    * Kerberoasting
    * AS-REP Roasting.
    * Delegacje
    * Lateral Movement poprzez SQL Linked Servers.
* **Hasła:** Złamano 34% haseł użytkowników w czasie 1h 31min.

## Wykorzystane narzędzia
Responder, Hashcat, BloodHound, pywhisker, NetExec, Impacket, Certipy-ad, Coercer oraz PowerUpSQL.

---
*Pełna dokumentacja techniczna znajduje się w załączonym pliku PDF.*
