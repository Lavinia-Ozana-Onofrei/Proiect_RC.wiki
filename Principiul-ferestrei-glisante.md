&ensp;&ensp;&ensp;&ensp;Un protocol de fereastră glisantă este o caracteristică a protocoalelor de transmisie de date bazate pe pachete. Protocoalele de ferestre glisante sunt utilizate acolo unde este necesară livrarea fiabilă în ordine a pachetelor. Acest protocol face ca transmisia de flux sa fie eficienta. 

&ensp;&ensp;&ensp;&ensp;Pentru a realiza siguranța, emițătorul transmite un pachet și apoi așteaptă o confirmare înainte de a trimite altul. Datele călătoresc intre mașini doar într-o singură direcție la un moment de timp chiar daca rețeaua este capabilă să susțină o comunicație simultană în ambele direcții. Rețeaua poate fi complet nefolosită în timpul în care mașina așteaptă răspunsul.

&ensp;&ensp;&ensp;&ensp;Tehnica ferestrei glisante este o formă mult mai complexă a confirmării pozitive și a retransmisiei față de metoda simplă. Protocoalele cu fereastră glisantă folosesc mai bine lărgimea de bandă deoarece ele  permit utilizatorilor să transmită multiple pachete înaintea primirii unei confirmări. Cea mai simplă cale de a observa operația de alunecare a ferestrei este să ne imaginăm o secvență de pachete ce vor fi transmise.Protocolul produce o mică fereastră de dimensiune fixă și transmite toate pachetele care se află în interiorul ei.


&ensp;&ensp;&ensp;&ensp;Emițătorul grupează pachetele sale și utlilizează următoarele reguli:
* Emițătorul poate transmite pachetele din fereastră fără să recepționeze o confirmare (ACK), dar pornește cate un cronometru (care va semnaliza depășirea unui interval de timp prestabilit) pentru fiecare dintre pachete.
* Receptorul trebuie să confirme fiecare pachet primit, indicând numărul de secvență al ultimului pachet recepționat corect.
* Emițătorul deplasează fereastra (o glisează) la fiecare mesaj de confirmare.
![Img1](https://lh3.googleusercontent.com/qbhSR_f8Aes27XRKcKFGWRtLu3ycBlyca63XQU7xoG9XZPu8hpN-IO-p7HEhcI37UGHDyfMbwE5JkRvOlyVk6IA8iI6Z-fOc0CK-ultLBnSCE3rHKFXKOs6eMpcf1zJTbDJs-lA_Jbn9KqdhNWnnaph4twmzh4Vc9DrJRwcXEM8s63RKIx8cKvdNeYXGmh7UZheVBABqyjTxbRelA1dT4zeypXU3WDeOWnHly1zcqSn-mCELgzzxonhF_5I-D1qtUdG8SXyt1YLmHQFBl9ux-A3xx2SDS7FoTxAIzvDNnVL70VOVRff_wf7c380_JZaL2wyr1fR3vAuxbkqQuCm_xy1rdc-8EE8SkNG_kJqpqLCqUOz9KTdTkcXOLuFtXNx4sa7eWxfnarxyfKrj42KvgYpJ0suT6rzhPhiIQNjh9rqKxd6o9uQY5TbnD5VoHrsnhJW0jUbhz58v2Q_c262z8QrPLO10cJa4c_6HvQGgCawVeJY8PcwfEz2b0yNcqmTItDEuS8XaTgsyiknnH3Upuy0PsNtY_NF9WfnKhUdWmo5sdJt_mHIjl439zMlt1FF0QflIAvw2HkVez1AaMX-mHGTR87ls-6grOk4Kfygu1J8eOqSNxgrPpZdK3Mn77NjtZDsDGXDTbyVfZ6H5pG0z1KMRuTTRhQDLZ5H5_PG3Q_ouAvBycnNRfDx5J4hMatrxCK-CZtGnJ8-MXtbJz07NVNUE=w956-h260-no?authuser=0)

Figura (a): Un protocol cu fereastră glisantă având 8 pachete în fereastră.

Figura (b): Fereastra glisează astfel încât pachetul 9 poate fi trimis doar când a fost recepționată confirmarea pentru pachetul 1. Doar pachetele neconfirmate sunt retransmise.

&ensp;&ensp;&ensp;&ensp;O dată ce emițătorul a primit o confirmare pentru primul pachet(figura b) fereastra poate aluneca și el trimite următorul pachet.Fereastra continuă să alunece atât timp cât confirmările sunt recepționate.Performanțele protocoalelor cu fereastră glisantă depind de dimensiunea ferestrei și de viteza cu care rețeaua acceptă pachete.
Cu o fereastră de dimensiune unitară, protocolul cu fereastră glisantă  devine un protocol cu simplă confirmare. Prin creșterea dimensiunii ferestrei este posibilă eliminarea completă a timpului de neutilizare a rețelei. Astfel în stare activă, emițătorul poate transmite pachete cu viteză cu care rețeaua este capabilă să le transmită. Ideea de bază este: deoarece un protocol cu fereastră glisantă adecvat păstrează rețeaua complet încărcată cu pachete, el obține o creștere substanțială de viteză față de un protocol cu simplă confirmare pozitivă.

