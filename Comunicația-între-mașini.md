&ensp;&ensp;&ensp;&ensp;Comunicația va fi implementată prin datagrame UDP. Acestea reprezintă un protocol de comunicație pentru calculatoare, făcând posibilă livrarea mesajelor într-o rețea. UDP nu dispune de mecanisme de verificare a siguranței datelor, nici pentru ordinea de sosire corectă a mesajelor sau de detectare a duplicatelor, dar dispune de sume de control pentru verificarea integrității datelor sau informații privind numărul portului pentru adresarea diferitelor funcții la sursa/destinație.

&ensp;&ensp;&ensp;&ensp;Caracteristici UDP:
* orientat către tranzacții (util în aplicații simple de tip întrebare-răspuns);
* foarte util în aplicații de configurări (ex. DHCP); 
* lipsa întârzierilor de retransmisie, pentru aplicații în timp real (VoIP, jocuri online);
* lucrează excelent în medii de comunicații unidirecționale precum furnizarea de informații broadcast, sau în partajarea de informații către alte noduri.

&ensp;&ensp;&ensp;&ensp;Antetul UDP este alcătuit din 4 câmpuri fiecare având lungimea de 2 octeți:

![Img2](https://lh3.googleusercontent.com/zjvIuecmJRJcV2vs1m4kO7hyOKFAxLvE26_2bDtM33ugITeIotY1b4pHBFiHBscIrN5z9H9RulDWkbJPdGDMCk2H7nnfpT7v96r2jMPshR9c0q4K3Y0zD2invUJqERqeLCAtKewodUUtn7qx9W9bLZ9b1p-a64dT9si_4gwQ_e5oP9dsV4TIzKQGrT_GuszRwSrcLEiSmYYpt8LzrZiQmh4IPXBEh2rxds7EE-lVvvuESCFDo8Zi32m_0MNdNUIO0sonbhe_Kz6BVgGaiGQPE4BB11DnvXe1o6Go05CGam96KiYO4RZ8fz-QYN39uRytfcplsrz9C2HFze21ixuAqXn9J-nXHiw9JkS36YDBq5gyKiJjotZpvwYDGdBPnB4L89Z0fU_N9IbacIPlRK1ilXiv-A6TweR0gGg3FC6uygWUgbh3urjRFAqgspM2f01IA95TYCSM7v85epN5FbrkqQUG1ML36hUbmra7QojUBPg4xiTEzO_Qkh-eAx6Sq9m2eIcVlFo1jR8i7p-wTC8Lv6vKCLjxahEVlNMmjJL-Wok5qOXGFl2g1y3zz3WEepXF4Y7a7cRoVeEAJKNycKmBUWBxbPqf7xTnviVmiSTglPi_1U5CraecjYTJQP0oJXFoHYxdGiYOcfu0Ia7WD6VTvdRlA1P6GCxCyA4ES0UHv57CUNJaE_Jc-MkgNMGPt4xKqtoJN89ymbGbgQaB9nBtXCVu=w636-h276-no?authuser=0)

* Portul sursă - în adresarea bazată pe IPv4 acest câmp este opțional. Dacă nu este utilizat acest câmp, are valoarea zero; când reprezintă informație semnificativă, el va indica portul inițiator al procesului de transmisie a datagramelor. 
* Portul destinație - spre deosebire de portul sursă, câmpul este obligatoriu și indică portul de recepție.
* Lungime - acest câmp indică lungimea în octeți a datagramei: antet plus secțiune de date (valoarea minimă a lungimii este 8).
* Suma de control - asigură imunitatea la erori; se calculează ca fiind complementul față de 1 (pe 16 biți) a pseudo-antetului cu informații extrase din antetul IP, antetului UDP și a câmpului de date, eventual se completează cu zerouri pentru a atinge lungimea stabilită.
