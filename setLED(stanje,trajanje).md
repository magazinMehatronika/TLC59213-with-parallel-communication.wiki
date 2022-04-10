Posebno je napisana funkcija setLED(stanje,trajanje) koja osmobitnom binarnom vrednošću promenjive stanje, definiše novu šemu sijanja kanala, dok se u promenjivoj trajanje postavlja vrednost broja taktova nakon čega se diodni niz gasi. Na taj način je moguće odrediti vreme sijanja.

```C 
void setLED (unsigned int buffer, unsigned long duration)   // SetLED (LED output, duration) function
{

    P2OUT |= BIT2;                          // CLR high
    __delay_cycles(50);
    P1OUT |= buffer;                        // Data set
    __delay_cycles(50);
    P2OUT |= BIT0;                          // CLK high
    __delay_cycles(50);


    P2OUT &= ~BIT0;                          // CLK low
    __delay_cycles(50);
    P1OUT = 0x00;                          // Data clear
    __delay_cycles(50);

       while ((duration--)>0)
        __delay_cycles(1);

    P2OUT &= ~BIT2;                          // CLR low
   __delay_cycles(50);
}
