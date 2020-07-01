# Tema projekta
Aplikacija je zamisljena kao Fotoblog - svaki post sadrzi samo jednu sliku koja je obavezan parametar za kreiranje posta. 
Prilikom kreiranja posta, slika se upload-uje na server dok se u bazi cuva naziv fajla, a u entitetima se kao privatni staticki parametar cuva lokacija foldera (u slucaju da se folder premesti dovoljno je izmeniti samo ovaj parametar).

## Svi end pointi i njihovi kratki opisi:
Neautorizvani korisnik ima samo 3 akcije:
1. `POST /Register` Registracija korisnika
2. `PATCH /Users/{id}/activate` Reaktivacija svog profila korisnika (moguce samo ako je sam dekativirao svoj profil, i mora da posalje tacnu sifru)
3. `POST /Token` Dobijanje Tokena uz prosledjeno korisnicko ime i tacnu lozinku - kako bi postao autorizovani korsinik

***

Autorizovani korsinik mora imati dodeljenu ulogu (Role), a svakoj ulozi je obazeno dodeljen tip (RoleType) koji je enum (moguce vrednosti: Anonymous, Administrator, Moderator, User). Svakoj ulozi se moze dodeliti lista dozvoljenih slucajeva krosicenja (UseCase). Svakom korisniku se pored dozvoljenih akcija definisanih ulogom moze dodati i pravo izvrsavanja akcija van definisane role. Korisnici koji su imaju akcije izmene nad entitetima mogu menjati samo entitete koje su sami kreirali ILI korisnika sa ulogama manjeg tipa od njihove (Administraotr moze sve svima da menja, Moderator moze samo User-ima, a User moze samo sopstvene objekte).
Sve moguce ackije:
1. `GET /Posts/` Get Posts - pretraga svih postova sa stranicenjem
1. `GET /Posts/{id}` Get Post - dohvatanje pojedinacnog posta po Id-u {id}
2. `GET /Posts/` Create Posts - kreiranje posta uz upload slike
3. `GET /Posts/` Edit Post - izmena posta - useri ciji RoleType nije Moderator/Administrator mogu menjati samo postoje 
4. `` Get Roles
5. `` User Registration
6. `` Create Role
7. Edit Role
8. Get Role
9. Delete Role
10. `DELETE /Posts/` Delete Post
11.	Get Post
12.	Get Photos
13.	Get Photo
14.	Score Photo
15.	Remove Score for Photo
16.	Add Post Comment
17.	Edit Post Comment
18.	Delete Post Comment
19.	Get Post Comments
20.	Get Post Comment Replies
21.	Get User
22.	Get Users
23.	Edit User
24.	Delete User
25.	Set Profile Photo
26.	Remove Profile Photo
27.	Deactivate User
28.	Activate User
29.	Change User Role
30.	Change User Allowed UseCases
31.	Get User Permissions
32.	Upvote Comment
33.	Downvote Comment
34.	Remove Vote From Comment