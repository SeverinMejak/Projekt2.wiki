#Aplikacija kot projekt

Aplikacija je projekt pri predmetu Programiranje 2 v drugem letniku Fakultete za matematiko in fiziko Univerze v Ljubljani. Pri ustvarjanju sodelujeva Julija Tominc in Severin Mejak pod mentorstvom prof. dr. Andreja Bauerja.

#O aplikaciji

Aplikacija je napisana v programskem jeziku Java. Sestoji iz razredov GlavniZacasni.java , Slika.java, Predvajaj.java in NaloziSliko.java.

##GlavniZacasni

Začasni zato, ker ga nameravamo še spremeniti. Glavni program, ki implementira tudi grafični vmesnik ter pokliče ostale razrede.

##Slika

Razred v katerem je definirana metoda, ki ustvari novo okno, kjer prikaže sliko, ki smo jo izbrali z opcijo "Odpri".

##Predvajaj

Razred, v katerem je definirana metoda, ki naredi vlakno. Vlakno potem izvaja metodo, ki sprejme seznam seznamov, kjer je seznam iz seznama sestavljen iz trojice, ki določa jakost rdeče, modre in zelene barve v pixlu. Vsaki barvi in njeni intenziteti priredi instrument in višino. Nato se sprehodi po seznamu seznamov in za vsak seznam zaigra.

##NaloziSliko

Razred, kjer je definirana metoda, ki sliko pretvori v seznam seznamov z metodo getRGB. Nato ima dve možnosti (ki jih nadziramo z parametrom int n, ki ga podamo metodi); prva možnost je, da seznam pusti na miru in ga vrne, druga pa je, da ga spremeni. 
Prva možnost je taka, da se gre po pixlih po vsaki vrstici od leve proti desni, druga pa, da se gre v sklenjeni krivulji, ki začne v levem zgornjem kotu, gre naravnost navzdol, nato v desnem stolpcu gor itd.