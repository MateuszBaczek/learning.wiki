Git posiada bardzo dobrze zaprojektowaną funkcjonalność, zwaną branchingiem (rozgałęzieniami, działaniem w strukturze drzewa). Pozwala ona na tworzeniu rozgałęzień (branchy), które pozwalają nam pracować nad nowymi funkcjonalnościami, naprawą błędów itp, bez ryzyka dla kodu głównego.
 
Nie pracujemy na branchu master! Jest to branch główny, który ma przetrzymywać sprawdzony, bezpieczny i działający kod programu. Każdy branch, po zakończeniu na nim pracy, można sprawdzić i scalić z masterem. proces sprawdzania i scalania pozwala znaleźć ewentualne błędy i zablokować uszkodzenie brancha master. Jeśli cały czas pracowalibyśmy na branchu master, ryzyko nieodwracalnego uszkodzenia wcześniej działającego kodu, byłoby dużo wyższe

Przykład:
1. Pracuję nad programem który ma dodawać użytkowników do bazy danych i chcę aby hasła użytkowników zostały zabezpieczone metodą hash.
2. Tworzę nowego brancha, który zostaje wyciągnięty z mastera. Automatycznie będzie on posiadał kod który znajduje się na masterze. 
3. Wprowadzam funkcjonalność zabezpieczającą hasła
4. Scalam kod z masterem, sprawdzając czy nigdzie nie wystąpiły konflikty.

![image](https://user-images.githubusercontent.com/66321492/186916439-ea183639-ddbd-4b21-ab7a-1b6b3924b398.png)
