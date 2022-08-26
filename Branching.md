Git posiada bardzo dobrze zaprojektowaną funkcjonalność, zwaną branchingiem (rozgałęzieniami, działaniem w strukturze drzewa). Pozwala ona na tworzeniu rozgałęzień (branchy), które pozwalają nam pracować nad nowymi funkcjonalnościami, naprawą błędów itp, bez ryzyka dla kodu głównego.
 
Nie pracujemy na branchu master! 

Jest to branch główny, który ma przetrzymywać sprawdzony, bezpieczny i działający kod programu. Każdy branch, po zakończeniu na nim pracy, można sprawdzić i scalić z masterem. proces sprawdzania i scalania pozwala znaleźć ewentualne błędy i zablokować uszkodzenie brancha master. Jeśli cały czas pracowalibyśmy na branchu master, ryzyko nieodwracalnego uszkodzenia wcześniej działającego kodu, byłoby dużo wyższe

Przykład:
1. Pracuję nad programem który ma dodawać użytkowników do bazy danych i chcę aby hasła użytkowników zostały zabezpieczone metodą hash.
2. Tworzę nowego brancha, który zostaje wyciągnięty z mastera. Automatycznie będzie on posiadał kod który znajduje się na masterze. 
3. Wprowadzam funkcjonalność zabezpieczającą hasła
4. Scalam kod z masterem, sprawdzając czy nigdzie nie wystąpiły konflikty.

![image](https://user-images.githubusercontent.com/66321492/186920331-9ae9fd01-beaf-4ec1-9a4d-922c3af49446.png)

Dodawanie nowego brancha

1. Komenda tworząca nowego brancha z mastera
2. Piewszy push na nowy branch

```bash
$ git checkout -b branchname
$ git push origin branchname

```
Zawsze sprawdź na jakim branchu pracujesz!

Jak sprawdzić:

Po otwarciu terminala bash w Visual Studio Code (Ctrl + Shift + `), sprawdź zaznaczony obszar.
Wypisana jest tam nazwa brancha który jest obecnie w użyciu.

![image](https://user-images.githubusercontent.com/66321492/186924722-599e30e2-5687-4d11-8fa2-d65cf2ee8ba3.png)





