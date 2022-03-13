Użytkownicy:
id (integer, klucz główny),
nazwa (varchar, unique),
email (varchar, unique),
password (varchar - zahashowany).

Wydarzenia:
id (integer, klucz główny),
nazwa (varchar),
start (data),
stop (data),
typ (integer - typ wyliczeniowy w pythonie).

Użytkownik-wydarzenie:
id (integer - klucz główny),
id-użytkownika (integer - klucz obcy),
id-wydarzenia (integer - klucz obcy),
czy_właściciel (boolean),
czy_zakończone (boolean),
opis (varchar),
czy_zaakceptowane (boolean).

Tagi:
id (integer - klucz główny),
id-użytkownik-wydarzenie (integer - klucz obcy),
tag (varchar).

Przypomnienia:
id (integer - klucz główny),
id-użytkownik-wydarzenie (integer - klucz obcy),
czas_przed (data).
