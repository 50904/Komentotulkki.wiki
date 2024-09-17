# Windows-komentotulkki
Windows-järjestelmässä voidaan suorittaa käyttöjärjestelmän komentoja komentotulkin avulla. Komennot muistuttavat pitkälti vanhoja **DOS**käyttöjärjestelmän (Disk Operating System) komentoja. Tästä syystä puhutaan usein DOS-komennoista.

# PowerShell-tulkki
Nykyisin Windows-käyttöjärjestelmän mukaan tulee oma ohjelmoitikieli, jonka on tarkoitus korvata vanhempi komentotulkki, josta puuttuvat kunnolliset ohjelmarakenteet, kuten silmukat. PowerShell on tarkoitettu kometojen suorittamiseen automatisointiin ja siinä voi halutessaan käyttää varsinaisten PowerShell-kometojen sijaan tutumipia DOS- tai Linux-kometoja.

| CMD/DOS | PowerShell | Linux | Tarkoitus |
|---|---|---|---|
md | mkdir | mkdir | Luo uuden hakemiston esim. `md libraries`
cd | Set-Location | cd | Vaihtaa hakemistoa, esim. `cd C:\Users\Adm` `.` on nykyinen hakemisto, `..` ylemmän tason hakemisto. 
rd | Remove-Item | rmdir | Poistaa hakemiston, esim. `rd huuhaa`
dir | Get-ChildItem | ls | Näyttää hakemiston sisällön, esim `dir C:\Users\Adm\Pictures`
type | Get-Content | Cat | Tulostaa tekstitiedostojen sisällön, esim `type requirements.txt`
copy | Copy-Item | cp | Kopioi tiedoston toiseen hakemistoon, esim. `Copy requirements.txt C:\Varmistukset\requirements.old`
del | Remove-Item | rm | Poistaa tiedoston, esim. `del requirements.txt`

> ⚠️ : Samasta PowerShell komentosovelmasta (Commandlet) saattaa olla useita aliaksia.
Esimerkiksi Remove-Item poistaa sekä hakemistoja, että tiedostoja. Siksi siihen on tehty aliakset sekä tiedoston, että hakemiston poistamista varten. Alukperäisessä DOS-käyttöjärjestelmässä tarvittiin erilliset kommennot tiedoston ja kansion poistamiseen. 

> 💡 : PowerShell mahdollistaa myös CMD-kometojen ja ohjelmien suorittamisen `&`-merkin avulla, esim. `&Excel` tai `&Excel.exe` käynnistää Excel-sovelluksen.

## Ohjausmerkit
Komentotulkissa, PowerShell-scripteissä ja Linux-terminaalissa käytetään ohjausmerkkejä. Ne ilmenevät seuraavasta taulukosta

| Symboli | Suomi | Ruotsi | Englanti | Käyttötarkoitus |
|---|---|---|---|---|
&#124; | Putki(tus) | Pipe(line) | Komennon tulosten ohjaaminen seuraavalle komennolle 
`>` | uudelleen ohjaus | redirect | Komennon tulosten ohjaaminen tiedostoon

Tarkempia ohjeita PowerShell-skriptien kirjoittamisesta löytyy
https://github.com/MikaVainio/Powershell/wiki

