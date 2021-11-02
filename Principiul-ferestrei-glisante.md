&ensp;&ensp;&ensp;&ensp;Un protocol de fereastră glisantă este o caracteristică a protocoalelor de transmisie de date bazate pe pachete. Protocoalele de ferestre glisante sunt utilizate acolo unde este necesară livrarea fiabilă în ordine a pachetelor. Acest protocol face ca transmisia de flux sa fie eficienta. 

&ensp;&ensp;&ensp;&ensp;Pentru a realiza siguranța, emițătorul transmite un pachet și apoi așteaptă o confirmare înainte de a trimite altul. Datele călătoresc intre mașini doar într-o singură direcție la un moment de timp chiar daca rețeaua este capabilă să susțină o comunicație simultană în ambele direcții. Rețeaua poate fi complet nefolosită în timpul în care mașina așteaptă răspunsul.

&ensp;&ensp;&ensp;&ensp;Tehnica ferestrei glisante este o formă mult mai complexă a confirmării pozitive și a retransmisiei față de metoda simplă. Protocoalele cu fereastră glisantă folosesc mai bine lărgimea de bandă deoarece ele  permit utilizatorilor să transmită multiple pachete înaintea primirii unei confirmări. Cea mai simplă cale de a observa operația de alunecare a ferestrei este să ne imaginăm o secvență de pachete ce vor fi transmise.Protocolul produce o mică fereastră de dimensiune fixă și transmite toate pachetele care se află în interiorul ei.


&ensp;&ensp;&ensp;&ensp;Emițătorul grupează pachetele sale și utlilizează următoarele reguli:
* Emițătorul poate transmite pachetele din fereastră fără să recepționeze o confirmare (ACK), dar pornește cate un cronometru (care va semnaliza depășirea unui interval de timp prestabilit) pentru fiecare dintre pachete.
* Receptorul trebuie să confirme fiecare pachet primit, indicând numărul de secvență al ultimului pachet recepționat corect.
* Emițătorul deplasează fereastra (o glisează) la fiecare mesaj de confirmare.


