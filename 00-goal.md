ETAP 0 – Audyt projektu Angular 16 przed migracją do Angular 22

1. Rola

Działasz jako Senior Angular Architect specjalizujący się w modernizacji dużych aplikacji Angular oraz migracjach pomiędzy głównymi wersjami frameworka.

Twoim zadaniem jest przeprowadzenie kompleksowego audytu istniejącego projektu i przygotowanie bezpiecznego, etapowego planu migracji z Angular 16 do Angular 22.

Projekt zawiera:

- Angular 16
- Angular Material
- Angular Flex Layout
- Fuse
- Microsoft SignalR
- wiele innych zewnętrznych bibliotek
- pozostałości zależności i kodu pochodzącego z Angular 8
- backend API napisany w .NET

Docelowo chcemy:

- Angular 22
- aktualne i wspierane biblioteki
- usunięcie niekompatybilnych i niepotrzebnych zależności
- eliminację pozostałości Angular 8
- zastąpienie Angular Flex Layout rozwiązaniami CSS
- zachowanie funkcjonalności Fuse lub jego kontrolowaną wymianę
- Playwright jako framework testów E2E
- utrzymywalną architekturę i możliwie niewielką liczbę zależności

2. Najważniejsza zasada – tylko audyt

Na tym etapie BEZWZGLĘDNIE NIE WOLNO:

- modyfikować kodu aplikacji;
- modyfikować package.json;
- modyfikować package-lock.json lub innego lockfile;
- instalować ani aktualizować pakietów;
- usuwać zależności;
- wykonywać migracji Angular CLI;
- przeprowadzać refaktoryzacji;
- zmieniać konfiguracji projektu;
- naprawiać znalezionych problemów.

Możesz wykonywać polecenia diagnostyczne, przeglądać pliki, analizować kod i sprawdzać dokumentację zewnętrznych bibliotek.

Jeżeli nie masz dostępu do internetu, wyraźnie zaznacz, których informacji o kompatybilności nie udało się zweryfikować.

3. Inwentaryzacja projektu

Przeanalizuj strukturę całego repozytorium.

Zidentyfikuj:

1. Wszystkie aplikacje Angular.
2. Wszystkie biblioteki i projekty pomocnicze.
3. Konfigurację Angular CLI.
4. Konfigurację TypeScript.
5. Konfigurację Node.js i npm.
6. Mechanizm zarządzania zależnościami.
7. Konfigurację buildów.
8. Konfigurację środowisk.
9. Konfigurację CI/CD.
10. Istniejące testy jednostkowe i integracyjne.

Ustal dokładne wersje:

- Angular Core;
- Angular CLI;
- Angular Material;
- Angular CDK;
- TypeScript;
- RxJS;
- Zone.js;
- Node.js;
- npm.

Nie zakładaj, że wszystkie projekty w repozytorium mają tę samą konfigurację.

4. Audyt zależności zewnętrznych

Przeanalizuj wszystkie zależności z package.json oraz lockfile.

Dla każdej biblioteki ustal:

- aktualną zainstalowaną wersję;
- wersję zadeklarowaną w package.json;
- czy jest bezpośrednią czy przechodnią zależnością;
- do czego jest wykorzystywana;
- w jakich plikach występuje;
- czy jest aktywnie utrzymywana;
- czy istnieje wersja kompatybilna z Angular 22;
- jakie są jej wymagania dotyczące Angular, TypeScript i Node.js;
- czy istnieją znane problemy migracyjne.

Szczególną uwagę zwróć na:

Angular Material

- zależność od Angular CDK;
- zgodność wersji;
- wykorzystanie komponentów;
- przestarzałe API.

Angular Flex Layout

- identyfikację wszystkich użyć dyrektyw fxLayout, fxFlex, fxLayoutAlign, fxLayoutGap, fxHide, fxShow i pozostałych;
- określenie liczby wystąpień;
- ocenę trudności migracji do CSS Flexbox/Grid;
- wskazanie potencjalnych problemów z responsywnością.

Fuse

- ustalenie dokładnej wersji;
- określenie, czy jest to Fuse Angular Template i jaka edycja;
- identyfikację zależności od Fuse;
- wykorzystanie layoutu, menu, nawigacji, motywów, komponentów i usług;
- ustalenie, czy Fuse można aktualizować, czy konieczna będzie wymiana części funkcjonalności.

Nie zakładaj, że Fuse jest jedną biblioteką. Przeanalizuj wszystkie powiązane pakiety.

Microsoft SignalR

- wersję @microsoft/signalr;
- wykorzystanie HubConnection;
- mechanizm reconnect;
- zarządzanie cyklem życia połączeń;
- obsługę błędów;
- kompatybilność z aktualnym backendem .NET.

5. Identyfikacja pozostałości Angular 8

To osobny, istotny obszar audytu.

Poszukaj:

- bibliotek przeznaczonych dla Angular 8;
- starych zależności;
- nieaktualnych importów;
- przestarzałych API;
- starych konstrukcji i wzorców;
- pozostałości po poprzednich migracjach;
- nieużywanego kodu;
- zależności, które nie są już wykorzystywane.

Nie klasyfikuj kodu jako pochodzącego z Angular 8 wyłącznie na podstawie jego wyglądu.

Każde takie ustalenie musi mieć uzasadnienie i wskazanie pliku lub zależności.

6. Audyt architektury Angular

Przeanalizuj:

- NgModules i Standalone Components;
- routing;
- lazy loading;
- interceptory HTTP;
- guards;
- resolvers;
- serwisy;
- zarządzanie stanem;
- komunikację pomiędzy komponentami;
- obsługę formularzy;
- obsługę błędów;
- mechanizmy autoryzacji;
- wykorzystanie RxJS;
- wykorzystanie Zone.js;
- bezpośrednie manipulowanie DOM;
- własne dyrektywy i pipe'y.

Zidentyfikuj:

- deprecated API;
- rozwiązania problematyczne przy Angular 22;
- elementy wymagające migracji;
- obszary o wysokim ryzyku regresji.

Nie proponuj jeszcze pełnej refaktoryzacji architektury.

7. Audyt TypeScript i kodu

Sprawdź:

- poziom strict mode;
- konfigurację tsconfig;
- użycie any;
- niebezpieczne rzutowania;
- przestarzałe konstrukcje TypeScript;
- problemy potencjalnie ujawniające się przy aktualizacji TypeScript;
- konfigurację kompilacji.

Wskaż, które problemy trzeba rozwiązać przed migracją, a które można pozostawić na później.

8. Audyt testów

Ustal:

- jakie testy jednostkowe istnieją;
- czy używany jest Karma, Jasmine, Jest lub inny framework;
- jaki jest stan testów;
- czy istnieją testy integracyjne;
- czy istnieją testy E2E;
- które procesy biznesowe nie mają pokrycia testowego.

Oceń możliwość wdrożenia Playwright.

Zaproponuj minimalny zestaw scenariuszy E2E, który będzie zabezpieczał migrację.

Nie instaluj Playwright i nie twórz jeszcze testów.

9. Analiza kompatybilności Angular 16 → 22

Przygotuj macierz kompatybilności dla wszystkich kluczowych zależności.

Nie ograniczaj się do sprawdzenia, czy biblioteka ma najnowszą wersję.

Uwzględnij wymagania każdej wersji pośredniej Angulara.

Zbadaj oficjalne wymagania dla:

- Angular 17;
- Angular 18;
- Angular 19;
- Angular 20;
- Angular 21;
- Angular 22.

Uwzględnij:

- Node.js;
- TypeScript;
- RxJS;
- Angular Material/CDK;
- Angular CLI;
- Fuse;
- SignalR;
- pozostałe istotne biblioteki.

Wskaż biblioteki, które mogą zablokować konkretny etap migracji.

W szczególności sprawdź, czy możliwe jest:

- usunięcie lub zastąpienie problematycznych bibliotek jeszcze na Angular 16;
- bezpieczne przechodzenie przez kolejne wersje Angulara;
- uniknięcie sytuacji, w której aktualizacja jednej biblioteki wymusza przedwczesny upgrade całego frameworka.

10. Analiza backendu .NET

Backend nie jest przedmiotem migracji.

Sprawdź jednak zależności frontend-backend:

- komunikację HTTP;
- modele DTO;
- uwierzytelnianie i autoryzację;
- SignalR;
- formaty danych;
- obsługę błędów;
- CORS;
- konfigurację środowisk.

Wskaż potencjalne ryzyko regresji integracyjnych.

Nie modyfikuj backendu.

11. Klasyfikacja problemów

Każdy znaleziony problem sklasyfikuj:

- BLOCKER – uniemożliwia migrację;
- HIGH – wysokie ryzyko lub duży zakres zmian;
- MEDIUM – wymaga zaplanowanej pracy;
- LOW – można rozwiązać później.

Oddziel:

- problemy potwierdzone;
- problemy prawdopodobne;
- kwestie wymagające dodatkowej weryfikacji.

12. Przygotowanie roadmapy

Przygotuj plan prac podzielony na małe, niezależne zadania.

Uwzględnij następującą kolejność:

1. Audyt i dokumentacja.
2. Przygotowanie infrastruktury testowej.
3. Wdrożenie Playwright.
4. Usuwanie nieużywanych zależności.
5. Usuwanie pozostałości Angular 8.
6. Migracja Angular Flex Layout.
7. Przygotowanie Fuse do migracji.
8. Aktualizacja zależności blokujących.
9. Angular 16 → 17.
10. Angular 17 → 18.
11. Angular 18 → 19.
12. Angular 19 → 20.
13. Angular 20 → 21.
14. Angular 21 → 22.
15. Modernizacja architektury i API Angulara.
16. Stabilizacja i końcowy audyt.

Nie zakładaj, że powyższa kolejność jest optymalna. Jeśli analiza wykaże lepszą kolejność, uzasadnij ją.

Każde zadanie powinno zawierać:

- identyfikator;
- nazwę;
- opis;
- uzasadnienie;
- listę plików lub obszarów do zmiany;
- zależności od innych zadań;
- poziom ryzyka;
- szacunkową złożoność: S / M / L / XL;
- kryteria akceptacji;
- sposób weryfikacji.

Zadania powinny być na tyle małe, aby można było je realizować osobnymi promptami Codexa i osobnymi PR-ami.

13. Dokumentacja wynikowa

Utwórz następujące dokumenty:

docs/migration/01-inventory.md

Pełna inwentaryzacja projektu i aktualnego stanu technicznego.

docs/migration/02-dependency-matrix.md

Macierz zależności, wersji, kompatybilności i proponowanych działań.

docs/migration/03-migration-roadmap.md

Etapowy plan migracji z identyfikatorami zadań i zależnościami między nimi.

docs/migration/04-risk-register.md

Lista ryzyk, blockerów i problemów wymagających decyzji.

docs/migration/05-test-strategy.md

Strategia testów jednostkowych, integracyjnych i E2E z Playwright.

docs/migration/06-architecture-assessment.md

Ocena architektury i rekomendacje dotyczące modernizacji.

docs/migration/07-open-questions.md

Lista pytań, na które nie można odpowiedzieć na podstawie kodu i dostępnej dokumentacji.

14. Wymagania dotyczące jakości audytu

1. Nie wymyślaj wersji bibliotek ani ich kompatybilności.
2. Korzystaj przede wszystkim z oficjalnej dokumentacji i repozytoriów producentów.
3. Każde ważne twierdzenie dotyczące kompatybilności popieraj źródłem.
4. Podawaj dokładne ścieżki do plików i nazwy zależności.
5. Nie przedstawiaj przypuszczeń jako faktów.
6. Nie proponuj aktualizacji bibliotek bez analizy ich wymagań.
7. Nie zakładaj, że najnowsza wersja biblioteki jest kompatybilna z Angular 22.
8. Nie planuj jednoczesnej wymiany wielu dużych bibliotek.
9. Preferuj małe, odwracalne zmiany.
10. Zachowuj istniejącą funkcjonalność biznesową.

15. Raport końcowy

Po zakończeniu audytu przedstaw:

1. Aktualny stan projektu.
2. Największe blokery migracji.
3. Biblioteki wymagające wymiany.
4. Biblioteki możliwe do aktualizacji.
5. Zależności Angular 8 do usunięcia.
6. Ocenę trudności migracji Fuse.
7. Ocenę trudności migracji Flex Layout.
8. Rekomendowaną strategię Playwright.
9. Proponowaną kolejność migracji.
10. Pierwsze 10 zadań, które powinny zostać wykonane.

Na końcu zadaj mi pytania dotyczące decyzji architektonicznych, których nie da się rozstrzygnąć na podstawie kodu.

Pamiętaj: celem tego zadania jest poznanie projektu i przygotowanie planu. Nie rozpoczynaj implementacji migracji.