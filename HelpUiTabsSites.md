# Tab ng mga site #

Ang tab ng mga site ay nagpapakita sa lahat ng mga URL na nabisita sa isang kahoy na istraktura.
Maari ka'ng pumili ng kahit anong mga noda sa loob ng kahoy upang mapakita ang rekwest at tugon para sa URL na nasa loob mga tab na may katuturan.


## Kanang pagpindot ng menu ##

Ang kanang pagpindot sa isang noda ay magdadala pataas ng isang menu na magpapahintulot sa iyo na:

### Pag-atake ###

Ang Pag-atake na menu ay mayroong sumusunod na mga submenu:

#### Aktibong PagScan... ####

Ito ay maglulunsad ng [Aktibong Pagscan][] dialogo na magpapahintulot sa iyo na magpasimula ng [aktibong pagscan][] na may panimulang punto na itinakda sa rekwest na iyong pinili.


#### Ispayder... ####

Ito ay maglulunsad sa [Ispayder][] dialogo na magpapahintulot sa iyo na simulan ang [ispayder][] na may panimulang punto na itinakda sa rekwest na iyong pinili.


### Isali sa Konteksto ###

Ang menung ito ay magpapahintulot sa iyo na isali ang napiling mga noda at sa lahat ng kanilang mga subordinado sa natukoy [na konteksto][].
Ikaw din ay mayroong apgpipilian na gumawa ng bagong konteksto.
Ang [Mga Konteksto ng Sesyon][] dialogo na makikita upang magpapahintulot sa iyo na gumawa ng kahit anong mga karagdagang pagbabago.

### Huwag isali mula sa Konteksto ###

Ang menung ito ay magpapahintulot sa iyo na huwag isali ang mga napiling mga noda at sa lahat ng kanilang mga subordinado mula sa natukoy [na konteksto][].
Ang [Mga Konteksto ng Sesyon][] na dialogo ay makikita upang magpapahintulot sa iyo na gumawa ng kahit anong mga karagdagang pagbabago.

### I-flag bilang konteksto ###

Ang menung ito ay mayroong sumusunod na mga submenu para sa bawat [mga konteksto][na konteksto] na iyong binigyan ng kahulugan:

#### *Pangalan ng konteksto* Binase sa Form na request ng Auth na Pag-login ####

Ito ay magkikilala sa mga natukoy na noda bilang isang login na rekwest para sa natukoy na konteksto.
Ikaw ay maaring magkaroon lamang ng isang noda na nakilala sa isa sa kahit anong konteksto.
Ang [Authentikasyon ng Konteksto ng Sesyon][] ang screen ay makikita upang magpapahintulot sa iyo na gumawa ng kahit anong mga karagdagang pagbabago.

#### *Pangalan ng konteksto* Noda na pinapagana sa datos ####

Ito ay magkikilala sa natukoy na noda bilang [Nilalaman na pinapagana sa datos][] para sa natukoy na konteksto.
Ang [Istraktura sa Koneksto ng Sesyon][] ang screen ay makikita upang magpapahintulot sa iyo na gumawa ng kahit anong mga karagdagang pagbabago.

### Ibukod mula sa ###

Ang menung ito ay may sumusunod na mga submenu:

#### Proxy ####

Ito ay magbubukod sa mga napiling mga noda mula sa proxy. Ito ay mapo-proxy parin sa pamamagitan ng ZAP pero hindi makikita sa kahit anong mga tab.
Ito ay maaring magamit upang mapasawalang bahala ang mga URL na alam mong hindi ugnay sa sistema na kasalukuyan mong tini-test.
Ang mga noda ay maaring mapasali ulit gamit ang [Mga Katangian ng Sesyon][] na dialogo

#### Iskaner ####

Ito ay magpipigil sa mga napiling mga noda na aktibong ma-scan.
Ang mga noda ay maaring mapasali ulit gamit ang [Mga Katangian ng Sesyon][] na dialogo

#### Ispayder ####

Ito ay magpipigil sa mga napiling mga noda na ma-ispayder.
Ang mga noda ay maaring mapasali ulit gamit ang [Mga Katangian ng Sesyob][Mga Katangian ng Sesyon] na dialogo

### Burahin ###

Ito ay magbubura ng noda at sa lahat ng mga anak nito mula sa ZAP.
Gayunpaman sila ay maari pa ring madagdag pabalik, upang papigilan itong gumamit ng 'Ibukod mula sa' na mga menu.

### Pag-break... ###

Ito ay magdadala pataas sa isang bagong window na magpapahintulot sa iyo na italaga ang [punto ng pagbreak][] sa URL na iyan.
Ang punto ng pagbreak ay pinagkakahulugan gamit ang regular na ekspresyon. Kung gusto mong bumisita ng URL na magtutugma nitong ekspresyon kaya ang ZAP ay magsasansala nito at magpapahintulot sa iyo na baguhin ang rekwes at/o ang tugon.

### Mga alerto para sa nodang ito ###

Kung ang napiling URL ay mayroong [mga alerto][] na kaugnay nito kaya sila ay malilista sa ibaba ng menung ito.
Ang pagpili sa isa sa mga alerto ay magiging dahilan ng pagpapakita nito.

### Muling Pagresend... ###

Ito ay magdadala pataas sa [Dialogo ng Pagresend][] na magpapahintulot sa iyo na muling ipadala ang rekwest pagkatapos gumawa ng kahit anong mga pagbabago nito na gusto mo.

### Bagong Alerto... ###

Ito ay magdadala palabas ng [Magdagdag ng Alerto na dialogo][] na magpapahintulot sa iyo na manual na italaga ang isang bagong [alerto][mga alerto] laban sa rekwest na ito.

### Ipakita sa Kasaysayan na tab ###

Ito ay magpapakita sa napiling noda sa loob ng [Kasaysayan na tab][].

### Buksan ang URL sa loob ng Browser ###

Ito ay magbubukas ng URL sa napiling noda sa iyong default na browser.

### Gumawa ng anti CSRF na pangtest na form ###

Ito ay magbubukas ng URL na magbibigay sa iyo ng isang nagawang form para sa pagtest ng mga isyu ng CSRF.
Ito ay mapapagana lamang para sa mga POST na rekwest, kung ang API na pinaga at ang Java ay sumusuporta ng pagbukas ng mga URL sa loob ng browser sa iyong plataporma.

### Mag-refresh sa kahoy ng mga Site ###

Kadalasan ang kahoy ng mga Site ay maaring maling makita - ang opsyong ito ay muling magpapalabas nito.

## Tingnan din ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Pangkalahatang Ideya ng UI</a></td>
   <td>para sa pangkalahatang ideya ng interpeys ng tagagamit</td>
  </tr> 
 </tbody>
</table>


[Aktibong Pagscan]: HelpUiDialogsAdvascan
[aktibong pagscan]: HelpStartConceptsAscan
[Ispayder]: HelpUiDialogsSpider
[ispayder]: HelpStartConceptsSpider
[na konteksto]: HelpStartConceptsContexts
[Mga Konteksto ng Sesyon]: HelpUiDialogsSessionContexts
[Authentikasyon ng Konteksto ng Sesyon]: HelpUiDialogsSessionContext-auth
[Nilalaman na pinapagana sa datos]: HelpStartConceptsDdc
[Istraktura sa Koneksto ng Sesyon]: HelpUiDialogsSessionContext-struct
[Mga Katangian ng Sesyon]: HelpUiDialogsSessionSessprop
[punto ng pagbreak]: HelpStartConceptsBreakpoints
[mga alerto]: HelpStartConceptsAlerts
[Dialogo ng Pagresend]: HelpUiDialogsResend
[Magdagdag ng Alerto na dialogo]: HelpUiDialogsAddalert
[Kasaysayan na tab]: HelpUiTabsHistory