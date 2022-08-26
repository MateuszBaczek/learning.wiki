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

Branch - pokazuje liste branchy

```bash
$ git branch
```

Checkout - utworzenie, zmiana, usunięcie brancha

1. Utworzenie nowego brancha z automatycznym przejściem
```bash
$ git checkout -b nowybranch
```
2. Zmiana brancha
```bash
$ git checkout nazwabrancha
```