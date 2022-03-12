Użytkownicy:
id (klucz główny),
email,
username,
password,
nr_telefonu,
grupy.

Wydarzenia:
id (klucz główny),
nazwa,
rok_start,
miesiąc_start,
dzień_start,
godzina_start,
rok_stop,
miesiąc_stop,
dzień_stop,
godzina_stop,
typ.

Użytkownik-wydarzenie:
id (klucz główny),
id-użytkownika (klucz obcy),
id-wydarzenia (klucz obcy),
czy_może_edytować,
status,
grupa,
opis,
zaproszenie.

Przypomnienia:
id (klucz główny),
id-wydarzenia (klucz obcy),
czas_przed.
