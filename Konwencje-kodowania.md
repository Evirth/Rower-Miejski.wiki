# Ogólne
* Nie używać magicznych liczb - zamiast tego używać stałych lub enumeratorów
* Nie używać magicznych stringów - zamiast tego używać stałych lub resource'ów
* Oddzielać pustą linią logiczne partie kodu dla lepszej widoczności
* Nadużywać nawiasów (), gdy ma to poprawić czytelność kodu (np. kolejność wykonywania operacji)
* Zawsze używać `if-else` z klamrami {}
* Stosować `try-catch`!

# C#
* Klamry stawiać w nowych liniach - **nie** w ten sposób `public int BestMethodEvaa(int parameter, string someName) {`
* Nie nadużywać typu `var` - jak już stosować to tylko dla oczywistych typów
* ReSharper zawsze spoko - jednak nie traktować go jako wyrocznię
* Nie instalować nowych nuggetów bez uzgodnienia tego z przynajmniej częściom zespołu
* Ctrl + K, D - Visual Studio automatycznie poprawi formatowanie kodu
  ### PascalCase
  * Właściwości
  * Klasy
  * Interfejsy wraz z literką `I` na początku (np. `interface IFilesManagmentService`)
  * Enumy i ich wartości
  * Stałe
  * Metody
  ### camelCase
  * Parametry metod
  * Zmienne lokalne
  * Pola prywatne wraz z podreśleniem na początku (np. `private int _myPrivateValue`)

# Java
* Tu z kolei głównie używa się **camelCase**
* Interfejsy bez `I` na początku (np. `interface FilesManagmentService`)
* Klamry stawiać w tych samych liniach, jak podpowiada Android Studio - **tak**, w ten sposób `public int bestMethodEvaa(int parameter, string someName) {`
* Stałe z wielkich liter oddzielane podkreśleniem (np. `static final int MIN_WIDTH = 4;`)
  ### PascalCase
  * Interfejsy
  * Klasy

# Linki z przykładami
* W razie wątpliwości pytać śmiało pytać innych
* Konwencje kodowania (https://docs.microsoft.com/en-us/dotnet/articles/csharp/programming-guide/inside-a-program/coding-conventions)
* Nazewnictwo (https://msdn.microsoft.com/en-us/library/x2dbyw72(v=vs.71).aspx)
* Jeszcze jeden przykład (http://www.dofactory.com/reference/csharp-coding-standards)
* A tu Java (http://www.oracle.com/technetwork/java/codeconventions-135099.html)