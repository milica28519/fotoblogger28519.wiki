# Tema projekta
Aplikacija je zamisljena kao Fotoblog - svaki post sadrzi samo jednu sliku koja je obavezan parametar za kreiranje posta. 
Prilikom kreiranja posta, slika se upload-uje na server dok se u bazi cuva naziv fajla, a u entitetima se kao privatni staticki parametar cuva lokacija foldera (u slucaju da se folder premesti dovoljno je izmeniti samo ovaj parametar).

## Svi end pointi i njihovi kratki opisi:
Neautorizvani korisnik ima samo 3 akcije:
1. `POST /Register` Registracija korisnika
2. `PATCH /{id}/activate` Reaktivacija svog profila korisnika (moguce samo ako je sam dekativirao svoj profil, i mora da posalje tacnu sifru)
3. `POST /Token` Dobijanje Tokena uz prosledjeno korisnicko ime i tacnu lozinku - kako bi postao autorizovani korsinik

***

Autorizovani korsinik mora imati dodeljenu ulogu (Role), a svakoj ulozi je obazeno dodeljen tip (RoleType) koji je enum (moguce vrednosti: Anonymous, Administrator, Moderator, User). Svakoj ulozi se moze dodeliti lista dozvoljenih slucajeva krosicenja (UseCase). Svakom korisniku se pored dozvoljenih akcija definisanih ulogom moze dodati i pravo izvrsavanja akcija van definisane role.
Sve moguce ackije: