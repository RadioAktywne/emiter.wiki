# How to Emiter

Niniejsza wiki stanowi opis instalacji, obsługi, działania i administracji systemem Emiter. 

## Czym jest Emiter

Emiter jest **systemem emisyjnym**, czyli systemem mającym za zadanie granie muzyki (i nie tylko) na antenę radia intenetowego w sposób zautomatyzowany.

## O emiterze

Emiter składa się z kilku systemów zintegrowanych ze sobą:
* **Liquidsoap** -  to bardzo mocno konfigurowalny (łącznie z własnym językiem do skryptów) serwer streamowania multimediów. Istotą działania jest skrypt w pliku .liq, który określa źródła (banki katalogów), z którego tworzone są automatycznie playlist, źródła zewnętrzne np. ze studia, przełączanie się między źródłami, nagrywanie do plików, outputy na icecasta itd. Umożliwia również integrację z innymi usługami przez *socket file* (np. przez użycie socata) oraz telnet.

* **Skrypty w Pythonie** - Realizujące automatykę tj. obsługę ramówki, wyszukiwanie plików, odtwarzanie puszek/powtórek, nagrywanie do plików, zarządzanie plikami, generowanie playlist. W emiterze wszystkie operacje niezwiązane bezpośrednio z odtwarzaniem audio i kolejkowaniem utworów robi Python. Z liquidsoapem skrypty komunikują się przez socat.

* **Cron** - narzędzie do wywoływania konkretnych komend w konkretnych dniach godzinach i minutach - odpowiada za cykliczne wywoływanie ww. skryptów w Pythonie, które to wywołane o konkretnej godzinie wpływają na kolejki odtworzeń (dodawanie utworów, skipowanie itd.) kształtują to, gra na antenie.

* **API** - prosty serwer API udostępnia na bieżąco informację o granym utworze. Pozwala to na integrację z innymi systemami.

## Instalacja

Instrukcja instalacji dostępna na stronie [Instalacja](instalacja)

## Działanie systemu

System działa na zasadzie priorytetowego odtwarzania streamu lub muzyki wg następujących reguł:
* Jeśli jest stream na żywo ze studia, to jest on emitowany na antenę. Jeśli transmisja jest audycją, zostaje nagrana i przeniesiona do katalogu audycji. Do emisji ze studia służy program *emiter-client*.
* Jeśli o danej godzinie (wg ramówki) rozpoczyna się audycja  i została załadowana puszka, zostaje odtworzona.
* Jeśli o danej godzinie (wg ramówki) rozpoczyna się powtórka audycji i jest takowa (czy to powtórka audycji na żywo, czy wcześniej odtworzonej puszki), zostaje odtworzona
* Jeśli nie grają żadne puszki/powtórki/audycja, odtwarzana jest automatycznie muzyka, przepleciona jinglami. Od godziny 6 do 22 muzyka z playlisty dziennej, zaś poza tymi godzinami z playlisty nocnej.

### Ramówka

Ramówka pobierana jest z zewnętrznego API. 

tbd.

### Przejścia między utworami i transmisjami

Emiter automatycznie generuje przejścia w taki sposób, że:
* Jeśli rozpoczyna się emisja na żywo, to grany utwór jest ściszany łagodnie (fade-out) i rozpoczyna się emisja na żywo.
* Jęśli kończy się emisja na żywo, to grany jest nowy utwór z playlisty lub puszka/powtórka, jeśli została załadowana w godzinie emisji.
* Jeśli poprzedni utwór kończy się głośno a następny zaczyna się głośno, to odtwarza je sekwencyjnie (jeden po drugim).
* W każdym innym przypadku emiter miksuje ostatnie 2 sekundy utworu poprzedniego z następnym utworem.

### Odtwarzanie powtórek i puszek

Emiter stara się zarządzać odtwarzaniem audycji "nie na żywo" (czyli puszek i powtórek) w taki sposób, by możliwie nie przerywać utworów przed ich końcem, przy jednoczesnym zachowaniu punktualności. Algorytm jest następujący:
* Na minutę przed planowanym rozpoczęciem audycja jest dodawana do kolejki. Oznacza to, że zostanie odtworzona po aktualnie granym tracku
* Jeśli minutę po planowanym rozpoczęciu utwór się jeszcze nie skończył, to jest skipowany.

Oznacza to, że jeśli początek audycji jest zaplanowany na godzinę 21:00, a przed audycją gra playlista to audycja rozpocznie się między 20:59 a 21:01, nie licząc opóźnień streamu.

### Zarządzanie plikami

Podstawowym obiektem w logice emitera jest **audycja**. Ponieważ emiter pracuje w systemie tygodniowym, to audycję można zaplanować na dowolną ilość slotów, które można przypisać do dnia tygodnia i godziny oraz określić długość audycji. Dodatkowo każda audycja może mieć dowolną liczbę powtórek w tygodniu. Każda audycja może mieć emisję ze studia (na żywo) lub z pliku (puszki), jeśli takowy załadowano. Niezależnie od sposobu emisji, może zostać zagrana ponownie w godzinie powtórki audycji. Domyślnie w ramach powtórki odtwarzana jest ostatnia audycja.

Każda z audycji ma przypisany **katalog audycji**. Katalogi te zebrane są w jednym nad-katalogu, określonym w pliku konfiguracjnym. Katalogi audycji dla nowych audycji emiter tworzy automatycznie. Katalogi te można udostępnić potem za pomocą innej usługi (np. Nextcloud).

#### Co znajduje się w katalogu audycji
Znajdują się tam 3 pod-katalogi:
* **puszka** - tu wrzucamy puszkę
* **powtórka** - tu przechowywana jest **powtórka ostatniej audycji** (jeśli się odbyła)
* **archiwum** - tu trafiają archiwalne audycje

#### Automatyczne przeniesienie plików

Na 10 minut przed początkiem audycji emiter
* Przerzuca plik z katalogu **powtorka** (gdzie rezyduje nagranie z ostatniej audycji) do katalogu **archiwum**
* Jeśli w katalogu **puszka** jest plik audio, kopuje go do **powtorka**

Na minutę przed audycją:
* Jeśli jest załadowany plik audio do katalogu **puszka**, zostaje wrzucony do kolejki (zostanie odtworzony po granym utworze).

Na 5 minut po audycji:
* Jeśli była audycja na żywo, to emiter przenosi ją do katalogu **powtorka**. Ponieważ musi on przekonwertować nagrania do jednego pliku, proces może trwać kilka minut.

Na 10 minut po audycji:
Po audycji skrypt emiter.py remove_playout usuwa puszkę z katalogu **puszka**.

Na minutę przed powtórką:
* Jeśli jest załadowany plik audio do katalogu **powtorka**, zostaje wrzucony do kolejki (zostanie odtworzony po granym utworze).

### Muzyka poza audycjami

Poza audycjami odtwazana jest muzyka z bazy muzycznej. A w zasadzie z dwóch:
* od 6:00 do 22:00 z playlisty *muzyka_dzien*.
* od 22:00 do 6:00 z playlisty *muzyka_noc*.

**Playlista jest generowana automatycznie i losowo**. Generator działa w taki sposób, że:
* Co kilka utworów (1-3 w dzień, 2-5 w nocy) wrzucany jest jingiel albo sygnatura,
* Utwory dobierane są na podstawie ostatnio granych w taki sposób, by nie powtarzali się artyści (co 50 utworów), albumy (co 100) i same tracki (co 200).

Tracki są brane z katalogów na to przeznaczonych, zdefiniowanych w pliku konfiguracyjnym.

### Szpieg
Emiter przechowuje nagranie **całego programu** (włącznie z muzyką graną poza audycjami). Achiwizacja odbywa się w postaci godzinnych bloków wrzucanych do odpowiedniego katalogu (definiowanego w konfiguracji). Emiter automatycznie usuwa stare pliki tak, by był dostęp do ostatnich x dni emisji. Liczbę tych dni ustawia się w pliku konfiguracyjnym (domyślnie 21 dni).

