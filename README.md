# GitAccountSwitch
Opis: Zvibecodowany skrypt bash na Linuxa do szybkiego ustawienia konta GitHub dla danego repozytorium lokalnego i połączenia z remote poprzez SSH

## SETUP
### Krok 1.
Najpierw należy otworzyć plik `~/.ssh/config` i tam wpisać wszystkie swoje konta i lokacje utworzonego dla nich `identityFile` (a taki plik można utworzyć według poradnika GitHub).<br>
Format dla każdego konta jest następujący:
```
Host github.com-UserName1
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```
Dla każdego konta które chcemy dodać należy tu zmienić tylko `UserName1` na nazwę użytkownika oraz `id_ed25519` na plik odpowiedni dla danego konta.

### Krok 2.
Należy pobrać skrypt `git-new` i edytować go; należy dodać nowy/edytować istniejący case, który ma być w takim formacie jaki jest w `git-new`:<br>
- `name="UserName1"` - `UserName1` na odpowiednią nazwę użytkownika dla danego konta<br>
- `email="user.1.email@email.com"` - `user.1.email@email.com` na odpowiedni email dla danego konta<br>
- `ssh_host="github.com-UserName1"` - `UserName1` na tą samą nazwę użytkownika co powyżej; ta część ma się zgadzać z tym, co jest w `~/.ssh/config`

### Krok 3.
Skrypt `git-new` należy wstawić do folderu z PATH, np. `~/.local/bin` i zmienić uprawnienia na executable poprzez komendę:
```
chmod +x git-new
```


## SPOSÓB UŻYCIA
### Krok 1.
Należy utworzyć nowe repozytorium GitHub (ZIGNORUJ TEN KROK JEŚLI JUŻ MASZ REPOZYTORIUM)
### Krok 2.
Uruchom skrypt (wpisz 'git-new' w konsoli, najlepiej przy otwartym folderze docelowym)
### Krok 3.
Wpisz numer odpowiadający jednemu z kont, np. 2
### Krok 4.
Wpisz folder w którym ma być repozytorium lokalne; zostaw puste żeby to był obecny folder. Zostanie wykonane `git init`
### Krok 5.
Wejdź na istniejące repozytorium GitHub i skopiuj SSH URL (Code -> SSH) albo wpisz `UserName1/repo_name` (np. `KStefanowicz04/GitAccountSwitch`). Skrypt sprawdzi czy istnieje branch `main` i przełączy się na niego.
### Krok 6.
Gotowe. Można robić push, commit, etc.
