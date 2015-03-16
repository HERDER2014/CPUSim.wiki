##16bit CPU-Simulator - Anleitung ##
###Inhalt###
1. Systemanforderungen
2. Befehlssatz
3. Programmfunktionen  
4. Problembehebung  

***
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

**Verschiebungsbefehle**
>`mov a,b` - schreibt den Wert y in x  
>>mov R,x 
>>mov R,[R]  
>>mov R,[x]  
>>mov [R],R  
>>mov [x],R  
>>mov R,R  
>>mov R,[R+x]    
>>mov [R+x],R  
>>movb[x],R (schreibt den Wert als Byte)  
>>movw[x],R (schreibt den Wert als Word, standardmäßig bei mov)  
   
**Rechenoperationen**  
>`add a,b` - addiert die Werte a und b und schreibt das Ergebnis in a  
>>add R,x  
>>add R,[R]  
>>add R,[x]  
>>add R,R  
>  
>`sub a,b` - subtrahiert den Wert b von a und schreibt das Ergebnis in a   
>>sub R,x  
>>sub R,[x]  
>>sub R,[R]  
>>sub R,R  
>
>`mul a,b` - multipliziert die Werte a und b miteinander und schreibt das Ergebnis in a  
>>mul R,x  
>>mul R,[x]  
>>mul R,[R]  
>>mul R,R  
>  
>`div a,b` - dividiert den Wert b durch a und schreibt das Ergebnis in a  
>>div R,x  
>>div R,[x]  
>>div R,[R]  
>>div R,R
>  
>`mod a,b` - dividiert den Wert b durch a und schreibt den Rest in a  
>>mod R,x  
>>mod R,[x]  
>>mod R,[R]  
>>mod R,R  
>
>`inc a` - erhöht den Wert von a  
>>inc R  
>
>`dec a` - verringert den Wert von a  
>>dec R  

**Vergleiche**  
>`cmp a,b` - vergleicht die Werte a und b miteinander und setzt in folgenden Fällen ein "Flag"  
>a = b - setzt 'Z'-Flag  
>a < b - setzt 'S'-Flag  
>> cmp R,x  
>> cmp R,R  

**Sprungbefehle**  
>`jmp a` - unbedingter Sprung: springt zu Adresse a  
>>jmp [R]  
>>jmp [x]  
>>jmp lbl  
>
>`js a` - bedingter Sprung: wenn S-Flag gesetzt, springe zu Adresse a  
>>js lbl  
>>js [x]  
>>js [R]  
>
>`jns a` - bedingter Sprung: wenn S-Flag nicht gesetzt, springe zu Adresse a  
>>jns lbl  
>>jns [x]  
>>jns [R]  
>
>`jz a` - bedingter Sprung: wenn Z-Flag gesetzt, springe zu Adresse a  
>>jz lbl  
>>jz [x]  
>>jz [R]  
>
>`jnz a` - bedingter Sprung: wenn Z-Flag nicht gesetzt, springe zu Adresse a    
>>jnz lbl  
>>jnz [x]  
>>jnz [R]  
>
>`je a` - bedingter Sprung: äquivalent zu jz 
>>je lbl  
>>je [x]  
>>je [R]  
>
>`jne a` - bedingter Sprung: äquivalent zu jnz 
>>jne lbl  
>>jne [x]  
>>jne [R]  
>
>`jo a` - bedingter Sprung: wenn O-Flag (overflow) gesetzt, springe zu Adresse a 
>>jo lbl  
>>jo [x]  
>>jo [R]   
>
>`jno a` - bedingter Sprung: wenn O-Flag (overflow) nicht gesetzt, springe zu Adresse a 
>>jno lbl  
>>jno [x]  
>>jno [R]  
>
>`jk a` - bedingter Sprung: wenn K-Flag (overflow) gesetzt, springe zu Adresse a 
>>jo lbl  
>>jo [x]  
>>jo [R]   
>
>`jnk a` - bedingter Sprung: wenn K-Flag nicht gesetzt, springe zu Adresse a 
>>jno lbl  
>>jno [x]  
>>jno [R]  
>
>`call a` - Aufruf einer im Operanden angegebenen Unterroutine: speichert die Adresse nach dem CALL-Befehl auf dem Stack ab und springt in das Unterprogramm a, das durch `ret` beendet werden kann
>>call [x]  
>>call [R]  
>>call lbl  
>
>>`ret` - beendet die Unterroutine und fährt an der im Stack abgelegten Adresse fort

**Stackbefehle**
>`push a` - legt den Wert a im RAM auf dem Stack ab  
>>push R  
>>push x  
>
>`pop a` - löscht den Top-Wert des Stacks (mit Parameter a: und gibt ihn in a aus)
>>pop  
>>pop R  

**Logische Befehle**
>`not a` - NICHT-Verknüpfung
>>not R  
>
>`and a,b` - UND-Verknüpfung
>>and R,x  
>>and R,R  
>
>`or a,b` - ODER-Verknüpfung
>>or R,x  
>>or R,R 
> 
>`xor a,b` - XODER-Verknüpfung
>>xor R,x  
>>xor R,R  

**Ein- und Ausgabebefehle**  
>`IN a` - Eingabe eines Tastaturbefehls  
>>IN R  
>  
>`OUT a` - Ausgabe über den Video-RAM   
>>OUT R  
>>OUT x  
  
**Sonstige Befehle**  
>`lbl:` - erstellt eine Sprungmarke, zu der bspw. mit `jmp lbl` gesprungen werden  
>`db` - speichert einen Byte an der aktuellen Adresse des Instruction Pointers (drop byte)
>`ckb` - löscht alle Tastatureingaben im Zwischenspeicher (clear keyboard buffer)  

>`;#RAM: [WERT]` - beeinflusst die Größe des RAM (Wert als Hexadezimal)  
>`;#VRAM: [WERT]` - beeinflusst die Größe des VRAM (Wert als Hexadezimalzahl)  
>`;#CLOCK: [WERT]` - beeinflusst die Taktung   
>`;#CLOCKUNIT: [Hz,KHz,KHz,max]` - beeinflusst die Einheit der Taktung  

***  
###3. Programmfunktionen###
**Programm assemblieren und starten**  
Assembliere das Programm per Mausklick auf `Assemble`. 
Um es zu starten, hast Du mehrere Möglichkeiten:   
`Run` - das Programm wird ohne Verzögerung ausgeführt  
`Step` - führt einen Programmschritt aus  
`Step Over` - folgt als nächster Programmschritt CALL, so wird das Programm so lange ausgeführt, bis RET erreicht wird (= Unterfunktion wird ausgeführt)

**Bedeutung der Zellen-Markierungen im RAM**  
Markierungen geben Positionen von Pointer im RAM an:  
gelbe Zelle - Instruction-Pointer  
blaue Zelle - Base-Pointer  
dunkelgrüne Zelle - Stack-Pointer  
hellgrüne Zelle - Video-Pointer  
rosa Zelle - Zelle, auf den sich der momentane Programmschritt bezieht    

**Größe des (V-)RAM ändern**  
Wähle im Menü `Options` aus.  
Um die Größe des RAM zu ändern, ändere den Wert (in Byte) hinter `RAM Size`. Um die Größe des V-RAM zu ändern, ändere den Wert (in Byte) hinter `V-RAM Size`. Die Änderung wird mit der nächsten Assemblierung aktiv.  

**Nummerales System ändern (Hexadezimal <-> Dezimal)**  
Wähle im Menü `Options` aus.  
Ändere das System per Klick auf `Hexadecimal` auf ein hexadezimales oder wahlweise per Klick auf `Decimal` auf ein dezimales. Beachte, dass die Änderung lediglich Auswirkungen auf die Werte im Code hat, jedoch NICHT auf die der Registeranzeige: Registerwerte werden weiterhin als Hexadezimalzahl angezeigt.  

**Breakpoint setzen**  
Sollte ein Programm nicht wie gewünscht funktionieren, kann das Setzen eines sogenannten Breakpoints bei der Suche nach dem Fehler helfen. Dabei stoppt das Programm automatisch an der gewünschten Stelle, um beispielsweise Werte im RAM auszulesen.  
Setze einen Breakpoint, indem Du auf die entsprechende Zeilennummer klickst. Die rote Färbung sowie die rote Markierung vor der Zeilennummer markieren den Breakpoint. Es ist möglich, auch mehrere Breakpoints innerhalb eines Programms zu setzen.  

**Taktfrequenz bei der Ausführung ändern**  
Nach der Assemblierung des Programms besteht die Möglichkeit, auf die Ausführungsgeschwindigkeit Einfluss zu nehmen. Mit der Einstellung `max` läuft das Programm mit der höchstmöglichen Geschwindigkeit ab. Andernfalls findet die angebenene Geschwindigkeit Verwendung.  

**Suchen**  
Verwende die Suchfunktion, um bei längerem Code schnell die gewünschte Stelle zu finden. Drücke `Strg` + `F`, um die Suchfunktion aufzurufen (oder alternativ über das Menü per `Edit` und `Find ...`).  
Um nur ganze Wörter zu suchen, setze einen Haken vor `Whole words only`. Für die Beachtung von Groß- und Kleinschreibung setze einen Haken vor `Case sensititve`. Um die gesamte Datei zu durchsuchen und nicht bei der momentanen Zeile zu beginnen, setze einen Haken vor "Search entire file".  

**Video-RAM-Ausgabe anzeigen**  
Öffne das Fenster mit der Video-RAM-Ausgabe per Klick auf `Show Screen`. Sollten Werte im Video-RAM-Bereich gespeichert sein, so werden diese hier ausgegeben.  

**Speichern und Öffnen**  
Speichere den Code über `File` und `Save` bzw. `Save As ...` in der Menüleiste. Du kannst ihn bei einer späteren Sitzung wieder mit `Open ...` öffnen.  

***  

###4. Problembehebung  

**Fehlermeldungen**  
`Wrong Number of Operands`  
Die Anzahl der Operanden der Funktion stimmen nicht mit der erwarteten überein. Überprüfe die Syntax des verwendeten Befehls.  

`Invalid Operands`  
Die verwendeten Operanden des Befehls sind ungültig und dürfen nicht in dieser Form benutzt werden. Überprüfe die Anforderungen an die Operanden des jeweiligen Befehls.  

**FAQ**  

1. `mov` in RAM überschreibt Bytes bei der Bildschirmausgabe.  
A: `mov` schreibt standardmäßig ein Word, benutze `movb` um ein Überschreiben zu verhindern.  

2. Wo liegt der Unterschied zwischen den einzelnen Registern?  
A: AX (gesamt) - ganzes Register wird benutzt  
AL (low) - hinterer Teil des Registers wird benutzt    
AH (high) - vorderer Teil des Registers wird benutzt    