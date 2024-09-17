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

| Symboli | Suomi | Englanti | Käyttötarkoitus |
|---|---|---|---|
&#124; | putki(tus) | pipe(line) | komennon tulosten ohjaaminen seuraavalle komennolle 
`>` | uudelleen ohjaus | redirect | komennon tulosten ohjaaminen tiedostoon
`<` | tiedoston luku | read | komennon syötteen lukeminen tiedostoista (ei toimi kaikkien komentojen yhteydessä)
`.` | nykyinen hakemisto | current directory | viitataan siihen hakemistoon, jossa ollaan. Tarvitaan esim. `.ps1`-tiedostojen ajamiseen, esim. `.\Activate.ps1`
`..` | isäntähakemisto | parent directory | käytetään siirryttäessä ylemmän tason hakemistoon `cd ..`
`~` | kotihakemisto | home directory | Windows: käyttäjän profiilipolku, Linux käyttäjän Home-kansio
`$` | dollari | dollar | muuttujan tunniste, esim. `$FileName`
`&` | et-merkki | and sign | ulkoisten ohjelmien suoritus, esim. `& Notepad.exe`
`/` | kauttaviiva | slash | Hakemistoerotin Linux ja htlm-ohjelmointi, DOS-kometojen valitsimet
`\` | Kenoviiva | backslash | Hakemistoerotin Windows 

> :reminder_ribbon: Graafisessa käyttöliittymmässä hakemistoja (directory) kutsutaan kansioiksi (folder). Ohjelmien dokumentaatiossa pitäisi käyttää kansio-termiä vain käyttöliittymästä puhuttaessa ja hakemisto-termiä muualla.


Tarkempia ohjeita PowerShell-skriptien kirjoittamisesta löytyy
https://github.com/MikaVainio/Powershell/wiki

