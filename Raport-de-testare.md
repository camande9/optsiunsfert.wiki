<table>
<tr>
<td align="center">
<b\>#
</td>
<td align="center">
  <b\>Test  
</td>
<td align="center">
   <b\>Secvența de operații
</td>
<td align="center">
    <b\>Rezultat așteptat
</td>
<td align="center">
    <b\>Validare
</td>
</tr>

<tr>
<td>1</td>
<td>
    Funcții de sistem: <b>afișarea datei și orei locale</b>.
</td>
<td>
    1. Rularea programului <br>
    2. Rostirea comenzii vocale "<b>say time</b>".

</td>
<td>
    Ora și data curente sunt afișate în formatul "dd-mm-yyyy hh:mm".
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>2</td>
<td>
    Funcții de sistem: <b>afișarea gradului de încărcare al bateriei</b>. (cu bateria în laptop)
</td>
<td>
    1. Rularea programului. <br>
    2. Rostirea comenzii vocale "<b>get battery status</b>".

</td>
<td>
    Gradul de încărcare al bateriei este afișat și este același cu cel indicat de sistem.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>3</td>
<td>
    Funcții de sistem: <b>afișarea gradului de încărcare al bateriei</b>. (fără baterie în laptop)
</td>
<td>
    1. Rularea programului. <br>
    2. Rostirea comenzii vocale "<b>get battery status</b>".

</td>
<td>
    Gradul de încărcare al bateriei este afișat și este același cu cel indicat de sistem.
</td>
<td>
    Nu
</td>
</tr>

<tr>
<td>4</td>
<td>
    Funcții de sistem: <b>afișarea conexiunii la Internet și a adresei IP</b>.
</td>
<td>
    1. Rularea programului. <br>
    2. Rostirea comenzii vocale "<b>connection</b>".

</td>
<td>
     Textul "Connected to <IP>" este afișat.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>5</td>
<td>
    Funcții de control aplicații: <b>deschidere o instanță File Manager</b>
</td>
<td>
    1. Rularea programului. <br>
    2. Rostirea comenzii vocale "<b>open file manager</b>".

</td>
<td>
    File Manager este deschis.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>6</td>
<td>
    Funcții de control aplicații: <b>deschidere două instanțe File Manager</b>
</td>
<td>
    1. Rularea programului. <br>
    2. Rostirea comenzii vocale "<b>open file manager</b>". <br>
3. Rostirea comenzii vocale "<b>open file manager</b>".

</td>
<td>
    Două aplicații File Manager sunt deschise.
</td>
<td>
    Nu
</td>
</tr>

<tr>
<td>7</td>
<td>
    Funcții de control aplicații: <b>deschiderea și închiderea aplicației File Manager</b>.
</td>
<td>
    1. Rularea programului. <br>
    2. Rostirea comenzii vocale "<b>open file manager</b>". <br>
3. Rostirea comenzii vocale "<b>close file manager</b>".

</td>
<td>
    Aplicația File Manager este deschisă, iar la rostirea celei de-a doua comenzi este închisă.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>8</td>
<td>
    Funcții de control aplicații: <b>închiderea aplicației File Manager</b>.
</td>
<td>
    1. Rularea programului. <br>
2. Rostirea comenzii vocale "<b>close file manager</b>".

</td>
<td>
    Nicio acțiune nu este executată și programul continuă să meargă fără erori.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>9</td>
<td>
    Funcții de control aplicații: <b>deschiderea unei instanțe a aplicației Music Player</b>.
</td>
<td>
    1. Rularea programului. <br>
2. Rostirea comenzii vocale "<b>open music player</b>".

</td>
<td>
    Aplicația Music Player este deschisă.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>10</td>
<td>
    Funcții de control aplicații: <b>deschiderea a două instanțe a aplicației Music Player</b>
</td>
<td>
    1. Rularea programului. <br>
    2. Rostirea comenzii vocale "<b>open music player</b>". <br>
3. Rostirea comenzii vocale "<b>open music player</b>".

</td>
<td>
    Două aplicații Music Player sunt deschise succesiv.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>11</td>
<td>
    Funcții de control aplicații: <b>deschiderea și închiderea aplicației Music Player</b>.
</td>
<td>
    1. Rularea programului. <br>
    2. Rostirea comenzii vocale "<b>open music player</b>". <br>
3. Rostirea comenzii vocale "<b>close music player</b>".

</td>
<td>
    Aplicația Music Player este deschisă, iar la rostirea celei de-a doua comenzi este închisă.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>12</td>
<td>
    Funcții de control aplicații: <b>închiderea aplicației Music Player</b>.
</td>
<td>
    1. Rularea programului. <br>
2. Rostirea comenzii vocale "<b>close music player</b>".

</td>
<td>
    Nicio acțiune nu este executată și programul continuă să meargă fără erori.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>13</td>
<td>
    Funcții de control aplicații: <b>deschiderea unui browser</b>.
</td>
<td>
    1. Rularea programului. <br>
2. Rostirea comenzii vocale "<b>open browser</b>".

</td>
<td>
    Firefox este deschis.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>14</td>
<td>
    Funcții de control aplicații: <b>deschiderea a două browsere</b>
</td>
<td>
    1. Rularea programului. <br>
    2. Rostirea comenzii vocale "<b>open browser</b>". <br>
3. Rostirea comenzii vocale "<b>open browser</b>".

</td>
<td>
    Două browsere sunt deschise succesiv.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>15</td>
<td>
    Funcții de control aplicații: <b>deschiderea și închiderea browserului</b>.
</td>
<td>
    1. Rularea programului. <br>
    2. Rostirea comenzii vocale "<b>open browser</b>". <br>
3. Rostirea comenzii vocale "<b>close browser</b>".

</td>
<td>
    Firefox este deschis, iar la rostirea celei de-a doua comenzi este închis.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>16</td>
<td>
    Funcții de control aplicații: <b>închiderea browserului</b>.
</td>
<td>
    1. Rularea programului. <br>
2. Rostirea comenzii vocale "<b>close browser</b>".

</td>
<td>
    Nicio acțiune nu este executată și programul continuă să meargă fără erori.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>17</td>
<td>
    Funcții de control aplicații: <b>deschiderea unui joc Solitaire</b>.
</td>
<td>
    1. Rularea programului. <br>
2. Rostirea comenzii vocale "<b>game</b>".

</td>
<td>
    Jocul Solitaire este deschis.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>18</td>
<td>
    Funcții de control aplicații: <b>deschiderea a doua jocuri Solitaire</b>.
</td>
<td>
    1. Rularea programului. <br>
2. Rostirea comenzii vocale "<b>game</b>". <br>
3. Rostirea comenzii vocale "<b>game</b>". <br>

</td>
<td>
    Doua jocuri Solitaire se deschid.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>19</td>
<td>
    Funcții de control aplicații: <b>deschiderea camerei web</b>.
</td>
<td>
    1. Rularea programului. <br>
2. Rostirea comenzii vocale "<b>picture</b>".

</td>
<td>
    Webcam-ul este deschis.
</td>
<td>
    Nu
</td>
</tr>

<tr>
<td>20</td>
<td>
    Funcții de control aplicații: <b>realizarea unei fotografii</b>.
</td>
<td>
    1. Rularea programului. <br>
2. Rostirea comenzii vocale "<b>take picture</b>".

</td>
<td>
    Fotografia este realizata.
</td>
<td>
    Nu
</td>
</tr>


<tr>
<td>21</td>
<td>
    Funcții de navigare pe internet: <b>vremea fara specificarea orasului</b>.
</td>
<td>
    1. Rularea programului. <br>
2. Rostirea comenzii vocale "<b>wheater</b>".

</td>
<td>
    Afisarea unui mesaj de notificare: "Please specify the city"
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>22</td>
<td>
    Funcții de navigare pe internet: <b>vremea in anumite orase</b>.
</td>
<td>
    1. Rularea programului. <br>
2. Rostirea comenzii vocale "<b>wheater "nume_oras"</b>".

</td>
<td>
    Afisare stare vreme pentru orasul respectiv.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>23</td>
<td>
    Funcții de navigare pe internet: <b>autentificare email si numarul de email-uri din inbox</b>.
</td>
<td>
    1. Rularea programului. <br>
2. Rostirea comenzii vocale "<b>get inbox</b>".

</td>
<td>
    Autentificare reusita si afisarea numarului de email-uri din inbox.
</td>
<td>
    Nu
</td>
</tr>

<tr>
<td>24</td>
<td>
    Funcții de navigare pe internet: <b>redarea unui videoclip pe youtube dintr-o lista prestabilita</b>.
</td>
<td>
    1. Rularea programului. <br>
2. Rostirea comenzii vocale "<b>song number</b>", unde song_number există.

</td>
<td>
    Redarea unui videoclip.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>25</td>
<td>
    Funcții de navigare pe internet: <b>redarea unui videoclip pe youtube dintr-o lista prestabilita cu specificarea numarului videoclipului</b>.
</td>
<td>
    1. Rularea programului. <br>
2. Rostirea comenzii vocale "<b>song number "numar_videoclip"</b>".

</td>
<td>
    Redarea unui videoclip.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>26</td>
<td>
    Funcții de control aplicații: <b>deschiderea unei instanțe a aplicației Image Viewer.</b>
</td>
<td>
    1. Rularea programului. <br>
2. Rostirea comenzii vocale "<b>open image viewer</b>".

</td>
<td>
    O instanta a aplicatiei Image Viewer este deschisa.
</td>
<td>
    Nu
</td>
</tr>

<tr>
<td>27</td>
<td>
    Funcții de control aplicații: <b>deschiderea a două instanțe a aplicației Image Viewer.</b>
</td>
<td>
    1. Rularea programului. <br>
2. Rostirea comenzii vocale "<b>open image viewer</b>". <br>
3. Rostirea comenzii vocale "<b>open image viewer</b>".

</td>
<td>
    Doua aplicatii Image Viewer sunt deschise succesiv.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>28</td>
<td>
    Funcții de control aplicații: <b>deschiderea si inchiderea a aplicației Image Viewer.</b>
</td>
<td>
    1. Rularea programului. <br>
2. Rostirea comenzii vocale "<b>open image viewer</b>". <br>
3. Rostirea comenzii vocale "<b>close image viewer</b>".

</td>
<td>
    Aplicația Image Viewer este deschisă, iar la rostirea celei de-a doua comenzi este închisă.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>29</td>
<td>
    Funcții de control aplicații: <b>inchiderea aplicației Image Viewer.</b>
</td>
<td>
    1. Rularea programului. <br>
2. Rostirea comenzii vocale "<b>close image viewer</b>".

</td>
<td>
    Nicio acțiune nu este executată și programul continuă să meargă fără erori.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>30</td>
<td>
    Funcții de navigare pe internet: <b>preluare nume prieteni din contul de facebook</b>.
</td>
<td>
    1. Rularea programului. <br>
2. Rostirea comenzii vocale "<b>get facebook friends</b>".

</td>
<td>
    Afisare numelor tuturor prietenilor de pe facebook.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>31</td>
<td>
    Funcții de navigare pe internet: <b>preluare link-uri fotografii din propriul cont de facebook</b>.
</td>
<td>
    1. Rularea programului. <br>
2. Rostirea comenzii vocale "<b>get my facebook photos</b>".

</td>
<td>
    Afisare link-uri ale pozelor din contul de facebook.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>32</td>
<td>
    Funcții de navigare pe internet: <b>preluare nume si link-ul fotografiei de profil din propriul cont de facebook</b>.
</td>
<td>
    1. Rularea programului. <br>
2. Rostirea comenzii vocale "<b>get my facebook details</b>".

</td>
<td>
    Afisare nume si link fotografie din contul de facebook.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>33</td>
<td>
    Funcții de control aplicatii: <b>deschiderea calculatorului</b>.
</td>
<td>
    1. Rularea programului. <br>
2. Rostirea comenzii vocale "<b>calculus</b>".

</td>
<td>
    Deschidere calculator.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>34</td>
<td>
    Funcții de control aplicatii: <b>deschiderea calendar</b>.
</td>
<td>
    1. Rularea programului. <br>
2. Rostirea comenzii vocale "<b>calendar</b>".

</td>
<td>
    Deschidere calendar.
</td>
<td>
    Nu
</td>
</tr>

<tr>
<td>35</td>
<td>
    Nicio comandă vocală nu este introdusă timp de 5 minute.
</td>
<td>
    Rularea programului fără rostirea unei comenzi vocale timp de 5 minute.
</td>
<td>
    Nicio comanda nu este executată.
</td>
<td>
    Da
</td>
</tr>

<tr>
<td>36</td>
<td>
    Rostirea unei comenzi care nu exista.
</td>
<td>
    1. Rularea programului. <br>
2. Rostirea comenzii vocale "<b>blabla</b>".

</td>
<td>
    Nu este afișat niciun output.
</td>
<td>
    Nu
</td>
</tr>

<tr>
<td>37</td>
<td>
    Funcții de navigare pe internet: <b>redarea unui videoclip pe youtube dintr-o lista prestabilita</b>.
</td>
<td>
    1. Rularea programului. <br>
2. Rostirea comenzii vocale "<b>song_number</b>", unde song_number nu există.

</td>
<td>
    Nu este luată nicio acțiune.
</td>
<td>
    Da
</td>
</tr>

</table>
<html>


