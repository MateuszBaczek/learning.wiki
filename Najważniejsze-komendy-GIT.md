Pull - pobranie kodu z repozytorium

```bash
$ git pull origin nazwabrancha
```

Push - wysłanie gotowego kodu na repozytorium
```bash
$ git add .
$ git commit -m "nazwa commita"
$ git push origin nazwabrancha
```
Stash - usunięcie zmian, kod wróci do ostanich wysłanych lub pobranych z repozytorium zmian

```bash
$ git stash
```

Branch - lista, usuwanie

1. Lista
```bash
$ git branch
```
![image](https://user-images.githubusercontent.com/66321492/186927391-6f1098c7-1f2e-4a42-ac9a-c5c01d2692df.png)

znak * wskazuje aktywny branch

2. Usuwanie - lokalnie
```bash
$ git branch -d nazwabrancha
```
Nie będzie możliwe usunięcie brancha na którym pracujemy. Aby wykonać komendę należy zmienić branch.

Checkout - utworzenie, zmiana brancha

1. Utworzenie nowego brancha z automatycznym przejściem
```bash
$ git checkout -b nowybranch
```
2. Zmiana brancha
```bash
$ git checkout nazwabrancha
```