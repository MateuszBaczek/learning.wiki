Z wykorzystaniem Visual Studio Code

1. Upewnij się że zainstalowałeś kompilator języka - instalator: https://sourceforge.net/projects/mingw/
2. Otwórz terminal w programie Visual Studio Code - wybierz PowerShell
3. Komendy

Aby sprawdzić działanie programu w języku C++ należy utworzyć plik .exe na podstawie pliku w którym tworzony jest program

```PowerShell
PS g++ main.cpp -o main
```

g++ - nazwa kompilatora\
main.cpp - nazwa pliku roboczego\
-o main - określenie nazwy pliku .exe\

Sprawdzenie działania pliku .exe

```PowerShell
PS .\main.exe
```
Aby sprawdzić program po modyfikacji należy wykonać obie komendy ponownie!

