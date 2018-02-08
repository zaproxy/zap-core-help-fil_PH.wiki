# Pangkasaysayan na tab #

Ang Pangkasaysayan na tab ay magpapakita ng lahat ng mga hiling sa ayos kung paano sila nagawa.
Para sa bawat request maari mong makita:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Ang index ng hiling - bawat hiling ay may numero, nagsisimula sa 1</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Ang HTML na pamamaraan, e.g. GET o POST</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Ang URL na ni-request</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Ang HTTP response code</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Isang maikling buod kung ano ang kahulugan ng HTTP response</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Ang haba ng oras na kinuha ng buong request</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Kahit anong <a href="HelpStartConceptsAlerts" rel="nofollow">Mga Alerto</a> sa request</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Kahit anong <a href="HelpStartConceptsNotes" rel="nofollow">Mga Tala</a> na iyong nadagdag sa request</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Kahit anong <a href="HelpStartConceptsTags" rel="nofollow">Mga Tag</a>sa request</td>
  </tr> 
 </tbody>
</table>

Ang pagpili ng isang request ay magpapakita nito sa [Pangrequest na tab][] at [Pangtugon na tab][] sa ibabaw.


## Ang pangsala na toolbar ##

Ang pangsala na toolbar ay binigay upang magpapahintulot sa iyo na higpitan ang mga request na ipapakita.
Ang pagclick sa ![054.png][] Ang pangsala na button ay magpapakita ng [Ang Pangsala ng Kasaysayan na dialogo][].
Ang buod ng pangsala na kasalukuyang ginagamit ay nakikita sa kanan ng button.

## Kanang pagclick ng menu ##

Ang kanang pagclick ng isang noda ay magdadala pataas ng isang menu na magpapahintulot sa iyo na:

### Atake ###

Ang Pagatake na menu ay may kasalukuyang mga submenu:

#### Aktibong Pagscan... ####

Ito ay maglulunsad ng [Aktibong Pagscan][] dialogo na magpapahintulot sa iyo na simulan ang [aktibong pagscan][] kasama ang panimulang point na na-set sa request na iyong pinili.


#### Ispayder... ####

Ito ay maglulunsad ng [Ispayder][] dialogo na magpapahintulot sa iyo na simulan ang [ispayder][] kasama ang panimulang point na na-set sa request na iyong pinili.


### Isama sa Konteksto ###

Ang menung ito ay nagpapahintulot sa iyo na isali ang mga napiling mga noda at lahat ng kanilang mga subordinate sa natukoy [konteksto][].
Ikaw ay mayroon ding pagpipilian na gumawa ng bagong konteksto.
Ang [Mga Konteksto ng Sesyon][] dialogo na magpapakita sa magpapahintulot sa iyo na gumawa ng kahit anong madagdag na pagbabago.

### Ibukod mula sa Konteksto ###

Ang menung ito ay magpapahintulot sa iyo na ibukod ang napiling mga noda at lahat ng kanilang mga subordinate na natukoy [konteksto][].
Ang [Konteksto ng Sesyon][Mga Konteksto ng Sesyon] dialogo na makikita upang magpapahintulot sa iyo na gumawa ng kahit anong karagdagang pagbabago.

### I-flag bilag konteksto ###

Ang menung ito ay may sumusunod na mga submenu para sa bawat [mga konteksto][konteksto] iyong na natukoy:

#### *Pangalan ng konteksto* Batay-sa-Anyong Auth Login na pagrequest ####

Ito ay magpapakilala sa natukoy na noda bilang isang pagrequest ng login para sa natukoy na konteksto.
Ikaw ay maari lamang magkaroon ng isang noda na makikilala bilang ganito sa kahit anong isang konteksto.
Ang [Autotentikasyon ng Sesyong Pangkonteksto][] ang screen ay makikita upang magpapahintulot sa iyo na gumawa ng kahit anong mga karagdagang pagbabago.

#### *Pangalan ng konteksto*Noda na pinapagana ng datos ####

Ito ay makakakilala sa natukoy na noda bilang [Kontektsto na pinapagana ng datos][] para sa natukoy ka konteksto.
Ang [Istraktura ng Sesyong Pangkonteksto][] ang screen ay makikita upang magpapahintulot sa iyo na magdagdag ng kahit anong karagdagang pagbabago.

### Ibukod mula sa ###

Ang menung ito ay mayroong mga sumusunod na mga submenu:

#### Proxy ####

Ito ay magbubukod sa mga napiling mga noda mula sa proxy. Sila ay mapo-proxy parin gamit ang ZAP pero hindi makikita sa kahit anong mga tab.
Ito ay maari pa ring magamit upang hindi mapansin ang mga URL na alam mong walang kaugnayan sa sistema na kasalukuyan mong tini-test.
Ang mga noda ay maaring masama ulit gamit ang [Mga katangian ng Sesyon][] dialogo

#### Iskaner ####

Itoy ay magpipigil ng napiling mga noda na aktibong ma-scan.
Ang mga noda ay maaring masama ulit gamit ang [Mga Katangian ng Sesyon][Mga katangian ng Sesyon] dialogo

#### Ispayder ####

Ito ay magpipigil sa mga napiling noda na ma-ispayder.
Ang mga noda ay maaring masama ulit gamit ang [Mga Katangian ng Sesyon][Mga katangian ng Sesyon] dialogo

### Pamahalaan ang mga Tag... ###

Itoy ay magdadala palabas ng [Pamahalaan ang Mga tags na dialogo][] na magpapahintulot sa iyo na baguhin ang [mga tag][] na kaugnay sa request.

### Tandaan... ###

Itoy ay magdadala palabas ng [Magdagdag ng Note na dialogo][] na magpapahintulot sa iyo na itala ang [mga tala][] na kaugnay sa request.

### Burahin ###

Ito ay magbubura ng noda at lahat ng mga anak nito galing sa ZAP.
Gayunpaman sila ay maaring madagdag muli pabalik, upang maiwasan ito gamitin ang 'Ibukod mula sa' na mga menu.

### Pagbreak... ###

Ito ay magdadala palabas ng [Magdagdag ng Break Point na dialogo][] na magpapahintulot sa iyo na i-set ang break point sa URL na iyan.


### Mga alerto sa nodang ito ###

Kung ang napiling URL ay mayroong [mga alerto][] na kaugnay nito kaya sila ay malilista sa ibaba ng menung ito.
Ang pagpili ng isa sa mga alerto ay magiging dahilan upang ito'y makita.

### Muling isend... ###

Ito ay magdadala palabas ng [I-resend ang dialogo][] na magpapahintulot sa iyo na magresend ng request pagkatapos gumawa ng kahit anong mga pagbabago nito na gusto mo.

### Bagong Alerto... ###

Ito ay magdadala palabas ng [Magdagdag ng Pang-alerto na dialogo][] na magpapahintulot sa iyo na manwal na magtala ng bagong [alerto][mga alerto] laban sa request na ito.

### Ipakita sa Tab ng mga Site ###

Ito ay magpapakita ng napiling mensahe sa [Ang mga Site na tab][].

### Buksan ang URL sa Browser ###

Ito ay magbubukas ng URL ng napiling sa iyong default na browser.

### Mag-generate ng anti CSRF FORM na Pang-test ###

Ito ay magbubukas ng URL na magbibigay sa iyo ng na-generate na form para sa pag-test ng CSRF na mga isyu.
Ito ay maari lamang mapagana para sa mga POST na request, kung ang API ay napagana at ang Java ay sumusuporta ng pagbukas ng mga URL sa isang browser sa iyong plataporma.

## Tingnan rin ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Pangkalahatang ideya ng UI</a></td>
   <td>para sa pangkalahatang-ideya sa interface ng gumagamit</td>
  </tr> 
 </tbody>
</table>


[Pangrequest na tab]: HelpUiTabsRequest
[Pangtugon na tab]: HelpUiTabsResponse
[054.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/054.png
[Ang Pangsala ng Kasaysayan na dialogo]: HelpUiDialogsHist_filter
[Aktibong Pagscan]: HelpUiDialogsAdvascan
[aktibong pagscan]: HelpStartConceptsAscan
[Ispayder]: HelpUiDialogsSpider
[ispayder]: HelpStartConceptsSpider
[konteksto]: HelpStartConceptsContexts
[Mga Konteksto ng Sesyon]: HelpUiDialogsSessionContexts
[Autotentikasyon ng Sesyong Pangkonteksto]: HelpUiDialogsSessionContext-auth
[Kontektsto na pinapagana ng datos]: HelpStartConceptsDdc
[Istraktura ng Sesyong Pangkonteksto]: HelpUiDialogsSessionContext-struct
[Mga katangian ng Sesyon]: HelpUiDialogsSessionSessprop
[Pamahalaan ang Mga tags na dialogo]: HelpUiDialogsManagetags
[mga tag]: HelpStartConceptsTags
[Magdagdag ng Note na dialogo]: HelpUiDialogsAddnote
[mga tala]: HelpStartConceptsNotes
[Magdagdag ng Break Point na dialogo]: HelpUiDialogsAddbreak
[mga alerto]: HelpStartConceptsAlerts
[I-resend ang dialogo]: HelpUiDialogsResend
[Magdagdag ng Pang-alerto na dialogo]: HelpUiDialogsAddalert
[Ang mga Site na tab]: HelpUiTabsSites