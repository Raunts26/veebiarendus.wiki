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