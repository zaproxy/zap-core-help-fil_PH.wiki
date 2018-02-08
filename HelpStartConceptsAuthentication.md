# Pagpapatunay #

Pinamamahalaan ng ZAP ang iba't ibang uri ng pagpapatunay (tinatawag na **mga pamamaraan ng pagpapatunay**) na maaaring gamitin para sa mga website / mga webapp. Ang bawat **[Konteksto][]** ay may Paraan ng Pagpapatunay na tumutukoy kung saan dinidiktahan kung paano pamamahalaan ang patunay. Ang pagpapatotoo ay ginagamit sa paglikha ng mga Web Session na tumutugma sa tunay na webapp [Gumagamit][].

Upang makita kung ang mga tumugon na mensahe ay tumutugma sa mga web server para sa mga kahilingan na pinatotohanan isang grupo ng mga tagapagbatid ang maaaring mag ayos nito. Ang **Taga-pahiwatig ng Pag-login**, kapag kasalukuyang nasa loob ng mensahe sa pagtugon (na nasa header o sa laman), magpapakahulugan na ang pagtugon na mensahe ay nagpapatugma sa isang awtentikadong rekwest (e.g. presensya ng isang 'paglogout na link' o isang 'Maligayang pagdating ulit, Tagagamit X' na hulmahan). Sa pagkakatulad, ang **Paglog-out na tagapahiwatig** ay nagpapahiwatig ng isang hindi napatunayang rekwest (e.g. presensya ng isang 'paglogin na link'). Kung ang ZAP ay nakadetekta ng na paglog out na tagapahiwatig ito ay magpapatunay, kung hindi man ito ay mapapalagay na napatunay na at magpapatuloy katulad ng dati. Isa lamang (1) sa dalawang (2) tagapahiwatig ang kinakailangan para sa huwastong pagpapaandar. Sa kaso ng wala sa napahiwatig ang natukoy, lahat ng mga mensahe ay matuturing, sa default, na auwtentikado.

Upang matalaga ang isa sa **Paglog-in/Paglog-out na Tagapahiwatig**, alinman sa pagtype sa regex diretso sa loob ng *[Mga Katangian ng Sesyon][] na diyalogo -> Panel ng Awtentikasyon -> Paglog-in/Paglog-out na Tagapahiwatig na field*, alinman sa paghahanap ng isang awtentikadong mensahe sa Mga Sayt na Kahoy, piliin ito, buksan sa Pagtugon na View at piliin ang teksto na nais mong bigyan ng kahulugan bilang tagapahiwatig gamit ang mouse at piliin ang *I-flag bilang Konteksto... Paglog in/out na pahiwatig* opsyon sa kanang pagpindot ng menu.

Upang maisagawa ang awtentikasyon ng isang user sa isang website / sa loob ng isang webapp, ang Paraan sa Awtentikasyon ay magpapakahulugan kung paano ang awtentikasyon ay maisasagawa (ang proseso), habang ang mga kinakailangang mga kredential (ang eksaktong mga pakakakilanlan) ay umaasa sa tagagamit, kaya, sa ZAP, sila ay nakakompigura sa mga Tagagamit.

Ang generikang **pangunahing mga hakbang** na kinakailangan upang makompigura ang awtentikasyon para sa isang web na aplikasyon ay ang mga sumusnod:

1.  maayos na pagkompigura sa ZAP na [Konteksto][] para sa web na aplikasyon
2.  magset up ng [paraan ng pagpapamahala ng sesyon][] para sa konteksto sa isa na ginagamit ng iyong app
3.  magset up ng paraan ng awtentikasyon para sa konteksto:
    
    1.  magset up ng kahit isa sa *Pagpapahiwatig sa Paglog in* o sa *Pagpapahiwatig sa Paglog out*,
    2.  magkompigura sa paraan ng awtentikasyon para sa iyong aplikasyon, nagtutukoy sa lahat ng mga kinakailangan (sa kung ano ang makikita sa ibaba)
4.  magkompigura ng gurpo ng [mga tagagamit][Gumagamit] para sa konteksto na direktang tumutugma sa paraan ng awtentikasyon para sa konteksto

Ang mga paraan ng awtentikasyon ay maaring magamit sa iba't ibang mga lugar sa loob ng ZAP. Ang ibang mga halimbawa ay mapapaloob ng:

 *  pagbibigay kahulugan sa mga Tagagamit at awtomatikong paglogin
 *  pagtutuklas sa awtentikado/hindi awtentikadong mga estado
 *  pagsagawa ng awtomatikong muling pag-awtentiko

Iba't ibang mga paraan ng awtentikasyon ay na implementa at ang sistema ay sumusuporta ng madaling karagadagan sa bagong mga paraan, ayon sa kung ano ang mga kinakailangan ng tagagamit. Sila ang mga pangunahin na binigyan ng kahulugan sa ibaba.

### Manuwal na Awtentikasyon ###

Ang parang ito ay magpapahintulot sa mga tagagamit na isagawa ang awtentikasyon ng manual (e.g. pag-awtentiko sa loob ng browser habang nagpo-proxy gamit ang ZAP) at pagpili sa tugmang sesyon ng HTTP. Hanngang sa ang aktuwal na awtentikasyon ay kasalukuyang mong isinasagawa, ang paraang ito ay hindi sumusuporta ng muling pag-awtentika kung sakaling ang webapp ay maglog out na tagagamit.

Kapag gumagamit ng paraan ng awtentikasyong ito, ang pagkompigura ng Tagagamit para sa konteksto ay mangangailangang mamili ng isang awtentikadong sesyon ng HTTP.

### Awtentikasyon na Batay-sa-Anyo ###

Ang paraang ito ay ginagamit para sa mga website / webapp na kung saan ang awtentikasyon ay ginagawa sa pamamagitan ng pagsumite ng form o pagsagawa ng GET na rekwest upang a 'url ng paglogin' gamit ang 'username/password' na pares ng awtentikasyon na mga kredensyal. Muling pag-awtentika ay posible. Ang kompigurasyon ay maaring maisagawa gamit ang [Diyalogo ng Mga Konteksto ng Sesyon][Mga Katangian ng Sesyon] o gamit sa kontekstuwal na PopulMenu: *Iflag bilang... Paghiling ng Batay-sa-Anyo na Awtentikasyon sa Paglogin*.

Kapag gumagamit nitong paraan sa awtentikasyon, ang pagkompigura ng isang Tagagamit para sa konteksto ay mangangailangan ng pagset up sa *username/password* na pares ng mga kredensyal na magagamit para sa batay sa anyo na awtentikasyon.

### Awtentikasyon sa HTTP/NTLM ###

Ang paraang ito ay magagamit para sa mga website / webapp na kung saan ang awtentikasyon ay ipinapatupad gamit ang mekanismo sa HTTP o NTLM na Awtentikasyon na magsasapasok sa mga header ng HTTP na mensahe. Ang tatlong iskima ng awtentikasyon ay suportado: Pangunahin, Digest, at NTLM. Ang muling pag-awtentika ay posible, dahil ang mga header ng awtentikasyon ay mapapadala sa bawat awtentikadong pagrekwest. Ang kompigurasyon ay maaring maisagawa gamit ang [Diyalogo ng mga Konteksto ng Sesyon][Mga Katangian ng Sesyon].

Kapang gumagamit nitong paraan sa awtentikasyon, ang pagkompigura ng isang Tagagamit para sa konteksto ay mangangailangan ng pagset up sa *username/password* na pares ng mga kredensyal na magagamitsa HTTP/NTLM na awtentikasyon.

### Awtentikasyon na Base-sa-Script ###

Ang paraang ito ay kapaki-pakinabang para sa mga website / webapp na kung saan ang awtentikasyon ay mas komplikado at ang ibang kustom na mga script na naghahawak sa proseso ng awtentikayon ay kapaki-pakinabang. Upang magamit ang paraang ito, kailangan mo munang bigyan ng kahulugan ang script ng Awtentikasyon na magpapadala sa mga mensahe o magsasagawa ng ibang aksyon na kinakailangan ng iyong web na aplikasyon. Ang script na ito ay mapipili para magamit sa ibinigay na Konteksto at matatawag kapag ang awtentikasyon ay maisasagawa. Ang muling pag-awtentika ay posible. Ang kompigurasyon ang maaring magawa gamit ang [Diyalogo ng mga Konteksto na Sesyon][Mga Katangian ng Sesyon] at mangangailangan sa iyo na magkaroon ng Addon ng ZAP sa Scripts na Console na naka-instola mula sa Marketplace.

Kapag ginagamit ang ganitong pamamaraan ng pagpapatunay, sinasaayos ang mga User para sa konteksto ay nangangailangan ng pag-set up ng isang set ng mga parameter na tinukoy sa script. up sa grupo ng mga parametro na binigyan ng kahulugan sa script. Para sa iba pang mga detalye, tingnan ang ibinigay na mga halimbawa ng Awtentikasyon na Script.

## Halimbawa ng Kompigurasyon ##

Ang halimbawa ng kompigurasyon na nagpapakita kung paanon buong makompigura ang webapp na gumagamit ng *batay-sa-anyo na awtentikasyon* at *batay-sa-cookie na pamamahala ng sesyon* ay makikita sa ibaba:

1.  magset up ng konteksto para sa web na aplikasyon
2.  magset up ng paraan sa pamamahala ng sesyon sa *Pamamahala batay-sa-cookie na Sesyon*
3.  siguraduin na ang iyong browser ay nagpo-proxy sa lahat gamit ang ZAP at maglog sa loob ng iyong aplikasyon gamit ang browser
4.  pumunta sa ZAP at kilalanin ang rekwest na naisagawa para sa paglogin (kadalasan ay isang request ng HTTP na POST na naglalaman ng username at password at posible ng ibang mga elemento)
5.  kanang pagpindot sa rekwest at I-flag bilang Konteksto... Batay-sa-Anyo na Auth Login na Rekwest
6.  ang window ay mabubuksan kaagad na maglalaman sa URL ng rekwest at the mga parametro (kung mayroon). Gumamit ng dropdown na pagpipilian upang mapili kung saan sa mga parametro ang magtutugma sa username at sa password
7.  pagkatapos ay mangangailang mong sabihin sa ZAP kung paano matukoy kung ang awtentikasyon ay nagtagumpay o hindi. Maaring mong gawin ito sa pamamagitan ng pagset sa na-log in o na-log out na mga pahiwatig. Ito ang mga regex na mga pattern na kung saan, kung makikita sa loob ng tugon, ay magsasabi sa ZAP kung ito ay awtentikado o hindi (e.g. presensya ng isang http://example.com/logout link o ang presensya ng isang 'Maligayang pagdating, Tagagamit X'). Isa lamang sa kanila ang kinakailangan. Upang matalaga ang isa sa kanila, i-type ang regex diretso sa Mga Katangian ng Sesyon -> Awtentikasyon -> Paglog in na Pagpapahiwatig, maghanap ng awtentikadong mensahe sa Sites na Puno, piliin ito, at buksan ang Tugon na View at pillin ang teksto na nais mong bigyan ng kahulugan bilang pagpapahiwatig gamit ang mouse at pumili ng Iflag bilang Konteksto... Paglog-in na pagpapahiwatig na kanang-pagpindot na opsyong ng menu.
8.  magbigay ng kahulugan sa mas maraming tagagamit na kailangan mo sa Mga Katangian ng Sesyon -> seksyon ng mga Tagagamit.
9.  pagkatapos sa hakbang na ito, iba't ibang mga aksyon ang magagamit sa ZAP. Halimbawa, maari mo nang pumili ng user sa [Ispayder na dialogo][]. O, sa paggamit sa Puwersang Mode ng Tagagamit, maari mong puwersahin ang lahat ng mga interkasyon na dumadaan sa ZAP para sa bigay na Konteksto na manggagaling sa perspektibo ng Tagagamit. Ang Puwersang Mode ng Tagagamit ay pinapagana gamit ang dumaan-hanggang-sa-huli na button sa toolbar (ang isa na may user at lock) at kinokompigura gamit ang Mga Katangian ng Sesyon -> Puwersang Mode ng Tagagamit.

Ang kadalasang mga hakbang sa taas ay magagamit din sa ibang mga paraan ng awtentikasyon. Ang tanging mga bagay na maaring mabago kapag sinusubukang magkompigura ng awtentikasyon sa paggamit ng iba't ibang mga paraan ay ang mga step 3, 4, 5 at 6. Sa halip ng mga ito, pumili ng paraan ng awtentikasyon na kinakailangan mula sa drop-down na listahan at ikompigura kung ito ay kinakailangan. Karagdagang mga detalye patungkol sa pagkokompigura sa bawat uri ng awtentikasyon ay maaring itaas at [dito][].

## Nakompigura gamit ang ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiDialogsSessionContexts#auth" rel="nofollow">Ang Mga Katangian ng Sesyon na diyalogo</a></td> 
   <td></td> 
  </tr> 
 </tbody>
</table>

## Tingnan din ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="https://youtu.be/cR4gw-cPZOA" rel="nofollow">Pagtururo sa Youtube</a></td> 
   <td>sa Awtentikasyon, Pamamahala ng Sesyon at Pamamahala ng Mga Tagagamit na mga tampok ng ZAP [eksternal na link sa https://youtu.be/cR4gw-cPZOA].</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiOverview" rel="nofollow">Pangkalahatang Ideya ng UI</a></td> 
   <td>para sa pangkalahatang ideya sa interface ng tagagamit</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpStartConceptsConcepts" rel="nofollow">Mga tampok</a></td> 
   <td>na handog ng ZAP</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiDialogsSessionContexts" rel="nofollow">Mga Konteksto ng Sesyon na Diyalogo</a></td> 
   <td>para sa pangkalahatang ideya ng Mga Katangian ng Seayon</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpStartConceptsUsers" rel="nofollow">Mga Tagagamit</a></td> 
   <td>para sa pangkalahatang ideya ng mga Tagagamit</td> 
  </tr> 
 </tbody>
</table>


[Konteksto]: HelpStartConceptsContexts
[Gumagamit]: HelpStartConceptsUsers
[Mga Katangian ng Sesyon]: HelpUiDialogsSessionContexts#auth
[paraan ng pagpapamahala ng sesyon]: HelpStartConceptsSessionManagement
[Ispayder na dialogo]: HelpUiDialogsSpider
[dito]: HelpUiDialogsSessionContexts