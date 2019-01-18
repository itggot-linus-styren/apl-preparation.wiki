# Beskrivning
Ett projekt baserat på Arduino för att kunna styra ett värmeelement så en viss temperatur kan uppnås för SLA skrivare.

# Språk
C-baserat

# Utvecklingsdagbok
2019-01-12: Beräknade koeffecienter för Steinhart-Hart ekvationen som används för att beräkna temperatur från en resistans. Jag behövde 3 kända temperaturer och mätte då resistansen:
Kokande vatten är ungefär 100 grader
![](https://raw.githubusercontent.com/itggot-linus-styren/apl-preparation/wiki-images/IMG_20190112_174351.jpg)

Vatten med is utomhus är ungefär 0 grader
![](https://raw.githubusercontent.com/itggot-linus-styren/apl-preparation/wiki-images/IMG_20190112_174208.jpg)

Kroppstemperaturen är ungefär 37 grader

2019-01-14: Testade styra värmeelement från Arduino. Det funkar bra men viktigt att använda tjockare ledare som tål högre effekt. Nästa steg är att koppla in nätdel som kan ge 20A.
![](https://raw.githubusercontent.com/itggot-linus-styren/apl-preparation/wiki-images/IMG_20190114_134914.jpg)

2019-01-17: Nätdel inkopplad och bytte från IRF510 till en BUZ12 för att ge högre effekt. BC547 transistor verkar ha lite problem med rise time om man har mosfet inkopplad. Bättre lösningen kan vara att bygga en high-side transistorsteg med P-kanal mosfet istället.
![](https://raw.githubusercontent.com/itggot-linus-styren/apl-preparation/wiki-images/IMG_20190117_224247.jpg)