
## SMF ATLAS

1. **Endpoint `version`**
   - **Opis:** Ten endpoint zwraca wersję zasobu Atlas.
   - **Metoda HTTP:** GET
   - **URL:** `/atlas/version`
   - **Odpowiedź:**
     - `version` (string): Wersja zasobu Atlas.

2. **Endpoint `integrate`**
   - **Opis:** Ten endpoint służy do integracji użytkownika z Atlasem. Oczekuje kilku parametrów i sprawdza autoryzację użytkownika oraz uprawnienia.
   - **Metoda HTTP:** POST
   - **URL:** `/atlas/integrate`
   - **Parametry:**
     - `user_id` (string): ID użytkownika do integracji.
     - `platform_integrated` (string): Nazwa platformy, z którą dokonuje się integracji.
     - `access_cars` (tablica stringów): Lista identyfikatorów samochodów, do których udzielono dostępu.
     - `atlas_password` (string): Hasło do Atlasu do celów integracji.
   - **Odpowiedź:**
     - W przypadku powodzenia zwraca odpowiedź JSON z danymi dotyczącymi integracji.

3. **Endpoint `devices`**
   - **Opis:** Ten endpoint pobiera listę urządzeń (samochodów) dla danego użytkownika.
   - **Metoda HTTP:** GET
   - **URL:** `/atlas/devices`
   - **Parametry:**
     - `username` (string, opcjonalne): Nazwa użytkownika.
     - `password` (string, opcjonalne): Hasło użytkownika.
     - `exchange` (string, opcjonalne): Nazwa giełdy.
   - **Odpowiedź:**
     - `deviceList` (tablica obiektów): Lista urządzeń z identyfikatorem urządzenia i nazwą.

4. **Endpoint `positions`**
   - **Opis:** Ten endpoint pobiera pozycje urządzeń użytkownika (samochodów) dla danego użytkownika.
   - **Metoda HTTP:** GET
   - **URL:** `/atlas/positions`
   - **Parametry:**
     - `username` (string, opcjonalne): Nazwa użytkownika.
     - `password` (string, opcjonalne): Hasło użytkownika.
     - `exchange` (string, opcjonalne): Nazwa giełdy.
   - **Odpowiedź:**
     - `positionList` (tablica obiektów): Lista pozycji urządzeń z identyfikatorem urządzenia, współrzędnymi, prędkością, kierunkiem, stanem zapłonu i znacznikiem czasu.

5. **Endpoint `integrationcars`**
   - **Opis:** Ten endpoint pobiera wybrane samochody do integracji.
   - **Metoda HTTP:** GET
   - **URL:** `/atlas/integrationcars`
   - **Parametry:**
     - `userId` (string): ID użytkownika.
     - `exchange` (string): Nazwa giełdy.
   - **Odpowiedź:**
     - Zwraca dane związane z wybranymi samochodami do integracji.

6. **Endpoint `integrationemail`**
   - **Opis:** Ten endpoint wysyła e-mail w celach integracji, zawierający treść wygenerowaną przez użytkownika.
   - **Metoda HTTP:** POST
   - **URL:** `/atlas/integrationemail`
   - **Parametry:**
     - Różne parametry dotyczące treści e-maila, takie jak `providerName`, `companyName`, `VAT`, `urlDevice`, `urlPosition`, `emailCopy`, `userEmail` i `userId`.
   - **Odpowiedź:**
     - Zwraca odpowiedź po wysłaniu e-maila.