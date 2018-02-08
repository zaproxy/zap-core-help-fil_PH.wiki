# Inilabas na 2.7.0 #

Ito ay pagsasaayos ng isang bug at mas papagandahin ang paglabas nito, kung saan ang Java 8 ay nangangailangan ng minimum.

Mga ilang makabuluhang mga pagsasaayos kasama ang:

 *  Kasama ng default ang inilunsad na Browser - pinapayagan ka nito na ilunsad ang mga browser mula sa ZAP para sa pagsasaayos ng kinatawan sa pamamagitan ng ZAP at pabayaan ang sertipiko ng mga babala dahil sa ugat ng sertipiko ng ZAP.
 *  Payagan ang ZAP na makinig ng maraming mga adres/ports
 *  Suportahan ang indikasyon ng pangalan ng serber
 *  Nabagong NTLM engine implementation - ang mga kasong mga isinasaayos nito kung saan ang dominyo ay napatunayan at pinagbuti ang interoperability kasama ang ibang mga (serber) NTLM implementations
 *  Maraming mga bagong API endpoints - tingnan ang mga detalye sa ibaba

Tandaan kung meron kang anumang mga problema dito sa inilabas na ito kung gayon mayroon ring bagong 'Impomasyong Tulong/Suporta...' Ang pagpipilian ng mga gamit upang ang mga ilalaan ay ang mahahalagang impormasyon tungkol sa iyong instilasyon ng ZAP kung saan kailangan mong magsama ng kahit anung mga isyu na nilikha.

## Mga Pagpapahusayin: ##

 *  Isyu 1015 : Suportahan ang indikasyon ng pangalan ng serber
 *  Isyu 1313 : Ispayder - Payagan ang konpigurasyon ng limitadong sukat ng mga pagsagot ng parseable
 *  Isyu 1604 : Mag-angkat ng payl ng patakaran sa pamamagitan ng API
 *  Isyu 1620 : Magdagdag ng endpoint para makakuha ng bilang ng mga alerto na nakagrupo ayon sa antas ng panganib
 *  Isyu 1681 : Baguhin ang 'Aktibong Pagsusuri' para makita ang huling n na mga kahilingan kaysa sa mga nauna
 *  Isyu 2411 : Balaan kung ang daynamik na SSL na ugat ng sertipiko ng CA ay natapos na
 *  Isyu 2615 : Salain ang mga ulat ng ZAP para makita ang taas ng panganib ng mga gamit
 *  Isyu 3040 : Ilabas ang mga nilalaman ng param tab
 *  Isyu 3101 : Payagan ang mga nadagdag na gamitin ang Semantic Versioning
 *  Isyu 3156 : Gamitin ang G1 bilang default ng taga kolekta ng basura
 *  Isyu 3253 : Ilabas ang URLs bawat konteksto
 *  Isyu 3365 : Ang pagpapahusay: Magdagdag ng Global Exclude default patterns
 *  Isyu 3367 : Ilantad ang home ng ZAP dir path sa pamamagitan ng ZAP API
 *  Isyu 3374 : Iayos ang paboritong hanay ng widths upang mas marami ang gumagamit
 *  Isyu 3381 : i18n ang buod ng ekstensyon ng mga pangalan
 *  Issu 3387 : Payagan ang esc upang maisara ang AbstractFormDialog
 *  Isyu 3392 : Ipakita ang lahat ng mga mensahe na ipinadala sa pamamagitan ng Ispayder
 *  Isyu 3395 : Magdagdag ng pagpipilian sa ispayder anonymously kasama ang isang sesyon
 *  Isyu 3398 : Magdagdag ng limitasyon ng mga pabago-bagong halaga ng Global iskrip
 *  Isyu 3404 : Magdagdag ng bagong Default CSRF Token para sa OWASP CSRF Guard
 *  Isyu 3408 : Pagbutihin ang paghawak ng mali habang naglalagay muli ng mga pagpaipilian
 *  Isyu 3443 : Ilantad ang mga alerto ng mga pagpipilian sa pamamagitan ng ZAP API
 *  Isyu 3446 : Pagpapahusay: Magdagdag ng abilidad para sa paglabas ng Site Map sa pamamagitan ng pagpipilian ng konteksto
 *  Isyu 3457 : Payagan na salain ang buod ng mga nakakakita sa pamamagitan ng pagbase sa URL
 *  Isyu 3460 : Pagpapahusay: Maglaan ng tulong upang hanapin ang Log directory sa UI
 *  Isyu 3461: Pagpapahusay: Ang Browse API ay hindi gumagana habang ang browser ay hindi nagagamit ang ZAP bilang kinatawan
 *  Isyu 3476 : Payagan ang mga patakarang pasibo para makapili ng tipo ng mga mensahe
 *  Isyu 3481 : Ilabas ang mga tables sa pamamagitan ng UI
 *  Isyu 3498 : Pagpapahusay ng menor: suportahan ang parehong mga hanay sa paghahanap ng mga resulta bilang Tab ng kasaysayan
 *  Isyu 3500 : Payagan na pamahalaan ang mga mensahe ng mga tags sa maramihang mga tabs
 *  Isyu 3508 : Gumamit ng mas bagong ECMAScript engine kung maaari
 *  Isyu 3514 : Payagan na makuha ang maraming mga mensahe sa ID
 *  Isyu 3521 : Pagpapahusay ng kahilingan: Magdagdag ng pangsala para sa Pasibong Pagsuri ng mga Pagpipilian ng mga Patakaran sa Panel
 *  Isyu 3527 : Baguhin ang iskrip ng baseline para suportahan ang payton 3
 *  Isyu 3529 : payagan na magdagdag ng mga tags kasama ang pasibong mga patakaran
 *  Isyu 3533 : Ang karagdagan ng Table export buttons
 *  Isyu 3539 : Pagpapahusay: kolektahin ang mga mensahe sa pagsuri bago ang aktibong pagsusuri
 *  Isyu 3552 : Ilantad ang mga mensahe ng mga tags sa pamamagitan ng ZAP API
 *  Isyu 3559 : Ang pagpipilian ng ZAP API sa ulat ng output sa JSON format
 *  Isyu 3574 : Ipakita ang karagdagang pangalan sa mga Ekstensyon ng panel
 *  Isyu 3587 : Payagan na gumamit ng sistema ng lokal para sa formatting
 *  Isyu 3594 : Ang abilidad ng ZAP API ay tintukoy ang mga dominyon/mga adres mula sa API na magdadala
 *  Isyu 3595 : Mag-limbag ng mga args at maling mensahe kapag bigo sa parse args
 *  Isyu 359 : Palaging umatake sa Data Driven Nodes
 *  Isyu 3619 : Ipakita ang plugin bilang OFF, sa patakaran ng mga panel, kung hindi gumagana
 *  Isyu 3626 : Payagan na mabura ang mga mensahe kasama ang keyboard shortcut
 *  Isyu 3676 : Pagpapahusay: Burahin ang solong alerto gamit ang api
 *  Isyu : Gamitin ang bilang ng spinner para sa koneksyon ng timeout
 *  Isyu 3686 : Payagan na piliin ang mga alerto ng CWE/WASC IDs at pinagmumulan
 *  Isyu 3688 : Ipakita ang nagsusuri ng ID/pangalan ng tab ng alerto
 *  Isyu 3691 : Ginawang makabago at pino ang mga ulat ng HTML
 *  Isyu 3700 : Tiyakin ang panel kasama ang patunay na ang mga mali ay nakikita
 *  Isyu 3714 : Ispayder - iulat ang \# ay bagong mga endpoints na natuklasan
 *  Isyu 3727 : Sites Tree Alpha Sort ay kailangan pabayaan ang pamamaraan ng HTTP
 *  Isyu 3733 : Ascan API - Ibalik ang alerto sa bawat bilang ng nagsusuri
 *  Isyu 3739 : Payagan na laktawan ang nakabinbin na mga nagsusuri
 *  Isyu 3765 : Ipakita ang alerto sa bilang sa Pagsuri ng Progreso ng Diyalogo
 *  Isyu 3769 : Magdagdag ng magsisiyasat sa mga babaguhin na toolbar button
 *  Isyu 3770 : Linawin ang mga dockerfiles
 *  Isyu 3782 : Magdagdag ng msg at bilang ng alerto sa mga aktibong pagsusuri na makita ang API
 *  Isyu 3787 : Magdagdag ng pasibong pagsuri para mag-timeout
 *  Isyu 3793 : Payagan na masala ang keyboard ng mga pagpipilian na panel
 *  Isyu 3808 : nadagdag ang bare docker ng imahe sa payl
 *  Isyu 3810 : Idagdag ang JSON output na suporta sa zap-full-scan.py
 *  Isyu 3818 : Baguhin ang kanang pag-click ng "Magpadala muli..." sa "Magpadala sa manwal na kahilingan sa editor"
 *  Isyu 3836 : Payagan ang IPv6 loopback adres para ma-access ang API gamit ang default
 *  Isyu 3837 : Magdagdag ng anoncsrf bilang pangalan ng anticsrf token
 *  Isyu 3851 : I-ispayder ang bagong pagsuri ng UI consistency
 *  Isyu 3871 : I-default ang pagsisiyasat sa mga pagbabago sa pag-uumpisa
 *  Isyu 3878 : Suportahan ng persistent ang mga koneksyon sa API
 *  Isyu 3910b : Payagan na lumaktaw ang mga nagsusuri sa pamamagitan ng API
 *  Isyu 3918 : Pinabuti ang docker payl
 *  Isyu 3922 : Refactor ang target ng pag-access sa mga iskrip ng docker
 *  Isyu 3931 : Pagpapahusay ng menor ay tunay na malaki ang pagtugon sa katawan ng mensahe
 *  Isyu 3977 : Isama ang mga mensahe ng ispayder habang pinagkukumpara ang mga sesyon
 *  Isyu 3983 : Payagan ang ZAP na makinig sa maramihang mga adres/at mga port
 *  Isyu 3992 : Payagan na paganahin ang code folding sa katawan ng mga nakikitang text
 *  Isyu 3993 : magdagdag ng seguridad na checkbox sa callback na pagpipilian ng diyalogo.
 *  Isyu 4001 : Payagan na burahin ang konteksto kasama ang keyboard shortcut
 *  Isyu 4049 : Payagan na burahin ang mga alerto kasama ang keyboard shortcut
 *  Isyu 4053 : AlertViewPanel linya ng wrapping
 *  Isyu 4055 : Bagong isplash iskrin
 *  Isyu 4061 : Baguhin ang pagpapatupad ng NTLM engine
 *  Isyu 4063 : Patunayan na ang -cmd at -daemon are parehong hindi magkasama
 *  Isyu 4066 : Pagbutihin ang mga mensahe na mali sa iskrip ng API

## Mga pagsasaayos ng Bug: ##

 *  Isyu 765 : Ang Ctrl-F key ay hindi gumagana sa pagpapadala muli/manwal na kahilingan ng mga diyalogo ng editor
 *  Isyu 1222 : maling positibo: XSS ay sinusuri
 *  Isyu 1984 : Ang mga alerto ng API ay kailangan lagi ang 'ebidensya' (at sa lahat ng ibang mga keys)
 *  Isyu 2375 : Hindi pwede na palitan ang Mode ng walang pangunahing tool bar
 *  Isyu 2496 : Inuulat lamang ng ZAP ang unang alerto sa array
 *  Isyu 2744 : Hindi pwede na paganahin/hindi paganahin ang gumagamit ng pinilit sa moda ng walang pangunahing tool bar
 *  Isyu 2756 : Ang klase ng pagsasaling ng deadlock habang nagsasalin ang httpsender iskrip mula sa tawag ng API at pag-i-ispayder
 *  Isyu 2989 : Huwag idirekta ang kasaysayan ng hindi naitala habang pinapadala muli ang kahilingan
 *  Isyu 3154 : Pagsasagawa ng kautusan sa mga Plugin Diplayed sa pagsuri ng progreso ng mga detalye, Progreso na Tab
 *  Isyu 3207 : Ang kasaysayan ng tab ay klaro habang ang sesyon ay persisted
 *  Isyu 3284 : Tanggapin ang mga underscores sa hostnames
 *  Isyu 3289 : Ang kinatawan ay hindi kasama ang URLs na pinroseso sa pamamagitan ng ZAP
 *  Isyu 3350 : maling pagkumpara sa HTTP na mga mensahe sa mga queryEquals() na pamamaraan sa HttpMessage class
 *  Isyu 3351 : Ang url ay nawawala kapag pinipindot ko ito
 *  Isyu 3353 : Makikita ang ZAP API:contextList na pamamaraan ay mga ibinabalik ang string sa halip sa listhan ng JSON
 *  Isyu 3359 : Nawawala ang tulong ng mga detalye ng mga pagpipilian sa Koneksyon ng Screen
 *  Isyu 3363 : Ang Ispayder na mga mensahe na nakikita ay mga kasama sa Underused Tags Column
 *  Isyu 3377 : Ang ZAP ay hindi na nagkakarga ng non UTF8 ng mga iskrips
 *  Isyu 3382 : Ayusin ang "kamalian sa loob" sa ScriptAPI
 *  Isyu 3394 : Paganahin ang sesyon ng pagsubaybay sa (Cookie) pagpipilian na hindi persisted
 *  Isyu 3397 : Huwag mag tanggal ng isinalin na payl kung hindi na ito mga naroroon
 *  Isyu 3411 : Klaruhin ang cached certs habang isinasaayos ang ugat ng CA cert
 *  Isyu 3440 : Ang log eksepsyon ay habang naglaan ng config ba payl ay hindi maaaring suriin
 *  Isyu 3456 : Bug: Ihinto ang mga pagsuri wiped out habang ang sesyon ay persisting
 *  Isyu 3459 : Pagpapahusay: Ang Prescan Output ay nakakalito. Paki linaw.
 *  Isyu 3490 : Maling font ang pagsasalin sa linux
 *  Isyu 3531 : Ang mga iskrip ng docker ay maaaring tumigil sa "Mga talaan sa pasibong pagsuri" tila walang kasiguraduhan
 *  Isyu 3555 : Pagbabago ng pangalan ng sesyon, hindi nababago ang pangalan ng window
 *  Isyu 3571 : Ang dugtungan ay kailangan ng mga dependensya sa panahon ng pagdudugtong ng pagkarga
 *  Isyu 3590 : Magtakada ng istado ng instilasyon sa marketplace add-ons
 *  Isyu 3591 : Suriin ng tama ang add-on sa mga pagbabago sa dep calc
 *  Isyu 3620 : Ibalik ng tama ang mali sa nawawalang auth na mga parametro
 *  Isyu 3621 : I-sync ang HistoryReference cache sa ExtensionHistory
 *  Isyu 3632 : Huwag isarado ang sesyon habang nagpapapilt ng mga katangian nito
 *  Isyu 3633 : "gumawa ng Anti-CSRF Test Form" ay hindi gumagana
 *  Isyu 3648 : Tamang estado ng adv na pagpipilian sa Ispayder ng diyalogo
 *  Isyu 3667 : I-markdown ang ulat sa pamuhatan na iayos ang isyu
 *  Isyu 3673 : API: senHarRequest mga resulta ng kamalian kung ang mga pag-redirect ay totoo
 *  Isyu 3675 : Ang mga site ng punong pagpipilian ay pinapakita lamang ang URLs sa saklaw na hindi gumagana
 *  Isyu 3692 : zap-api-scan.py tamang daan ng paghahawak
 *  Isyu 3696 : Tamang API na pagtugon sa outgoing na mga binago sa kinatawan
 *  Isyu 3703 : org.parosproxy.pros.paros.db.DatabaseException: java.sql.SQLException: Hindi maaaring i-executeUpdate() ang isyu o i-executeLargeUpdate() para sa mga SELECT
 *  Isyu 3711 : Ang sesyon ng mga snapshot ay maaaring "masira" ng tumatakbo ang pagsusuri
 *  Isyu 3723 : Maayos na i-reset ang Database ng mga pagpipiliang panel
 *  Isyu 3748 : Awtomitakong laktawan ang umaasang mga nagsusuri
 *  Isyu 3759 : Baguhin ang check na bersyon sa zap.sh iskrip para sa Java 9
 *  Isyu 3771 : Ang add-on na mga payl ay hindi nabago habang tumatakbo ang bagong ZAP/bersyon ng buod
 *  Isyu 3779 : Hindi mabuksan ang window ng pagpapadalang muli dahil sa nawawalang font
 *  Isyu 3799 : Ideklara ang ExtensionDynSSL bilang suportang mababang mem
 *  Isyu 3825 : Ipakita ang kamalian kung nabigo sa pag-aktibo ang sertipiko
 *  Isyu 3827 : mysql NULL ay mahalaga sa kung saan ang sugnay
 *  Isyu 3832 : Ang mga mali sa Input Vector Templates
 *  Isyu 3849 : Pscanrule na naglalaman ng tipo ng nawawala ay hindi gumagana kasama ang mga mensahe ng ispayder
 *  Isyu 3854 : maling whilst gamit ang API - Maling ExtensionManagement - Hindi pwede na ang mga gumagamit ay persist
 *  Isyu 3889 : Initialise ang pinagmulan ng alerto palage
 *  Isyu 3895 : JSON Input Vector ay mga bigo kung ang string ay may sumipi na mga chars
 *  Isyu 3907 : I-normal ang base ng kaanyuan sa login URL ng pagpapatunay/pag-gamit
 *  Isyu 3912 : VariantDirectWebRemotingQuery ay maaaring mabitin sa walang hanggang loop
 *  Isyu 3914 : Gumamit ng ZapVersions.xml payl sa mga imahe ng docker
 *  Isyu 3927 : zap-full-scan sa docker ay sumusubok na maabot ang panlabas na network
 *  Isyu 3955 : Database ay masyadong maliit para hawakan ang malaking login na kahilingan ng mga katawan
 *  Isyu 3965 : Ang walang laman na ulunan ng Cookie ay dahilan ng mga kamalian
 *  Isyu 3969 : Logged in/out ay mga tagapaghiwatig ay hindi persisted habang klaro
 *  Isyu 4004 : zap.bat ay hindi maaaring gamitin ang %USERPROFILE% sa halip na %HOMEDRIVE%%HOMEPATH%
 *  Isyu 4013 : Pagpapadala sa Callback Endpoint habang ang kinatawan ay nagsisilbi sa pamamagitan ng ZAP na mga log ay isang mali
 *  Isyu 4014 : Ang isyu kapag tinatangka na huwag pakialaman ang lahat ng mga patakaran para sa isang URL
 *  Isyu 4028 : Balaan kapag siniyasat lahat ng mga maling binago
 *  Isyu 4056 : Gumamit ng kaharian bilang isang dominyon para sa awtentikasyon ng NTLM
 *  Isyu 4065 : Ang pagbura ng isang parent URL sa Kasaysayan ng tab ay hindi maaaring mabura sa lahat ng mga child URLs

## Ang labag na mga pagbabago ng ZAP API: ##

### Awtentikasyon ng AKSYON / setAuthenticationMethod ###

Ang tipo ng awtentikasyon "formBasedAuthentication" ay kinakailangan ngayon ang pag-login sa URL sa bumubuo ng encoded lage. Ang pagbabago ay tinitiyak na ang login sa URL ay ginamit/pinadala bilang ito ay tinukoy. Noon tinatanggap nito ng bahagyang na-encode na mga URL pero muli nilang ini-encode kapag ginamit na, potensyal itong patungo sa iba't ibang URL na ginamit/pinadala.

### Tingnan ang Konteksto / contextList ###

Itong pagbabago ay makakasira ng mga mamimili na inaalisa ang salita ng manwal/kuhanin ang mga pangalan mula sa string. Ang straktura ng datos ay ibinalik ng maayos na pagbabago na nakahiwalay ang pangalan:

> ``````````
> {"contextList":["konteksto 1","Konteksto 2"]}
> ``````````

at:

> ``````````
> <contextList type="list"> <contextName>Kontekstong isa</contextName> <contextName>Kontekstong dalawa</contextName> </contextList>
> ``````````

sa halip na:

> ``````````
> {"contextList":"[Kontekstong isa, Kontekstong dalawa]"}
> ``````````

at:

> ``````````
> <contextList>[Kontekstong isa, Kontekstong dalawa]</contextList>
> ``````````

### Tingnan ang buod / setOptionUseProxyChain ###

Binago para bumalik `BIGO` kung ang kinatawan ay outgoing ito ay hindi pinapagana (Dahil ang kailangan na adres/hostname ay hindi nai-set noon), bago bumalik palage ito `OK`.

## ZAP API binago ang mga Endpoint: ##

### Tingnan ang buod / mga alerto ###

Idinagdag na pagpipilian ang riskld parametro sa pagpapadali ng pagsala ay mapanganib. Kung saan ang riskld ay nasa 0 na nagbibigay ng kaalaman at 3 para sa mataas.

### Tingnan ang buod /BilangNgMgaAlerto ###

Idinagdag na pagpipilian ang riskld parametro sa pagpapadali ng pagsala ay mapanganib. Kung saan ang riskld ay nasa 0 na nagbibigay ng kaalaman at 3 para sa mataas.

### Tingnan ang buod / mga url ###

Magdagdag ng pagpipilian `baseurl` parametro, sa pagsala ng mga URL ay bumalik.

### Tingnan ang ascan / mga pagsuri ###

Binago na rin ang pagbalik ng kabuuang bilang ng mga alerto na itinaas at mga mensahe na pinadala sa panahon ng bawat pagsuri.

### Tingnan ang ascan / scanProgress ###

Binago na rin ang pagbalik ng kabuuang bilang ng mga alerto na itinaas sa pamamagitan ng bawat nagsusuri.

## ZAP API Ang bagong mga Endpoint: ##

### Tingnan ang buod / alertsSummary ###

Ang isang bagong makikitang lagom para sa mga alerto ay ang mga dini-display ng mga bilang ng mga alerto bawat antas ng panganib. Opsyonal, naisala sa pamamagitan ng halaga ng baseurl.

> ``````````
> {"Mataas":0,"Mababa":132,"Katamtaman":39,"Impomasyon":153}
> ``````````

### Tingnan ang buod / messagesByld ###

Ang mga pagkuha ng mga mensahe ng HTTP kasama ng ibinigay na mga ID.

### Tingnan ang buod / messagesHarByld ###

Ang mga pagkuha ng mga mensahe ng HTTP kasama ng ibinigay na mga ID, sa pag-ayos ng HAR.

### Tingnan ang buod /optionAlertOverridesFilePath ###

Ang mga pagkuha ng mga daan sa payl kasama ng mga override na alerto.

### Tingnan ang buod / optionMaximumAlertInstances ###

Ang mga pagkuha ng pinamataas na bilang ng alerto ng mga instance para isama sa isang ulat.

### Tingnan ang buod / optionMergeRelatedAlerts ###

Kung ang mga pagkuha o hindi na kaugnay ang mga alerto na maaaring ipagsama sa kahit na anung mga ulat na binubuo.

### Tingnan ang buod / zapHomePath ###

Ang mga pagkuha ng daan sa tahanan ng ZAP directory.

### Tingnan ang mga localProxy / mga additionalProxy ###

Ang mga pagkuha ng lahat ng mga karagdagang mga kinatawan na na-configure.

### Tingnan ang ispayder / optionAcceptCookies ###

Kung ang mga pagkuha o hindi prinoseso ang ispayder ay kailangan na tanggapin ang mga cookie habang nag-i-ispaydering.

### Ang Aksyon ng buod / deleteAlert ###

Ang alerto ay mga binura kasama ang ibinigay na ID.

### Ang Aksyon ng buod / setOptionAlertOverridesFilePath ###

Ang mga itatakda (o mga klaro, kung wala ng laman) ang daan sa payl kasama ang mga override.

### Ang Aksyon ng buod / setOptionMaximumAlertInstances ###

Ang mga itatakdang pinakamataas ang bilang ay alerto ng mga instance sa pagsama sa isang ulat. Ang halaga ng sero ay itinuturing na walang limitasyon.

### Ang Aksyon ng buod / setOptionMergeRelatedAlerts ###

Kung ang mga itatakda o hindi kaugnay ng mga alerto na maaaring masama sa kahit anung mga ulat na binubuo.

### Ang aksyon ng ascan / importScanPolicy ###

Ang patakaran ng pagsuri ay mga angkat gamit ang ibingay na payl sa daan ng sistema.

### Ang Aksyon ng ascan / skipScanner ###

Ang nagsusuri ay may mga laktaw gamit ang mga ID ng pagsuri at ng nagsusuri.

### Tingnan ang mga localProxy / addAdditionalProxy ###

Ang isang bagong kinatawan na mga idinagdag ang mga detalye na isinuplay. Tingnan ang [Mga pagpipilian ng lokal na mga kinatawan ng iskrin][] para sa mga detalye ng mga parametro.

### Tingnan ang mga localProxy / removedAdditionalProxy ###

Tanggalin ang mga nadagdag na kinatawan kasama ang tinukoy na adres at port.

### Ang aksyon ng ispayder /mga setOptionAcceptCookie ###

Kung ang mga itinakda o ang hindi pagproseso ng ispayder ay hindi dapat tanggapin ang mga cookie habang nag-i-ispaydering.

## Ang mga detalye ng mga kahinaan ##

Ang mga sumusunod na mga kahinaan ay inuulat sa dating bersyon ng ZAP.
Maraming salamat sa lahat ng mga mananaliksik na may mga etikal na ulat na mga isyu para sa atin sa pamamagitan ng ating [bug na programang mapagbigay][].
Kung kailangan ninyo ng mga detalye tungkol dito sa kahinaan mangyari lamang na makipag-ugnayan po kayo sa amin.

### Ang mga window na mga taga alis ng mga isinalin na mga kahinanaan sa DLL Hijacking ###

Ang mga ZAP window na taga alis ng mga isinalin para sa 2.6.0 ay mahina sa DLL Hijacking sa mga window. Ito ay kahinaan sa pangatlong partido na taga salin ng install4j na ngayon ay naisaayos na.
Tandaan na ito ay magaganap lamang kung ang malisosyong DLL ay nasa daan na mismo.

**Kredito: Sajeeb Lohani (sml555) ng Bulletproof ZDS**

## Maaari ring tingnan ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpIntro" rel="nofollow">Pambungad</a></td>
   <td>ang pambungad sa ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpReleasesReleases" rel="nofollow">Mga inilbas</a></td>
   <td>ang buong kabuuan ng mga inilabas</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpCredits" rel="nofollow">Mga Kredito</a></td>
   <td>ang mga tao at mga grupo na ginawa itong posible upang ito ay mailabas</td>
  </tr> 
 </tbody>
</table>


[Mga pagpipilian ng lokal na mga kinatawan ng iskrin]: HelpUiDialogsOptionsLocalproxy
[bug na programang mapagbigay]: https://bugcrowd.com/owaspzap