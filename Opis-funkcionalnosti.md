# Tema projekta
Aplikacija je zamisljena kao Fotoblog - svaki post sadrzi samo jednu sliku koja je obavezan parametar za kreiranje posta. Prilikom kreiranja posta, slika se upload-uje na server dok se u bazi cuva naziv fajla, a u entitetima se kao privatni staticki parametar cuva lokacija foldera (u slucaju da se folder premesti dovoljno je izmeniti samo ovaj parametar).
Zamisao je da postoji opcija galerije gde bi useri mogli i da daju ocene slikama (1-5) - zbog cega postoji posevan kontroler Gallery.

## Svi end pointi i njihovi kratki opisi:
Neautorizvani korisnik ima samo 3 akcije:
1. `POST /Register` Registracija korisnika
2. `PATCH /Users/{id}/activate` Reaktivacija svog profila korisnika (moguce samo ako je sam dekativirao svoj profil, i mora da posalje tacnu sifru)
3. `POST /Token` Dobijanje Tokena uz prosledjeno korisnicko ime i tacnu lozinku - kako bi postao autorizovani korsinik

***

Autorizovani korsinik mora imati dodeljenu ulogu (Role), a svakoj ulozi je obazeno dodeljen tip (RoleType) koji je enum (moguce vrednosti: Anonymous, Administrator, Moderator, User). Svakoj ulozi se moze dodeliti lista dozvoljenih slucajeva krosicenja (UseCase). Svakom korisniku se pored dozvoljenih akcija definisanih ulogom moze dodati i pravo izvrsavanja akcija van definisane role. Korisnici koji su imaju akcije izmene nad entitetima mogu menjati samo entitete koje su sami kreirali ILI korisnika sa ulogama manjeg tipa od njihove (Administraotr moze sve svima da menja, Moderator moze samo User-ima, a User moze samo sopstvene objekte).
Sve moguce ackije:
1. `GET /Posts/` Get Posts - pretraga svih postova sa stranicenjem i mogucnoscu pretrage po (FromQuery): 
 * Title (string) - naslov
 * Text (string) - tekst 
1. `GET /Posts/{id}` Get Post - dohvatanje pojedinacnog posta po Id-u {id}
2. `GET /Posts/` Create Posts - kreiranje posta uz obavezan upload slike. Ulazni parametri (FromForm): 
 * Title (string) - naslov
 * Text (string) - tekst 
 * PhotoCaption (string) - caption (naziv/naslov) slike
 * Photo (IFormFile) - fajl slike
3. `PUT /Posts/{id}` Edit Post - izmena posta sa Id-em {id}. Ulazni parametri (FromBody): 
 * Title (string) - naslov
 * Text (string) - tekst 
 * PhotoCaption (string) - caption (naziv/naslov) slike
4. `DELETE /Posts/{id}` Delete Post - brisanje posta po Id-u {id} 
5. `GET /Posts/{id}/comments` Get Post Comments - dohvatanje svih komentara posta (glavni komentari - parentId = null) sa stranicenjem
6. `GET /Posts/{id}/comments/{commentId}/replies` Get Post Comment Replies - dohvatanje svih komentara koje su replike na komentar sa Id-em {commentId} sa stranicenjem (kao iznad samo umesot parentId = null se pretrazuje po {id}, cilj je da pretraga uvek sadrzi stranicenje a da moze da se ide do bilo kog nivoa replika)
7. `POST /Posts/{id}/comments/add` Add Post Comment - dodavanje kometara na odabrani post. Ulazni parametri (FromBody): 
 * Title (string) - naslov
 * Text (string) - tekst 
8. `PUT /Posts/{id}/comments/{commentId}/edit` Edit Post Comment - izmena komentara. Ulazni parametri (FromBody): 
 * Title (string) - naslov
 * Text (string) - tekst 
9. `DELETE /Posts/{id}/comments/{commentId}/delete` Delete Post Comment - brisanje komentara (u maperu se pirlikom mapiranja iz entitet u dto krije tekst, u bazi ostaje isti)
10. `POST /Posts/{id}/comments/{commentId}/upvote` Edit Post Comment - izmena komentara 
11. `POST /Posts/{id}/comments/{commentId}/downvote` Upvote Comment - upvote komentara 
12. `DELETE /Posts/{id}/comments/{commentId}/undoVote` Downvote Comment - downvote komentara 
13. `GET /Logs` Get Use Case Logs - pretraga svih logova akcija nad bazon sa stranicenjem i mogucnoscu pretrage po (FromQuery): 
 * DateFrom (string) - datum od
 * DateTo (string) - datum do 
 * UseCaseId (strinting) - id slucaja koriscenja 
 * UseCaseName (string) - naziv slucaja koriscenja
 * Data (string) - podaci request-a 
 * Actor (string) - username
14. `GET /Gallery` Get Photos - pretraga svih logova akcija nad bazon sa stranicenjem i mogucnoscu pretrage po (FromQuery): 
 * PhotoCaption (string) - caption (naziv/naslov) slike
15. `GET /Gallery/{id}` Get Photo - dohvata sliku po Id-u {id}
16. `PATCH /Gallery/{photoId}/score` Score Photo - ocenjivanje slike. Ulazni parametar (FromBody):
 * Score (int)
16. `PATCH /Gallery/{photoId}/removeScore` Score Photo - uklanjanje date ocene za sliku.
16. `PATCH /Gallery/{photoId}/removeScore` Score Photo - uklanjanje date ocene za sliku.
16. `PATCH /Gallery/{photoId}/removeScore` Score Photo - uklanjanje date ocene za sliku.
16. `PATCH /Gallery/{photoId}/removeScore` Score Photo - uklanjanje date ocene za sliku.

4. `` Get Roles
6. `` Create Role
7. Edit Role
8. Get Role
9. Delete Role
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