# Release 2.0.0 #

Ang mga sumusunod na pagbabago ay ginawa sa release na ito:

## Makabuluhang pagbabago: ##

### Ang pagsasaayos ng add-ons marketplace ###

Ang ZAP ay maaaring mapalawak sa pamamagitan ng mga add-ons na may kakayahang gamitin ang nilalaman ng ZAP. Kahit sino ay maaring lumikha ng add-ons at ipadala ito sa ZAP add-on marketplace ( OK, kaya isa itong Google code project na tinatawag na zap-extensions, subalit ang ideya na ito ay nalaman mo).
Pinaka importante maari ka nang mag browse, download at install ng mga add-ons mula sa ZAP. ang ibang mga add-ons ay mainstalled ng mabilis (at uninstalled) kaya hindi mo na kailangan ng restart.
Ikaw ang mamimili kung gusto mong ma notified sa updates, at maari ding automatikong mag updates. At habang ang mga patakaran sa pag scan ay ipinatutupad bilang add-ons ikaw ay makakakuha ng bagong patakaran sa oras na mailathala ito.

### Isang kapalit para sa 'standard' Spider ###

Nakikita ang katandaan ng lumang Spider, kaya ito binago at mas mabilis at mas komprehensibo ito kesa sa luma. Ito parin ang 'tradisyonal' na spider na pinag-aaralan ang HTML code ng kahit anong links na mahanap nito.

### Isang bagong 'Ajax' spider ###

Para sa karagdagan sa 'tradisyonal' na spider idinagdag namin ang Ajax spider na mas epektibo kasama ang mga application na gumagamit ng mabigat na antas javaScript. Itoy gumagamit ng proyektong Crawjax na nag papagana ng isang browser (gamit ang Siliniyum) at sa gayon ay matutuklasan nito ang anumang mga link na bumubuo ng isang application, kahit na ito ay nakabuo ng client side.

### Suporta sa Web Socket ###

Ngayon ang ZAP ay sumusuporta sa WebSockets, kaya ang ZAP ay nakikita na ang mga mensahe ng WebSocket na ipinadala at nagmumula sa iyong browser. Tulad ng mga mensaheng base sa HTTP, maaaring mahadlangan ng ZAP mga mensaheng nagmumula sa WebSocket at pinahihintulutan kang baguhin to ng mabilis.
Maari mo ding palabuin ang mensahe na nanggagaling sa WebSocket gamit ang mga fuzzing payloads na kasama sa mga proyekto ng ZAP tulad ng JBrofuzz at fuzzdb. at syempre maari mo ding idagdag ang iyong sariling fuzzing files.

### Tab para sa mabilis na pagsisimula ###

Ang pangunahing tab na una mong makikita ay ang 'Quick Start' tab na nagpapahintulot sayo na mag type ng URL at i-scan sa isang pindot lang.
Ito ang perpektong panimula para sa mga taong bago sa application security, ngunit ang mga eksperto ay madaling maaalis ito kung ito'y nakakagambala.

### Kaalaman sa sesyon ###

Ang ZAP sa ngayon ay may kaalaman na sa session, upang ang ZAP ay makilala at masubaybayan ng iba't ibang session. Ito'y nag papahintulot sa iyo na gumawa ng mga bagong session, na may kakayahang mag palipat lipat sa pagitan nila at naaangkop sa iba pang mga components, tulad ng Spider at active Scanner.

### User defined Contexts ###

Maari mo ng tukuyin ang kahit anong bilang ng 'context' - na may kaugnayan sa URLs na gumagawa ng application. Pagkatapos ay maari mo na ring piliin ang kahit anong URLs ng isang context, halimbawa gamit ang Spider o Active Scanner. Maari mong idadagdag ang context sa scope, at iugnay sa iba pang impormasyon, tulad ng authentication details.

### Session scope ###

Ang session scope ay pinahihintulutan kang tukuyin kung anong mga context mo gusto sa kahit na anong oras. Maaari mong limitahan ang mga nakikita mo sa iba't ibang tab at tanging ang URLs na saklaw lamang ang maiiwan, upang maiwasan ang aksidenteng pag sira sa URLs na hindi saklaw ng scope gamit ang protected mode.

### Iba't ibang modes ###

Ang ZAP ay sumusuporta sa tatlong uri ng modes:

 *  Safe, kung saan walang posibleng mapanganip na operasyon ang pinahihintulutan
 *  Protected, kung saan maari kang gumawa ng kahit anong URLs in scope
 *  Standard, kung saan maaari mong gawin ang kahit ano sa kahit anong URLs

### Authentication handling ###

Ngayon ikaw ay pinahihintulutan na iugnay ang authentication details sa kahit anong context, na nagpapahintulot sa ZAP na madetect kung ikaw ay naka-log out at ikaw ay automatikong maibalik uli sa pag log. Ito ay lubos na kapaki-pakinabang kung gagamit ng API sa security regression test.

### Mas marami pang API support ###

Ang lalong pag laki ng REST API ay nagbibigay sayo ng mas marami pang access sa functionality ZAP provider.

### Mayos na scanning controls para sa grained ###

Sa ngayon ang active scan rules ay mamarinang ayusin upang ma i adjust ang lakas (ang bilang ng mga pag-atake na kanilang ginagawa) at ang threshold nila kung saan inuulat ang mga potensyal na isyu.

### Bago at mas pinabuting active at passive scanning rules ###

Aming ini upload ang mga resulta na magpapagana sa ZAP 2.0.0 laban sa wavsep (ang pinaka-komprehensibong open source evaluation project na aming nalaman) sa ZAP wiki: https://github.com/zaproxy/zaproxy/wiki/Testing TODO ;)

## Kumpletong listahan ng mga pagbabago: ##

### Isyu 43: mga pagpipilian para sa Scope filtering ###

### Isyu 163: Pagkasira ng active scanner laban sa DVWA \[ high false positives/true negatives rate\] ###

### Isyu 175: Mas mahusay na bruteforce wordlist ###

### Isyu 240: Ang SocketException habang fuzzing dahil hindi ito napapamahalaan ng maayos. ###

### Isyu 278: Ang Root CA Certificate para sa Dynamic SSl ay hindi tama sa ibang mga platform dahil sa ExtendeKeyUsage extension ###

### Isyu 281: Alertong uri ng JSON dependency ###

### Isyu 299: Feature request: Nagpapakita ng bilang ng mga nahanap na URIs sa panahon Spider ###

### Isyu 305: Panuntunan sa Passive scanner para sa mga kahina-hinalang komento gaya ng TODO at FIXME ###

### Isyu 326: Oras ng pagtugon sa kabuuang haba ng manual request ###

### Isyu 330: pag aralan ang robots.txt ###

### Isyu 332: Suporta para sa mga mode ###

### Isyu 333: Spider - add option para mapabagal ang lahat sa scope ###

### Isyu 335: Web Sockets - add support para sa mga mode at Scope ###

### Isyu 342: Magdagdag ng HttpSenderListener ###

### Isyu 350: Matatag na pamamahala ###

### Isyu 354: Ang mga string ng Fuzzer attack ay hindi ipinapakita ###

### Isyu 356: Gumawa ng test form para sa CSRF ###

### Isyu 358: Typo in "XFO Header Not Set" Solution ###

### Isyu 360: Walang kabuluhang powersa sa sub directories ###

### Isyu 361: getHostPort sa HttpRequestHeader para sa kahilingan ng HTTPS CONNECT na maibalik ang maling port ###

### Isyu 370: API - save session better error handling ###

### Isyu 374: API - save session synchronous or provide status ###

### Isyu 376: Pag-back up sa mga password na ibinigay para sa Authentication ###

### Isyu 385: Suporta sa mga konteksto ###

### Isyu 386: API Web UI - mga parameter ng suporta na may mga view ###

### Isyu 388: Pinahihintulutan ang user na tukuyin kung anong mga technologie ang nalalapat sa isang konteksto ###

### Isyu 390: Spider - magdagdag ng opsyon sa spider para sa lahat ng konteksto ###

### Isyu 391: Pagpapahusay sa pagganap ng ZAP ###

### Isyu 393: Mas maraming online link mula sa menu ###

### Isyu 397: Suporta para sa weekly builds ###

### Isyu 400: Ang paggawa ng mga bagong CA certificate ay laging magbubunga ng certificate na may parehong serial number ###

### Isyu 401: Exception kapag ang (bagong) Spider ay nagsimula sa pamamagitan ng API ###

### Isyu 402: Ang mga label ng GUI ay hindi nakadispley ng maayos sa Linux (kapag ang lenguwahe ay naka-set na para sa polish) ###

### Isyu 403: Magtakda ng mga option sa pamamagitan ng API gamit ang reflection ###

### Isyu 404: Ang mga Label ay hindi nakadispley ng maayos kapag wikang persian ang napili ###

### Isyu 406: Spider - Magdagdag ng pagpipilian upang makontrol ang epekto ng mga parameter sa visited URLs ###

### Isyu 410: Ang pag balot ng quotation marks sa charset ###

### Isyu 411: Payagan ang proxy port na tinukoy sa command line ###

### Isyu 417: IndexOutOfBoundsException in ExtensionHttpSessions in daemon mode ###

### Isyu 419: Ibalik sa dati ang jar loading code ###

### Isyu 420: API - Suportahan ang absolute session paths ###

### Isyu 421: Malinis na maisara ang anomang scan threads sa pagsasara ###

### Isyu 422: Gamitin ang exec sa zap.sh para ang mga bagong proseso ay hindi makuha ###

### Isyu 423: Ang Active scanner at spider ay maaaring mahinto kapag ang ZAP ay namatay habang tumatakbo ang mga ito ###

### Isyu 424: Pag hiwalay sa Web Socket kapag binuksan na ang session ###

### Isyu 425: Magdagdag ng quick start tab ###

### Isyu 428: Suporta sa ZAP Marketplace ###

### Isyu 429: Ang Aktibong pag Scan sa URL gamit ang API scans ay mas higit pa sa tukoy na URL ###

### Isyu 433: API: Pagpapakilala sa mga iniuutos ng parameter at opsyonal na paglalarawan ###

### Isyu 435: Ang mga Aktibong scan alert ay maaaring "mawala" matapos na ma i-save ang session ###

### Isyu 436: Pag-lock sa session save o pag shutdown sa pamamagitan ng API ###

### Isyu 438: Pagpapahusay sa API ###

### Isyu 441: Tignan ang hindi tamang initialised sa maraming lugar kapag nasa daemon mode ###

### Isyu 443: "Walang mga token ng Anti-CSRF ang makikita sa form na isinumite ng HTML" na nakalista bilang " wala. Babala lamang." ###

### Isyu 446: Ang KeyStore ng isang rehistradong PKCS\#11provider ay hindi makukuha kung ang PKCS\#11 provider ay naka rehistro na ###

### Isyu 447: I-highlight ang pag-atake kapag ang alerto ay ipinakita ###

### Isyu 448: Palitan ang pangalan ng Brute Force ext sa Forced Browse at idagdag ang URLs sa puno ###

### Isyu 449: Nawawalang Help page para sa " Extension" panel na nasa "Options" dialogue ###

### Isyu 451: Ang manu-manong pag check ng mga update ay hindi gumagana ng wasto sa pinakabagong weekly release ###

### Isyu 453: Dynamic loading at unloading ng mga add-on ###

### Isyu 455: Ihiwalay ang fuzzdb sa bagong addon ###

### Isyu 456: Spider session handling tweeks ###

### Isyu 457: Suporta para sa Search Tab arrow Key ###

### Isyu 459: Aktibong pag-lock ng scanner ###

### Isyu 460: Magdagdag ng scan progress dialog ###

### Isyu 461: Magdagdag ng help file para sa mabilis na pag Start ng addon ###

### Isyu 462: Pagsusuri: Patch/Pagsusuri: SSLSocketFactory na mayroong mga TLS enabled and default Cipher option ###

### Isyu 466: Ilipat ang Port Scan extension sa ZAP extensions project ###

### Isyu 468: Mag- upgrade ng SQL Injection rule sa 'release' ###

### Isyu 469: Pahintulutan ang anti csrf token na maidagdag at tanggalin sa pamamagitan ng API ###

### Isyu 471: Ilipat ang BeanSell extension sa mga ZAP extensions project ###

### Isyu 472: ang Spider ay pinahihintulutan ang UI panel sa daemon mode ###

### Isyu 473: Pahintulutan ang add-ons sa pagtanggal ng mga view/component na idinagdag sa mga message panel ###

### Isyu 474: Itaguyod ang quick start sa pag alis ng status ###

### Isyu 478: Payagan na piliin na magpadala ng mga pinamamahalaang cookies ng ZAP sa isang header ng kahilingan ng Cookie at itakda ito bilang default ###

## Tignan din ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Panimula</a></td>
   <td>ang panimula sa ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpReleasesReleases" rel="nofollow">Releases</a></td>
   <td>ang kabuuang hanay ng mga release</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpCredits" rel="nofollow">Credits</a></td>
   <td>ang mga tao at mga grupo na ginawang posible ang release na ito</td>
  </tr> 
 </tbody>
</table>