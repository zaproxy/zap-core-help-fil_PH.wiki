# Inilabas na 2.4.0 #

Ang mga sumusunod na pagbabago sa inilabas na ito:

## Mga pagbabagong mahalaga: ##

### Paraan ng pag-atake ###

Ang bagong 'Pag-Atake' [Na paraan][] ay idinagdag-sa bagong nodes na nasa [Saklaw][] ay [aktibong nagsusuri][] sa lalong madaling natuklasan.

### Paunang Fuzzing ###

Ang buong bagong diyalogo ng fuzzing ay pinakilala ang maraming iniksyong punto na maaaring atakihin sa parehong oras.
Ito ang sumusuporta sa bagong atake ng mga payloads kabilang ang mga pagpipilian upang gamitin ang mga iskrip para sa pagbuo ng mga payloads pati na rin ang pre at mag-lagay ng mga magmamanipula ng atake at susuri.

### Pagsuri ng diyalogo na may mga naunang pagpipilian ###

Bagong [Aktibong Pagsusuri][], [Ispayder][] and AJAX Ispayder ay pinalitan ang pagtaas ng bilang ng kanang pag-click ng 'Atake' sa mga pagpipilian.
Ang mga ito ay nagbibigay ng madaling daan sa lahat ng mga pinaka pangkaraniwang pagpipilian at opsyonal ang isang malawak na pagitan ng mga naunang pagpipilian.

### Mga Patakaran ng Pagsusuri ###

Ang bagong [Namamahala ng Pagsusuri ng Patakarang diyalogo ay][] pinahihintulutan ka na gumawa ng maraming [Patakaran ng Pagsusuri][] hangga't kailangan mo.
Ang mga patakaran ng pagsusuri ay tinutukoy ang eksaktong mga patakaran na nagpapatakbo upang maging bahagi ng [Aktibong Pagsusuri][aktibong nagsusuri].
Tinutukoy din nila kung paanong ang mga patakaran ay makapag-patakbo ng kung ilang kahilingan ang ginawa at kung paanong ang mga potensyal na isyu upang ma-flag.


### Mga Nakatagong Hindi Nagamit na Tabs ###

Sa pamamagitan ng default na ito lamang ang mahahalagang tabs na makikita ngayon kapag ang ZAP ay nagsimula na.
Ang mga natitirang tabs ay nagpapakita kapag ginagamit ang mga ito (hal. sa ispayder at aktibong pagsusuri) o kapag ipinakita ang mga ito sa pamamagitan ng espesyal na tab na malayo sa bawat isang window na may berdeng '+' icon. Itong espesyal na tab ay mawawala kapag walang mga nakatagong tabs.
Ang mga Tabs na ito ay nagsasarado sa pamamagitan ng maliit na 'x' icon kung saan nagpapakita kapag ang tab na ito ay pinili.
Ang mga Tabs ay maaari ring 'ma-pinned' gamit ang maliit na 'pin' icon upang makita ito kapag ang tab ay pinili - pinned tabs ay magpapakita kapag ang ZAP ay nagsimula na.

### Ang pagkakasunod-sunod na Idinagdag ng mga Nagpapagana ###

Ang bagong opsyonal na 'alpha' na may kalidad ay isa sa idinagdag na may kakayahan na mag-suri ng 'pagkakasunod-sunod' ng mga pahina ng web, sa madaling salita ang mga pahina ay kailangan ang pagkakasunod-sunod kapag kailangan itong bisitahin upang ito ay gumana ng tama.

### Ang Pagko-kontrolado sa Idinagdag na Pagsusuri ng mga Nagpapagana ###

Ang isang bagong opsyonal 'alpha' na may kalidad ay isa sa idinagdag na may kakayahang mag-automate ng maraming aspeto para sa pagko-kontrol sa pagsuri.

### Tandaan para sa mga Gumagamit API ###

Mangyaring magkaroon ng kamalayan na ang ID ng Plugin para sa Panlabas na Redirect scanner ay nagbago mula sa 30000 to 20019.

## Buong Listahan ng mga Pagbabago: ##

 *  Isyu 117 : Pagpapahusay: Pagkumparahin ang mga crawling session para sa mga isyu sa pagpapatotoo
 *  Isyu 234 : Suporta para sa fuzzing ng iba't ibang parte nito
 *  Isyu 329 : Pagpapahusay: Magdagdag ng suporta sa siemap.xml
 *  Isyu 389 : Paganahin ang saklaw ng teknolohiya para sa mga taga-suri
 *  Isyu 414 : API: Suportahan ang iskrips
 *  Isyu 445 : SSLContextManager.isProviderAvailable() nagbabalik na totoo bilang isang default
 *  Isyu 557 : SQL mga negatibong maling iniksyon
 *  Isyu 642 : Ang Output tab ay nangangailangan ng timestamps
 *  Isyu 653 : Hawakan ng mas mahusay ang pagbabago kesa sa Kali Linux
 *  Isyu 704 : Kamalian ng ZAP: alerto sa pakikipagkamay: unrecognized\_name
 *  Isyu 722 : Hindi mahawakan ng maayos ng ZAP UI ang pagsusuri ng maramihan
 *  Isyu 883 : Suportahan ang maramihang sinusuri sa API
 *  Isyu 949 : Ispayder (site) ay hindi sinusunod ang hyperlinks sa mga dokumento sa JSON
 *  Isyu 959 : And idinagdag na pagbabago ay maaaring balewalain ang nagbago sa outbound proxy
 *  Isyu 984 : Pagpahusayin ang ascan API upang payagan ang paraan upang matukoy
 *  Isyu 990 : Payagan na burahin ang mga alerto sa pamamagitan ng API
 *  Isyu 1151 : Ang Aktibong Nagsuri sa Saklaw ay natapos bago suriin ang lahat ng mga mensahe sa saklaw kung maraming mga domain na magagamit
 *  Isyu 1154 : Teksto ng tip ng tool "Ipakita ang mga pangalan ng tab at mga icon ng tab" IdealFirstBug
 *  Isyu 1175 : Suportahan ang puno ng konteksto
 *  Isyu 1176 : naunang pagsusuri ng diyologo sa Ispayder
 *  Isyu 1180 : Nasisira ang kinatawan ng URL kapag maraming marka ng pananong
 *  Pagbutihin ang suporta para sa IBM JDK
 *  Isyu 1207 : AScan API - Baguhin ang view ng 'scanners' upang isama ang mga dependencies
 *  Isyu 1208 : Maghanap ng mga klase/mga mapapagkukunan na idinagdag bilang mga dependencies
 *  Isyu 1209 : Karagdagang mga mahahalagang maaasahan/mga pagpipilian & Palitan ang pangalan ng maaasahan ng Confidence ng UI
 *  Isyu 1214 : Hiwalay na Pagsuri ng Patakaran ng Pag-gamit ng mga Diyalogo
 *  Isyu 1215 : I-alerto ang Puno Ordering/Pagsasaayos ng pag-gamit ng Isyu
 *  Isyu 1216 : Typo sa mga iskrips na tab
 *  Isyu 1217 : pagsasaayos ng talahanayan na hindi makikita kapag ang charset ay naroon sa Uri ng Ulunan ng Nilalaman
 *  Isyu 1224 : Kalidad ng pagpapakita/kalagayan ng pagsusuri ng pag-gamit ng mga patakaran ng diyalogo
 *  Isyu 1226 : Ang aktibong Pangsuri ay hindi kasali sa mga parametrong regexes ay hindi napatunayan
 *  Isyu 1227 : Ang aktibong nagsusuri ay nagpadala upang kumuha ng mga aplikasyon kasama ang nilalaman ng kinatawan ng aplikasyon
 *  Isyu 1238 : NullPointerException kung ang isang aktibong nagsuri ay iniangat ang alerto kasama ang walang bisa na atake
 *  Isyu 1239 : Payagan ang pagpapalawak ng Ispayder mula sa mga dugtungan
 *  Isyu 1241 : Ang aktibong nagsusuri ay maaaring hindi mag-ulat pagkatapos ng estado kapag gumamit ng nagsuri ng host
 *  Isyu 1242 : Ang aktibong nagsusuri ay maaaring gumamit ng wala na sa usong patakarang mga settings
 *  Isyu 1243 : NullPointerException kung ang tipo ng iskrip ay hindi maaaring magkaron ng iskrip na binigkis ang buod ng mga templates
 *  Isyu 1244 : Ang aktibong nagsusuri ng mga iskrips ay kailngan ng iniksyon na hindi nagagamit sa kategorya ng Misc
 *  Isyu 1252 : Ang pagbubukod ng koneksyon sa panahon ng pagsasara habang tumatakbo ang pagsusuri sa pamamagitan ng API
 *  Isyu 1256 : Muling bisitahin ang nawawalang X-Frame-Opsyon ng antas ng pagsusuri
 *  Isyu 1257 : Gumawa ng pasibong patakaran na kayang tumukoy sa mga malalaking ire-redirects
 *  Isyu 1261 : NPE sa "Plag-n-Hack Konpigurasyon" ng pagbabago mula sa lugar ng pamilihan
 *  Isyu 1262 : Adres "Pasibong mga Patakaran - Peligro - Mapagkakatiwalaan" \[Ang kumukontrol na gumagamit ng HTML ng katangian ng elemento ( potensyal XSS), at Timestamp paghahayag - Unix\]
 *  Isyu 1263 : Magbuo ng ulat ng mga Klabers Nananatiling Payls ng walang uudyukan
 *  Isyu 1264 : Pagpapatunay na Manwal - Ang Cookie ay maling pagkakatulad dahil sa maling paghawak ng dominyon at landas
 *  Isyu 1265 : Konteksto ng pag-angkat at mag-alis
 *  Isyu 1272 : ZAP API: Ubod.MensaheHAR() ang mga mali kapag ang HTTP na kahilingan ay naglalaman ng imbalidong ng Cookie header(s)
 *  Isyu 1274 : Kamalian ng ZAP \[javax.net.ssl.SSLEXception\]: Hindi suportado ang bersyon ng ulat ng SSLv2Hello
 *  Isyu 1275 : SpiderODataAtomParser ay kailangang maibalik sa totoo mula sa "parseResource"
 *  Isyu 1278 : Ligtas na pagpipilian ng mga gamit na wala sa protektado at ligtas na mga paraan
 *  Isyu 1279 : Ang aktibong nagsusuri ay ibinukod ang mga parametrong hindi gumagana kapag ang "Saan" ay "alin man"
 *  Isyu 1280 : Ang daang tapatan ng API ay hindi tinanggal kapag ang Apilmplementor ay tinanggal
 *  Isyu 1281 : QuickStart - Payagang magbuo ng ulat kapag ang inisyal ay nakikita
 *  Isyu 1282 : Ektensyon\#hinto() ay hindi kailanman tinatawag bago masira()
 *  Isyu 1283 : SQLDataException: pagbubukod ng datos: panali ng datos, ang tamang trungkasyon habang nagsusulat ng isang alerto sa DB
 *  Isyu 1286 : Mukhang ang fuzzer ay humihina
 *  Isyu 1290 : "Port Pagsuri host" ang gamit na pagpipilian ay pinagagana kahit nasa progreso na
 *  Isyu 1291 : 407 Kinatawan ng utentikasyon ay kailangan habang aktibo ang pagsusuri
 *  Isyu 1292 : NullPointerException habang nagbabakasakali na tanggalin ang isang hindi nakarehistrong ManualRequestEditorDialog
 *  Isyu 1294 : Tribyal\_UI\_Isyu: Salita - ang 'magiging' ay lumilitaw ng dalawang beses sa ilalim ng 'Mga pag-aari ng Sesyon' udyukan.
 *  Isyu 1295 : Pagandahin ang kahilingan - Ang bagong patakaran ng aktibong pagsuri para siyasatin ang HTTP ng daan sa HTTPS ng nilalaman
 *  Isyu 1300 : Ang mga nadagdag ay ipinapakitang mali ang lenggwahe kapag ang Ingles ay pili lamang sa walang Ingles lokal
 *  Isyu 1301 : AbstractPanel ay nabubunyag sa pamamagitan ng TabbedPanel2
 *  Isyu 1302 : Ang konteksto ng pagpipilian ng gamit ng aksyon ay maaaring hindi makakuha ng pagsasagawa
 *  Isyu 1303 : HttpPanel\[SyntaxHighlight\]TextArea ay mabubunyag sa pamamagitan ng Highlighter Manager
 *  Isyu 1304 : ZapMenuItem ay mabubunyag sa pamamagitan ng ExtensionKeyboard
 *  Isyu 1305 : Ang paglabas ng kinatawan ay hindi gumagana kapag binabago mula sa lumang mga bersyon
 *  Isyu 1307 : Ant OS X ay ginawa ng zip ay kumuha ng mga espasyo sa pangalan ng payl na nakakalito
 *  Isyu 1308 : ZAP icns ang resolusyon ay masyadong mababa
 *  Isyu 1309 : NullPointerExceptions sa panahon ng nabigong pagtatanggal ng naisalin sa idinagdag
 *  Isyu 1310 : Payagan na maisaayos ang mga tipo ng kasaysayan bilang pansamantala
 *  Isyu 1311 : Iba't ibang pansamantalang panloob ng mga mensahe mula sa pansamantalang nagsusuri ng mga mensahe
 *  Isyu 1312 : Naliligaw ang maling mensahe kapag hindi gumagana ang pag-gapos ng lokal na kinatawan para matukoy ang adres
 *  Isyu 1319 : Magdagdag ng suporta sa API para makumpirma sa pagtuklas ng kontekstong awtorisasyon
 *  Isyu 1322 : Tanggalin ang itinakwil na Auth API
 *  Isyu 1324 : Kasama sa mga tawag ng naidagdag ang api sa pag-gawa ng mga apis
 *  Isyu 1325 : Ang pagpipilian para burahin ang mga konteksto
 *  Isyu 1326 : Ilipat ang Ajax Ispayder Ekstensyon mula sa Beta para ang istado ay mailabas
 *  Isyu 1333 : ExtensionAntiCSRF ConcurrentModificationException
 *  Isyu 1334 : ZAP hindi mahawakan ng maayos ang mga kahilingan ng API sa ginamit na muling koneksyon papunta sa UnknownHostException: www.zap.com
 *  Isyu 1335 : NullPointerException habang pinipili ang nod sa "mga hinahandang" tab matapos hindi maisama ang mga kinalalagyan mula sa kinatawan
 *  Isyu 1339 : Ipakilala ang isang simpleng pangyayari ng bus
 *  Isyu 1343 : XContentTypeOptionsScanner Internationalization Usability
 *  Isyu 1345 : Suporthan ang moda ng pag-Atake
 *  Isyu 1346 : Paglabag sa gziped sa mga sagot na mga mali sa browser
 *  Ang kliyente ng Java ay api ant na mga layunin ay huwag antayin
 *  Isyu 1353 : Mas simpleng paghinto ng opsyon
 *  Isyu 1355 : Ang Html na ulat ng henerasyon sa pamamagitan ng API
 *  Isyu 1356 : Ayusin ang CacheControlScanner Taypos
 *  Isyu 1357 : Itago ang mga tabs na hindi ginagamit
 *  Ibalik sa dating isplash iskrin
 *  Isyu 1360 : Ang bagong karagdagan - ay Tips at Triks
 *  Isyu 1361 : Walang datos na nagpapakita ng 'Ispayder' and 'Aktibong pagsuri' sa panel habang nag-i-ispaydering o nagsusuri ng API
 *  Isyu 1362 : Ang pagpayag sa pagdagdag ng pagdoble ng Anti-CSRF ay tokens lamang ng API
 *  Isyu 1363 : Nawawala ang API para makakuha ng contextld
 *  Isyu 1367 : Hindi matuklasan ang "Xpath Iniksyon" sa isang tiyak na kapaligiran.
 *  Isyu 1377 : Ang "Pinagmumulan ng Code na nabubunyag - SVN" ay makakatakas sa nanawawalang regex
 *  Isyu 1378 : baguhin ang pagkakabuo ng aktibong pagsusuri sa panel
 *  Isyu 1379 : Hindi lahat ng palugit ng mga tagapakinig ay nkakakuha sa panahong nagsasalin ng karagdagan
 *  Isyu 1381 : Malinis na pagsara sa breakpoint Add/Edit diyalogo sa pagkansela
 *  Isyu 1383 : NullPointerException kung ang isang anti CSRF token ay hindi magkakaroon ng halaga
 *  Isyu 1384 : HttpSessons API ay hindi tinatanggap ang URIs kasama ang nilalaman ng daan
 *  Isyu 1385 : Ang ulat ng XML ay hindi nabubuo sa pamamagitan ng API kung ang ZAP ay hindi tumatakbo mula sa default na pagsasalin ng dir
 *  Isyu 1386 : PScan API - Pinapayagan na mabago at makita ang alerto ng mga thresholds
 *  Isyu 1387 : Hindi magagamit sa pagbago ang kinatawan ng port/adres kung ang post/adres ay tiyak sa pamamagitan sa linya ng pag-utos
 *  Isyu 1388 : Hindi lahat ng naisalin sa mga payls ay nabago habang ang "zaplang" na pakete ay nakalagay
 *  Isyu 1389 : NullPointerException sa mga panahong ng startup kung ang ubod sa jar ng pagtulong ay hindi natatagpuan
 *  Isyu 1390 : Pilitin ang https sa pagtawag sa cfu
 *  Isyu 1391 : Ang aktibong pagsuri ay nagpadala ng maling payload sa multipart/form-tipo ng datos
 *  Isyu 1394 : Mag-angkat ng mga vulnerabilities.xml sa mga payls habang nagbabago ang naisalin sa mga pinagkukunan
 *  Isyu 1395 : Ang mga marurupok' na datos ay itinago sa memorya kahit hindi ito nagamit
 *  Isyu 1397 : Maglipat ng mga payls ng pagtulong sa mga nadadag
 *  Isyu 1399 : Paghusayin ang pagtulong sa pagbukas sa 'panlabas' na mga links sa mga gumagamit ng default browser
 *  Isyu 1404 : SpiderODataAtomParser ay dapat ibalik lamang ang tunay kung ang mga links ay natuklasan
 *  Isyu 1406 : Isalin ang pagpipilian ng mga gamit sa online sa nadagdag
 *  Isyu 1409 : Pabilisin ang pagbubukas ng ZAP
 *  Isyu 1415 : Naayos ang mga pagsalin ng payl > 128k
 *  Isyu 1412 : Ayusin ang mga patakaran ng pagsusuri
 *  Isyu 1416 : Payagan ang ispayder maging limitado ang bilang ng mga kabataan
 *  Isyu 1418 : Ang pagpipilian para sa ZAP upang manatili sa taas habang pumalo sa breakpoint
 *  Isyu 1419 : Kasama sa bilang ang ebidensya ng mga alerto' sa ulat ng HTML
 *  Isyu 1420 : Baguhin ang URL Canonicalizer ng ispayder para malaktawan ang URIs ng walang awtoridad
 *  Isyu 1427 : Ilagay sa pamantayan ang \[Cancel\] \[OK\] sa buton ng pang utos
 *  Isyu 1433 : Ang target ng pagpili ng Ispayder ay hindi awtomatikong pinili
 *  Isyu 1439 : Ang buton na nagpapakita/nagtatago lamang ng konteksto/saklaw ng mga pwesto sa pwesto ng tab
 *  Isyu 1445 : Ang mga pag-aari ng sesyon ay nagpapakita ng Kontekstong ID ay hindi Pangalan ng Konteksto
 *  Isyu 1446 : Ang naisalin na mga karagdagan ay hindi nahawakan ng tama kaya nabigo.
 *  Isyu 1447 : Ang laybrari ng RSyntaxTextArea ay baguhin
 *  Isyu 1449 : Ipadala muli / Manwal na kahilingan ng pagtulong ay wala na sa panahon
 *  Isyu 1458 : Baguhin ang home/pagsasalin ng mga daan ng dir para maging tiyak palage
 *  Isyu 1460 : Ang mga tipo ng Iskrip ay hindi nagpapakita sa "Iskrip" ang puno habang ang tipo ng iskrip ay naidagdag sa panahon ng pagsasalin sa isang karagdagan
 *  Isyu 1461 : Ang buod ng API - Payagan na makakuha ng mensahe sa ID sa pagsasaayos ng HTTP Archive
 *  Isyu 1462 : Payagan na magtanggal ng mga tipo ng iskrip
 *  Isyu 1463 : Payagan ang mga iskrip na maging daan sa mga klase ng mga karagdagan
 *  Isyu 1464 : Payagan na magpadala sa ulanan ng "Referer" sa kahilingan ng ispayder
 *  Isyu 1465 : Ang mga payls na naisalin ay hindi nakopya sa tamang sanggunian kung ang ZAP ay hindi tumatakbo mula sa pagsasalin sa default dir
 *  Isyu 1466 : Ang opsyon ng Config para sa sukat ng 'paglaki ng displey'
 *  Isyu 1467 : AuthenticationApiExample ay hindi gumagana
 *  Isyu 1468 : Ang mga templeyts ng iskrip ay hindi magagamit habang ang mga tipo ng bagong iskrip ay nadagdagan sa panahon ng isang pagsasalin sa isang karagdagan
 *  Isyu 1469 : Awtomatikong magdagdag ng gumagamit kung ang pundasyon ng pagbuo sa awtentikasyon ay tukoy na base sa isang kahilingan
 *  Isyu 1472 : Payagan ang mga dugtungan na matukoy ang pangalan para sa mga bahagi ng UI
 *  Isyu 1475 : Mga alerto kasama ang iba't ibang pangalan mula sa parehong nagsusuri na maaaring hindi makita sa ulat
 *  Isyu 1476 : Ipakita sa mga konteksto sa puno ng mga sayts
 *  Isyu 1483 : MissingResourceException matapos ang pagtanggal ng isinalin sa isang nadagdag kasama ang mga nagsusuri ng pasibo
 *  Isyu 1484 : NullPointerException sa panahon ng pag-aalis ng isinalin ng isang nadagdag kasama ang mga aktibong nagsusuri
 *  Isyu 1485 : Huwag hahayaan na mapili muli ang isang karagdagan kung ang pag-aalis ng isinalin ay hindi matagumpay
 *  Isyu 1486 : Ang mga bahagi na nabunyag ay nadagdag
 *  Isyu 1489 : Numero ng bersyon ng titolo ng window
 *  Isyu 1490 : Ang HarLib ng laybrari ay baguhin
 *  Isyu 1491 : Ang bersyon na nadagdag ay AbstractParam
 *  Isyu 1492 : Baguhin ang laybrari ng commons-csv
 *  Isyu 1493 : Tanggalin ang mga klase ng awtentikasyon ng deprecated
 *  Isyu 1494 : Suportahan ang mga taga pangasiwa ng iskrip
 *  Isyu 1502 : Payagan na tanggalin iskrip engine wrappers
 *  Hindi lahat ng mga engine ay nakikita habang gumagawa ng iskrip mula sa tipo
 *  Isyu 1504 : Ang paghihiwalay habang hindi naisalin/natagpuan ang isang iskrip engine
 *  Isyu 1505 : Hindi lahat ng "Sapilitang pag-Browse' ay bahagi ng mga diskargado sa panahon ng pag-alis ng isinalin
 *  Isyu 1507 : Hindi lahat ng "Pagkonswelo ng Iskrip" ay naglalaman ng mga diskargado sa panahon ng pag-alis ng isinalin
 *  Isyu 1508 : Ang mga alertong idinagdag sa tanawin sa moda ng daemon
 *  Isyu 1510 : Bagong dugtong.postInit() ang paraan na tatawag kapag ang lahat ng mga dugtungan ay napuno
 *  Isyu 1511 : Ang pagdadagdag ng pagpipilian lamang ay pinapayagan na maseguridad ang mga koneksyon sa API
 *  Isyu 1514 : Ang ugat ng CA cert ay hindi nabuo sa moda ng daemon
 *  Isyu 1515 : Hindi lahat ng mga nilalaman ng "Zest" ay diskargado sa panahon ng pag-aalis ng isinalin
 *  Isyu 1520 : Magdagdag ng icon na kandado sa https sites sa puno ng mga sites
 *  Isyu 1521 : Patapon na mga kamalian tulad ng StackOverFlowError hindi nahuli ng pasibong nagsusuri
 *  Isyu 1524 : Bagong Persist ng diyalogong sesyon
 *  Isyu 1525 : Ipakilala ang isang database interface layer para payagan sa alternatibong implementasyon
 *  Isyu 1528 : Suportahan ang gumagamit na tumutukoy sa laki ng sukat
 *  Isyu 1530 : Ang lakas ng atake ng default at alerto ng threshold, inilagay sa 'Patakaran ng Pagsusuri', hindi sa mga tagasuri na gumagamit nito
 *  Isyu 1534 : Baguhin ang "Ajax Ispayder" na idinagdag depende sa "Siliniyum" ng karagdagan
 *  Isyu 1535 : Baguhin ang Crawljax laybrari at mga dependencies ("Ajax Ispayder" add-on)
 *  Isyu 1536 : Baguhin ang "Zest" ng karagdagan depende sa "Siliniyum" ng karagdagan
 *  Isyu 1537 : Ang ZAP ay kailngan payagan mag-angkat ng mga sertipiko ng CA
 *  Isyu 1540 : Payagan ang kinatawan ng mga iskrip sa mga pekeng sagot
 *  Isyu 1541 : Paganahin ang aktibong pagsuri ng mga iskrips sa pagsuri ng URL lamang kaysa kada parametro
 *  Isyu 1544 : Suportahan ang persistent iskrip na pabago-bago
 *  Isyu 1551 : Ang ZAP ay hindi matuklasan ang Relative Path Confusion (aka "Relative Path Overwrite" / "Path Relative Stylesheet Import")
 *  Isyu 1552 : Ang ZAP ay hindi matuklasan ang Pasulong / Pagbaliktad ng mga kinatawan
 *  Isyu 1553 : Ang ZAP ay hindi matuklasan ang Pagtatatag / Pagtugon ng Cacheability
 *  Isyu 1557 : Ang pag-gawa ng mawal na kahilingan ay Deadlock

## Tingnan din ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Pambungad</a></td>
   <td>ang pambungad sa ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpReleasesReleases" rel="nofollow">Mga Inilabas</a></td>
   <td>ang buong takda ng mga inilabas</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpCredits" rel="nofollow">Mga kredito</a></td>
   <td>ang mga tao at ang mga grupo na gumawa ng inilabas na ito ay ginawa itong posible</td>
  </tr> 
 </tbody>
</table>


[Na paraan]: HelpStartConceptsModes
[Saklaw]: HelpStartConceptsScope
[aktibong nagsusuri]: HelpStartConceptsAscan
[Aktibong Pagsusuri]: HelpUiDialogsAdvascan
[Ispayder]: HelpUiDialogsSpider
[Namamahala ng Pagsusuri ng Patakarang diyalogo ay]: HelpUiDialogsScanpolicymgr
[Patakaran ng Pagsusuri]: HelpStartConceptsScanpolicy