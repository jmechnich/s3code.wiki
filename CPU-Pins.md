|Pin    | F1     | F2     | Level | Remarks |
|------:|--------|--------|-------|---------|
|1-27   | __A1-A23__ |        | High  | __A1-A20__ connected, A21-A23 not used |
|30-48  | __D15-D1__ |        | High  | All connected |
|49     | /CTS3  | SPRXD  | High  | Not used |
|50     | __/CD1__   | L1SY1  | High  | Not used |
|51     | __/CTS1__  | L1GR   | High  | Not used |
|52     | __RXD1__   | L1RXD  | High  | RXD1 Midi & Keyboard Data Bus |
|53     | __RXD2__   | PA0    | High  | RXD2 Midi & Keyboard Data Bus |
|54     | __TXD2__   | PA1    | Float | TXD2 Midi & Keyboard Data Bus |
|55     | RCLK2  | __PA2__    | Float | Clock Calendar SCLK |
|56     | TLCK2  | __PA3__    | Float | Clock Calendar I/O |
|58     | /CTS2  | __PA4__    | High  | EEPROM CS |
|59     | /RTS2  | __PA5__    | High  | EEPROM SK |
|60     | /CD2   | __PA6__    | High  | EEPROM Data In |
|61     | SDS2   | __PA7__    | High  | EEPROM Data Out |
|63     | RXD3   | __PA8__    | N.C.  | |
|64     | TXD3   | __PA9__    | N.C.  | |
|65     | RCLK3  | __PA10__   | Float | __RES__ |
|66     | TCLK3  | __PA11__   | High  | __DREV__ |
|68     |        | __PA12__   | Float | Clock Calendar RST |
|69     | __/DREQ__  | PA13   | High  | Floppy Controller DMA |
|70     | __/DACK__  | PA14   | High  | Floppy Controller DACK |
|71     | __/DONE__  | PA15   | High  | Floppy Controller TC |
|72     | /FRZ   |        | High  | Not used |
|73     | DISCPU |        | High  | Not used |
|74     | BUSW   |        | High  | Not used |
|77     | /CD3   | SPCLK  | High  | __GREV__ |
|78     | /RTS3  | SPTXD  | N.C.  | |
|79     | __/RTS1__  | L1RQ   | N.C.  | |
|80     | __TXD1__   | L1TXD  | Float | TXD1 Midi & Keyboard Data Bus |
|81     | __TCLK1__  | L1SY0  | N.C.  | |
|82     | __RCLK1__  | L1CLK  | N.C.  | |
|85     | __/DTACK__ |        | High  | __/DTACK__ |
|86     | /BCLR  |        | High  | Not used |
|87     | /BG    |        | High  | Not used |
|88     | /BGACK |        | High  | Not used |
|90     | /BR    |        | High  | Not used |
|91     | __/HALT__  |        | High  | Power-on circuit |
|92     | __/RESET__ |        | High  | Power-on circuit |
|93     | /AVEC  | /IOUT0 | High  | Not used |
|94     | /BERR  |        | High  | Not used |
|95     | /IPL2  | __/IRQ7__  | High  | Not used |
|96     | /IPL1  | __/IRQ6__  | High  | Not used |
|97     | /IPL0  | __/IRQ1__  | High  | Not used |
|98     | __CLK0__   |        | Float | __CLK0__, Floppy, RAM
|100    | __EXTAL__  |        | Low   | 16 MHz System Clock |
|101    | __XTAL__   |        | Low   | 16 MHz System Clock |
|103    | __R//W__   |        | High  | /WR,/RD Floppy Controller |
|104    | __/AS__    |        | High  | __/AS__ RAM, Floppy Controller |
|105    | __/LDS__   | /DS    | High  | __/LDS__ |
|106    | __/UDS__   | A0     | High  | __/UDS__ |
|108    | /IACK7 | __PB0__    | Float | IC45 B7 -> __ACK__ |
|109    | /IACK6 | __PB1__    | Float | D1,D2 Midi & Keyboard Data Bus |
|110    | /IACK1 | __PB2__    | Float | IC57-B Q -> __A/D1__ __A/D2__ |
|111    | TIN1   | __PB3__    | Float | YSC LCD Controller Data Bus |
|113    | /TOUT1 | __PB4__    | N.C.  | |
|114    | TIN2   | __PB5__    | Float | __SYNR__ |
|115    | __/TOU2__  | PB6    | N.C.  | |
|117    | /WDOG  | __PB7__    | High  | VLCO LCD Controller Data Bus |
|118    |        | __PB8__    | High  | Floppy Controller IRQ |
|119    |        | __PB9__    | High  | __/DAV__ |
|120    |        | __PB10__   | High  | IC9-A Q -> __A/D1__ __A/D2__ |
|121    |        | __PB11__   | High  | __INT__ |
|122    | IAC    |        | N.C.  | |
|123    | /RMC   | /IOUT1 | N.C.  | |
|124    | __/CS3__   |        | Float | __/CS3__ |
|125    | __/CS2__   |        | Float | __/CS2__ |
|127    | __/CS1__   |        | Float | __/CS1__ RAM |
|128    | __/CS0__   | /IOUT2 | Float | __/CS0__ ROM |
|129    | FC2    |        | High  | Not used |
|130    | FC1    |        | High  | Not used |
|132    | FC0    |        | High  | Not used |
