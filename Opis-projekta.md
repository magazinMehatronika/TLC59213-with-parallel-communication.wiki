Kada je potrebno kontrolisati rad LED kanala većih struja, recimo do 500mA, Ti TLC59213 je odlično rešenje. U pitanju je 8-bitni paralelni I/O strujni drajver sa darlington izlazima koji se mogu lečovati.

```
//  MSP430FR2311 paralelna komunikacija sa Ti TLC59213 LED 8 kanalnim drajverom
//  sa darlington izlazima do 500mA po kanalu
//  Implementirane funkcije:
//  setLED (buffer, duration)
//                   - buffer: 0b******** - pozicija bita pali jedan od 8 kanala
//                   - duration: dužina trajanja sijanja LED kanala
//
//                  MSP430FR2311
//                -----------------
//            /|\|                 |
//             | |                 |
//             --|RST              |
//               |         P1.0...7|-> Led kanal 0...7
//               |             P2.0|-> CLK
//               |             P2.2|-> ~CLR
//          BTN->|P2.1             |
//
// OPIS: Klikom na prekidač BTN, MSP izlazi iz sleep moda i
//           interapt rutinom menja šemu sijanja LED kanala
//
//
//   magazinMehatronika @ eduIoT
//   April 2020
//******************************************************************************
```

Rešenje jeste standardno i lako i odlično je za prikaz paralelne komunikacije između mikrokontrolera i integralnog kola- drajvera u ovom slučaju.

![](https://www.magazinmehatronika.com/wp-content/uploads/2020/04/tlc59213sema.jpg)

U projektu je korišćen Ti MSP430FR2311, ali se uz minimalne modifikacije može koristiti bilo koji mikrokontroler. Sve što je potrebno jeste jedan 8-bitni I/O port (u ovom slučaju je korišćen Port1, pinovi 0 do 7). Port je konfigurisan kao izlazni, sa početnim stanjem pinova 0.

Za upravljanje radom TLC59213 potrebna su još dva signala. CLK i CLR. Ulaz CLK služi za lečovanje izlaznih pinova kola, sa tim da se vrednost stanja na ulaznim pinovima D1…8, na koje dovodimo Port1, lečuje na izlazima Y1..8. „1“ na ulazu Dn, omogućava proticanje struje kroz Yn i time se pali diodni niz na n-tom kanalu. Ovaj signal je u primeru dodeljen Pinu 0 na Portu 2 mikrokontrolera.

Pinu 2 porta 2 dodeljen je signal CLR, koji gasi sve izlaze ukoliko mu je vrednost „0“, tj uključuje kolo TLC59213 ukoliko je njegova vrednost „1“. Port 2 je stoga definisan na svim pinovima kao izlazni port, sa standardnom vrednošću „1“.

![](https://www.magazinmehatronika.com/wp-content/uploads/2022/04/tlc59213signali.jpg)

Da bi implementacija bila zanimljivija, mikrokontroler i u ovom primeru radi u lowPower režimu i pali se samo kada je potrebno promeniti stanje na diodnim kanalima. Da bi iz ovog režima izašao, koristi se standardno rešenje – interapt. Interapt rutina je vezana za prekidač koji je postavljen na Pinu 1 Porta 2, te je stoga samo ovaj pin definisan kao ulazni. Interapt rutina data je na kraju koda. Zbog ilustrativnosti, nakon klika prekidača, menja se šema sijanja LED kanala.

Posebno je napisana funkcija setLED(stanje,trajanje) koja osmobitnom binarnom vrednošću promenjive stanje, definiše novu šemu sijanja kanala, dok se u promenjivoj trajanje postavlja vrednost broja taktova nakon čega se diodni niz gasi. Na taj način je moguće odrediti vreme sijanja.

Kontrola struje kroz kanale vrši se otpornikom koji se povezuje na redno na diodni niz. Željena struja se može dobiti jednostavnom formulom I=(Vcc-Vl-Vce)/R, gde je Vcc napon napajanja diodnih nizova, Vl ukupni pad napona na diodama u jednom nizu i Vce je 1,6V napon kolektor-emiter na darlingtonu. U ovom primeru, da bi testirali rad, koristili smo Vcc=5V, obične led diode sa 2,9V padom napona u režimu rada i otpornike od R=220ohm. Struja koja je tekla u tom slučaju je svega 2,27 mA, što je dovoljno za prikaz rada, mada bi prava primena ovog drajvera bila za stotinak puta veće struje.