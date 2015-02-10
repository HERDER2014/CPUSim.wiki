##16bit CPU-Simulator - Anleitung ##
###Inhalt###
1. Systemanforderungen
2. Befehlssatz
3. Benutzung des Programms

***
###1. Systemanforderungen###
Um das Programm sinnvoll nutzen zu können, empfehlen wir mindestens einen **DualCore**-Prozessor.

***

###2. Befehlssatz###
**Erläuterungen**  
`x` = Hexadezimalwert  
`R` = (Wert in) Register  
`[R]` = (Wert an) Adresse des Wertes in Register  
`[x]` = (Wert an) Adresse des Hexadezimalwertes    

`mov x,y` - schreibt den Wert y in x
>mov R,x  
>mov R,[R]  
>mov R,[x]  
>mov [R],R  
>mov [x],R  
>mov R,R  
>mov R,[R+x] ()  
>mov [R+x],R  
   
`add x,y` - addiert die Werte x und y und schreibt das Ergebnis in x
>add R,x  
>add R,[R]  
>add R,[x]  
>add R,R  
  
`sub x,y` - subtrahiert den Wert y von x und schreibt das Ergebnis in x 
>sub R,x  
>sub R,[x]  
>sub R,[R]  
>sub R,R  
 
`mul x,y` - multipliziert die Werte x und y miteinander und schreibt das Ergebnis in x
>mul R,x  
>mul R,[x]  
>mul R,[R]  
>mul R,R  
  
`div x,y` - dividiert den Wert y durch x und schreibt das Ergebnis in x
>div R,x  
>div R,[x]  
>div R,[R]  
>div R,R
  
`mod x,y` - dividiert den Wert y durch x und schreibt den Rest in x  
>mod R,x ()  
>mod R,[x] ()  
>mod R,[R] ()  
>mod R,R ()  

`cmp x,y` - vergleicht die Werte x und y miteinander und setzt in folgenden Fällen ein "Flag"  
x = y - setzt 'Z'-Flag  
x < y - setzt 'S'-Flag  
> cmp R,x  

`jmp x`
>jmp [R]
>jmp [x]
>jmp lbl
***
###3. Bedienung des Programms###
