# **CoAP**
CoAP (Constrained Application Protocol - 2014) este un protocol de comunicare destinat dispozitivelor sau canalelor de comunicare, carora li s-au impus anumite constrangeri. De obicei este folosit pentru machinte-to-machine (M2M), cum ar fi energia inteligenta si automatizarea cladirilor. Este bazat pe client si server, clientul putand fi identificat ca un observator de resurse. CoAP este construit deasupra UDP (User Datagram Protocol - protocol de comunicare pentru a stabili conexiuni de mare viteza (low latency - aka lag)).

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

* VER - 2 bits - indica versiunea CoAP
* Type - 2 bits - descrie tipul mesajului datagreamei  pentru cele doua tipuri de context ale Cererii si Raspunsului
	* Cererea	
		*  0 - Confirmabil - mesajul asteapta mesajul de confirmare
		*  1 - Non-Confirmabil - mesaj care nu asteapta mesaj de confirmare
	* Raspuns 
		* 2 - Confirmare - mesaj de tip raspuns care confirma un mesaj confirmabil (0)
		* 3 - Resetare - mesaj care indica primirea unui mesaj, dar nu l-a putut procesa
* Lungime Token - 4 bits - lungimea token-ului (intre 0 si 8 Bytes).
* Cod Cerere/Raspuns - 8 bits: (Class - 0 1 2)(Code - 3 4 5 6 7). Cei mai semnificativi 3 biti formeaza un numar (clasa), iar ceilalti 5 biti comunica mai multe detalii despre Cerere/Raspuns.
ID Mesaj - 16 bits - pentru detectia mesajelor duplicate si a da match mesajelor de tip Confirmare/Resetare catre mesajele de tip Confirmabil/Non-Confirmabil.
* Token - field optional indicat de Lungime Token, ale carui valori sunt generate de client. Server-ul trebuie sa dea echo fiecarei valori a Token-ului fara modificari inapoi la client. Este destinat utilizarii ca identificator local client pentru a oferi contexte suplimentare unor tranzactii concurente.

# **Comunicare de grup CoAP**
Este esentiala capacitatea de a aborda mai multe resurse CoAP ca grup, in loc de adresarea individuala. O solutie este existenta unui intermediar care grupeaza cererile clientilor si va trimite solicitari individuale grupului. 

# **Securitate**
CoAP defineste 4 moduri de securitate:
- NoSec (DTLS off)
- PreSharedKey (DTLS on) - lista cu chei pre-partajate - fiecare cheie are o lista care contine nodurile ce pot fi utilizate pentru a comunica
- RawPublicKey (DTLS on) - device-ul foloseste o pereche de chei asimetrica fara certificat (validat in afara benzii)
- Certificat (DTLS on) - device-ul foloseste certificat X.509 pentru validare

Desi exista metode pentru securitate, in practica aceste prevederi nu sunt implementate, deci pot exista atacuri de tip DDoS (Distributed Denial of Service)

# **CoAP Server**
Un server CoAP este un serviciu care ruleaza pe un dispozitiv constrans care gazduieste (host) sau gestioneaza resursele (fisiere, lumina, foldere, alarme, stari). Fiecarei resurse ii sunt furnizate un punct final unic de adresa CoAP si un API definit, asa incat clientii CoAP sa poata interactiona cu acele resurse.

# **Bibliografie**

https://aniotodyssey.com/2021/06/12/creating-a-simple-coap-server-with-python/

https://www.linkedin.com/pulse/implementation-coap-iot-proto-aashish-pandey

https://en.wikipedia.org/wiki/Constrained_Application_Protocol

https://radiocrafts.com/technologies/coap-constrained-application-protocol/
