Cilj sistema:
Kada dođe do promjene statusa radnog naloga u ERP sustavu koji koristi firma Dubal, ti podaci (broj telefona korisnika, Viber ID, poruka) trebaju biti poslan na server tvoje firme. Tvoj server zatim šalje obavijesti korisnicima putem WhatsApp i Viber.

Kako bi to funkcioniralo?
ERP sustav šalje podatke na server tvoje firme:

ERP sustav (koji koristi firma Dubal) prikuplja podatke o korisnicima kad dođe do promjene statusa radnog naloga (npr. status naloga se mijenja iz "u obradi" u "završen").

ERP sustav tada sends HTTP POST zahtjev prema API serveru tvoje firme, koji je postavljen na tvom serveru.

Podaci koje šalje ERP sustav:

Broj telefona korisnika za WhatsApp.

Viber ID korisnika.

Poruka koja objašnjava promjenu statusa ili bilo koji drugi relevantan podatak.

Podaci mogu izgledati ovako (u JSON formatu):

json
Copy
Edit
{
    "phone_number": "+1234567890",
    "viber_id": "someViberID",
    "message": "Vaš radni nalog je ažuriran. Posjetite našu stranicu za više informacija."
}
Server tvoje firme prima podatke:

Tvoj server će imati Flask aplikaciju ili neku drugu tehnologiju koja sluša HTTP zahtjeve (npr. POST zahtjev na URL http://tvoj-server.com/notify).

Kada server primi podatke o korisniku, poziva funkcije koje će slati poruke putem WhatsApp API i Viber API.

Slanje poruka putem API-ja:

Tvoj server koristi službene WhatsApp Business API i Viber Business API za slanje poruka korisnicima. To uključuje:

WhatsApp: Slanje poruka korisnicima na temelju broja telefona.

Viber: Slanje poruka korisnicima na temelju Viber ID-a.

Server će pozvati odgovarajuće API-je s pripremljenim podacima (broj telefona, Viber ID, poruka) i slati obavijesti korisnicima.

Svi podaci se obrađuju na serveru tvoje firme:

Tvoj server je odgovoran za primanje podataka, obradu tih podataka i slanje poruka.

ERP sustav samo šalje podatke na tvoj server; on nije odgovoran za slanje poruka.

Što moraš napraviti?
1. API na serveru tvoje firme (postavljanje Flask servera):
Na serveru tvoje firme, moraš postaviti API endpoint (npr. /notify) koji će primati podatke od ERP sustava.

Kada ERP sustav pošalje POST zahtjev, tvoj server mora obraditi podatke i slati poruke putem WhatsApp i Viber API-ja.

2. API pozivi za slanje poruka (WhatsApp i Viber):
Nakon što server primi podatke (broj telefona, Viber ID, poruka), poziva odgovarajuće API-je za slanje poruka putem WhatsApp i Viber-a.

Ovo će zahtijevati registraciju i autentifikaciju za pristup WhatsApp Business API i Viber Business API.

3. ERP sustav šalje podatke na tvoj server:
ERP sustav (u web tehnologijama ili C#) mora biti postavljen da šalje HTTP POST zahtjev prema API endpointu tvog servera s podacima o korisnicima (broj telefona, Viber ID, poruka).

Na temelju promjene statusa radnog naloga, ERP sustav će generirati podatke i proslijediti ih tvom serveru.

Detalji o implementaciji ERP sustava:
ERP sustav u web tehnologijama (npr. JavaScript, PHP, Node.js):

ERP sustav može koristiti biblioteku kao što je axios za slanje HTTP POST zahtjeva prema tvojoj Flask aplikaciji na serveru.

Kada dođe do promjene statusa radnog naloga, ERP sustav šalje podatke kao JSON objekt na tvoj API.

ERP sustav u C#:

Ako ERP sustav koristi C#, koristi se HttpClient za slanje POST zahtjeva prema API endpointu servera tvoje firme.

Podaci se šalju u JSON formatu, a server tvoje firme obrađuje te podatke i šalje poruke putem WhatsApp i Viber API-ja.

Zaključak:
ERP sustav šalje podatke (broj telefona, Viber ID, poruka) na API server tvoje firme svaki put kada dođe do promjene statusa radnog naloga.

Server tvoje firme obrađuje te podatke i koristi WhatsApp Business API i Viber Business API za slanje obavijesti korisnicima putem WhatsAppa i Vibera.

Server tvoje firme obavlja cijeli posao slanja poruka, dok ERP sustav samo šalje podatke na tvoj API.

Ako trebaš pomoć u implementaciji bilo kojeg dijela ovog sustava, slobodno me pitaj!