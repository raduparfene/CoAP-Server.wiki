# **CoAP**
CoAP (Constrained Application Protocol - 2014) este un protocol de comunicare destinat dispozitivelor sau canalelor de comunicare, carora li s-au impus anumite constrangeri. De obicei este folosit pentru machine-to-machine (M2M), cum ar fi energia inteligenta si automatizarea cladirilor. Este bazat pe client si server, clientul putand fi identificat ca un observator de resurse. CoAP este construit deasupra UDP (User Datagram Protocol - protocol de comunicare pentru a stabili conexiuni de mare viteza (low latency - aka lag)).

Acest protocol este potrivit retelelor de senzori wireless cu consum redus de energie, sistemelor de control si automatizare incorporate, unde aceste sisteme trebuie urmarite la distanta prin retele de internet standard.

Permite dispozitivelor (numite noduri) sa comunice cu internetul mai larg prin protocoale similare. CoAP este folosit pentru device-uri din aceleasi retele sau diferite (ne putem gandi la retelele de telefonie mobila, unde este folosit pentru SMS-uri).
Functioneaza pe cele mai multe device-uri care suporta UDP.

# **Caracteristici CoAP**
- Protocol web utilizat in M2M cu cerinte restrictionate
- Schimb mesaje asincron
- Low Overhead
- Foarte simplu pentru analize sintactice
- Uniform Resource Identifier
- Capabilitati proxy si cache

# **Functionalitate CoAP**
Similar lui HTTP pentru dispozitive restrictionate, permit echipamentelor (senzori, actuatori, switch-uri etc.) sa comunice pe IoT (Internet of Things). Aceste echipamente sunt controlate prin transmiterea datelor ca parte din sistem. Fiind asemanator cu Hypertext Transfer Protocol (HTTP), CoAP se bazeaza pe modelul REST. Acest model permite serverelor sa faca resurse disponibile sub o adresa URL, iar clientii acceseaza aceste resurse flosind metode precum GET, PUT, POST si DELETE.  

Caracteristicile CoAP permit dispozitivelor precum satelitii orbitanti sa functioneze in mod fiabil de la distante considerabil de mari si sa-si mentina comunicarea la distanta. CoAP dispune de retele cu miliarde de noduri.

CoAP foloseste UDP ca protocol de retea de baza. CoAP este practic un protocol IoT client-server in care clientul face o cerere si serverul trimite inapoi un raspuns, intocmai lui HTPP.

# **Formatul mesajului**
![](https://i.imgur.com/zXMYaHC.png)

Formatul mesajului
4 Bytes lungime, daca se omite Token, Options si Payload. CoAP se foloseste de doua tipuri de mesaje (cereri si raspunsuri), folosind un format simplu, binar, antet de baza (base header). Implicit, este setat sa fie legat de UDP si optional de DTLS (Datagram Transport Layer Security). 

Orice alti Bytes de dupa header din pachet sunt considerati parte din body-ul mesajului. Lungimea mesajului din *corpul* din mesaj este implicata de lungimea datagramei. Cand este setata la UDP, intreg mesajul TREBUIE sa se potriveasca intr-o singura datagrama.

* VER - 2 bits - indica versiunea CoAP. TREBUIE setat pe 1 (01 binar), celelalte sunt pentru versiunile viitoare. Mesajele cu versiune necunoscuta TREBUIE ignorate silentios.
* Type - 2 bits - descrie tipul mesajului pentru cele doua tipuri de context ale Cererii si Raspunsului
	* Cererea (Request)
		*  Confirmable (0) - mesajul asteapta mesajul de confirmare
		*  Non-Confirmabil (1) - mesaj care nu asteapta mesaj de confirmare
	* Raspuns (Response)
		* Acknowledgement (2) - mesaj de tip raspuns care confirma un mesaj confirmabil (0)
		* Reset (3) - mesaj care indica primirea unui mesaj, dar nu l-a putut procesa
* Token Length - 4 bits - lungimea token-ului variabil in lungime (VLT - intre 0 si 8 Bytes). Lungimile 9-15 sunt rezervate SI NU TREBUIE trimise, dar TREBUIE procesate ca eroare de formatare mesaj.
* Code - 8 bits: (Class - 0 1 2)(Code - 3 4 5 6 7). Cei mai semnificativi 3 biti formeaza un numar (clasa), iar ceilalti 5 biti comunica mai multe detalii despre Cerere/Raspuns. Este de tip "c.dd", unde 'c' este o cifra intre 0-7, iar "dd" sunt doua cifre de la 00-31. Clasa poate indica: (0) - request, (2) success response, (4) client error response, (5) server error response, restul fiind rezervate. 0.00 indica Empty message.
* Message ID - 16 bits - pentru detectia mesajelor duplicate si a da match mesajelor de tip Acknowledgement/Reset catre mesajele de tip Confirmable/Non-Confirmable.
* Token - 0 - 64 bits - field optional pus dupa Header, indicat de Lungime Token, ale carui valori sunt generate de client. Coreleaza Requests si Responses. Server-ul trebuie sa dea echo fiecarei valori a Token-ului fara modificari inapoi la client. Este destinat utilizarii ca identificator local client pentru a oferi contexte suplimentare unor tranzactii concurente.
* Options - 0 - 32 bits - dupa Header si Token, pot urma 0 sau mai multe optiuni. O optiune poate fi urmata de sfarsitul mesajului, de alta optiune sau de Payload Marker si de Payload.
* Payload Marker - 8 bits - 1111 1111 (0xFF), care indica sfarsitul pentru Options si inceputul Payload.
* Payload - 0 - 24 bits - dupa toate campurile precendente, fie optionale, fie mandatorii, urmeaza mesajul propriu-zis.

# **Comunicare de grup CoAP**
Este esentiala capacitatea de a aborda mai multe resurse CoAP ca grup, in loc de adresarea individuala. O solutie este existenta unui intermediar care grupeaza cererile clientilor si va trimite solicitari individuale grupului. 

# **Securitate**
CoAP defineste 4 moduri de securitate:
- NoSec (DTLS off)
- PreSharedKey (DTLS on) - lista cu chei pre-partajate - fiecare cheie are o lista care contine nodurile ce pot fi utilizate pentru a comunica
- RawPublicKey (DTLS on) - device-ul foloseste o pereche de chei asimetrica fara certificat (validat in afara benzii)
- Certificate (DTLS on) - device-ul foloseste certificat X.509 pentru validare

Desi exista metode pentru securitate, in practica aceste prevederi nu sunt implementate, deci pot exista atacuri de tip DDoS (Distributed Denial of Service)

# **CoAP Server**
Un server CoAP este un serviciu care ruleaza pe un dispozitiv constrans care gazduieste (host) sau gestioneaza resursele (fisiere, lumina, foldere, alarme, stari). Fiecarei resurse ii sunt furnizate un punct final unic de adresa CoAP si un API definit, asa incat clientii CoAP sa poata interactiona cu acele resurse.

# **Implementare FS**
In aplicatia Server ne propunem sa suportam urmatoarele operatii cu fisierele:
* _chdir_ - Schimba locatia fisierelor
* _cwd_ - Returneaza un sir care reprezinta directorul de lucru curent
* _newDir_ - Creeaza un director nou
* _newFile_ - Creeaza un fisier nou
* _ls_ - Listeaza fisierele din directorul curent

Pentru a implementa Server-ul, vom cauta sa respectam stratificarea intocmai ca mai jos:

                        +----------------------+
                        |      Application     |
                        +----------------------+
                        +----------------------+  \
                        |  Requests/Responses  |  |
                        |----------------------|  | CoAP
                        |       Messages       |  |
                        +----------------------+  /
                        +----------------------+
                        |          UDP         |
                        +----------------------+

1. Aplicatia propriu-zisa o vom implementa utiziland modulul tkinter din Python. El ne ofera posibilitatea de a crea o interfata grafica in mod rapid si eficient. Cateva dintre widget-urile pe care planuim sa le utilizam sunt: butoanele, ferestrele de tip textbox si combobox-urile.

2. Pe partea ce Cerere si Raspuns, este necesar sa respectam formatul Header-ului mentionat si in randurile de mai sus, anume cel cu Request/Response Code, pe 1 Byte. Pentru un moment, o prima idee ar fi sa facem o clasa care sa contina fiecare dintre atributele din Header. Atunci cand vrem sa trimitem un mesaj, vom fi nevoiti sa codificam mesajul in binar si sa il stocam intr-o astfel de clasa. Iar in cazul in care ne dorim sa obtinem un raspuns, doar va trebui sa il decodificam din binar in string.

3. Pentru mesaje, vom folosi JSON (el serializeaza datele structurate). Cu ajutorul acestui format, se vor trimite cereri catre server prin campul de Date din JSON, iar server-ul le va prelua si le va prelucra, urmand la randul lui sa trimita si el un raspuns clientului, intr-o maniera similara. Cateva dintre cheile pe care ni le-am propus spre a le include intr-un astfel de fisier JSON sunt:

-Confirmable - pentru ambele tipuri de comunicare

-Status - in cazul in care este 

-Data - raspunsul pe care il va primi clientul dupa ce ii da server-ului sa execute o comanda

4. Pe partea de UDP, folosim modulul socket, iar cu ajutorul lui stabilim conexiunea dintre client si server si realizam comunicarea. Totusi, pe langa cele doua module mentionate, folosim si threading-ul, tocmai pentru a putea realiza alte operatii in timp ce asteptam alte operatii (de exemplu, cand pornim server-ul, sa il si putem opri).

# **Bibliografie**

https://aniotodyssey.com/2021/06/12/creating-a-simple-coap-server-with-python/

https://www.linkedin.com/pulse/implementation-coap-iot-proto-aashish-pandey

https://en.wikipedia.org/wiki/Constrained_Application_Protocol

https://radiocrafts.com/technologies/coap-constrained-application-protocol/

https://datatracker.ietf.org/doc/html/rfc7252
