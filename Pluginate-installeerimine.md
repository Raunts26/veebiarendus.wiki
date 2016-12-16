Kuna enamus asju sai lahendatud pluginatega siis kirjeldame protsesse plugina paigaldamisel. Osad pluginad olid lihtsalt "Enable" ja asi funkas.

## Contact form 7
1. Plugina paigaldamine oli suht lihtne, peale tõmbamine ja enable.
2. Menüüsse tekkis "Contact"
3. Contacti all tuli luua uus vorm, seal sai sättida paika mida soovitakse
4. Valisime nimi, email, teema, sisu ja captcha. 
5. Kopeerisime shortcode
6. Lõime uue lehe "Kontakt"
7. Pastesime shortcode Kontakt lehele
8. Oligi olemas!
![](http://i.imgur.com/FBaBCeR.png)

## Favicon
1. Algselt oli plaan realfaviicongeneratoriga peale panna ilma pluginata, kuid avastasime, et Wordpressil plugin realfaviiconi jaoks täitsa olemas.
2. Pluginale enable ja tekkis "Appearance" alla "Favicon"
3. Seal panime faviconi mida soovisime
4. Täitsime ära iOS, Android, WP, Chrome, Safari jms nõuded endale sobivaks
5. Faviicon oligi peal!

![](http://i.imgur.com/0JBEhRn.png)

## Google XML Sitemaps
1. Sellega oli meeletult raske
2. Tõmbasime peale, panime enable
3. Oligi olemas!

![](http://i.imgur.com/LvATqfP.png)

## UpdraftPlus
1. Tegemist on backup pluginaga
2. Peale enablemist tuli minna Settings
3. Settingute alt uuesti Settings
4. Määrasime DB ja failide backupimise kord kuus
5. Asukohaks Google Drive
6. Läksin Google API kodulehele
7. Määrasin projekti nime jms
8. Valisin Drive API
9. Määrasin enda andmed Credentsialsi OAuth consent screenil (Email, URL)
10. Lõin OAuth credentsialsi
11. Valisin Web Application
12. Nime alla panin "UpdraftPlus" - Nimi peab olema üksühele, muidu ei tööta! (genereerib key selle järgi)
13. Seejärel tuli võtta URL Updrafti pluginast ja määrata see javascript originisse (http://veebiarendus.codeloops.ee/wp-admin/options-general.php?action=updraftmethod-googledrive-auth)
14. Create ja saime võtmed
15. Võtmed määrasime pluginasse
16. Backup olemas!

![](http://i.imgur.com/nYItWcG.png)

## Responsive kujundus, galerii ja kohanduvad pildid
Responsive kujundus tuli kaasa koos WP teemaga, selle installimist pikemalt kirjeldama ei hakka. Valitud teema kannab nime Ultra ([Link](https://wordpress.org/themes/ultra/)). 

Full screen
![](http://imgur.com/RFt6p6L.png)

Vähendatud ruumiga
![](http://imgur.com/e905IRj.png)

Vähendatud ruumiga menüü
![](http://imgur.com/HLwKYju.png)

Mobiilivaade
![](http://imgur.com/R2TOZGW.png)

Galerii jaoks sai tõmmatud pluginate library’st „Ape Gallery“ plugin. Peale selle aktiveerimist tekkis meil vasakpoolsesse admini menüüsse sellenimeline nupuke.

![](http://imgur.com/bAZdDlP.png)

Avades mainitud lehe, saime edasi luua uue galerii, kus sai muuta galerii välimust jne.

![](http://imgur.com/muI2ydS.png)

![](http://imgur.com/KkyOPHL.png)

Galeriisse piltide lisamiseks, tuleb navigeerida Gallery Resource nupukese alla, kus avaneb tavaline WordPressi galerii aken, millega saab meie uuele galeriile pilte lisada. Hiljem sai lisatud uus nupp meie peamenüüsse, millega saab ligi äsja loodud galeriisse.

![](http://imgur.com/DM7iaVk.png)

![](http://imgur.com/AhUKEmh.png)

![](http://imgur.com/YPO2MJH.png)

![](http://imgur.com/xLM8pYV.png)

## Näidissisu
Meie veebilehel on staatiline avaleht. Lisaks genereerisime enda veebilehele Lorem ipsum teksti, millega tegime 5 blogipostitust ning ajaloo lehekülje. Samuti on olemas kontaktivorm ning üks katsetus teha pildipostitus. 

Avaleht
![](http://imgur.com/RFt6p6L.png)

Lorem ipsum blogipostitused
![](http://imgur.com/VluKnXC.png)

Kontaktivorm
![](http://imgur.com/UFKa1Af.png)

## Post type
Lisasime oma veebilehele plugina nimega RatingWidget, mis annab meile võimaluse lisada tähesüsteemi põhiselt hindamise funktsioon. Peale selle aktiveerimist tekkis samuti meie vasakpoolsesse adminipaneeli nupuke RatingWidget, millega saab ligi antud plugina olulisematele seadmetele. 

![](http://imgur.com/vTEHRwQ.png)

Sealt leiab Live Previewi, millega on kõik muudatused sulle kohe nähtavad, enne muudatuste sisseviimiseks. On olemas funktsioon, kus saab muuta näiteks tähtede arvu, värvi, suurust ja teksti, mis selle pluginaga kaasas käib. Samuti saab sorteerida selle kuvamist kindlate kategooriate järgi. 

![](http://imgur.com/J2BSF4y.png)

![](http://imgur.com/n8WWIh0.png)

Navigeerides meie Pages menüü alla, saab ka igal lehel eraldi muuta selle ilmumist. Näiteks oli ka meie staatilisel kodulehel see tähesüsteem küljes, kuid mille me eemaldasime.

![](http://imgur.com/RxqluMR.png)

Hetkel on tähesüsteem nähtav ainult erinevatel blogipostitustel.

![](http://imgur.com/xp2kuOR.png)


## Custom 404.php

Custom 404 lahendasime pluginaga, mis võimaldas siis lisada enda poolt valitud pilt sinna.

![](http://imgur.com/tIXxJAe.png)

![](http://imgur.com/6qNEB6I.png)

## WP-Maintenance Mode

Lisaks paigaldasime ka Maintenance mode, millega saab siis veebilehe deactivated-a, juhul kui admin tahab veebilehel muudatusi teha. 

![](http://imgur.com/wpZQTza.png)

![](http://imgur.com/hgUzaZP.png)

![](http://imgur.com/rMLl0rU.png)


## Google Analytics
Google analyticsu paigaldasin tunnis tehtud näite järgi. Algus oli ikka sama, tuli valida veebileht mille peal testida ja seejärel andis google sulle kas tracking id või siis manuaalseks sisestamiseks scripti, mis tuli siis panna header.php sisse. Näitan siin allpool:

![](http://imgur.com/U8VLPVz.png)

![](http://imgur.com/LFgyz9d.png)

![](http://imgur.com/yL5FoBK.png)

## Google Custom Search
Paigaldasime Google Custom Search, antud otsingumootori kodulehel sain ühe scripti, mis tuli siis panna vastavasse faili, kus sa tahtsid, et ta kuvaks seda otsingumootorit. Selle otsingumootori lisamine oli täiesti üllatavalt lihtne.

![](http://imgur.com/Nba1RV9.png)

![](http://imgur.com/lHyDRJD.png)

![](http://imgur.com/4JqI7tD.png)

