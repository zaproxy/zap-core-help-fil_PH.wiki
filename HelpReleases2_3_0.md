# Release 2.3.0 #

And mga sumusunod na pagbabago ay ginawa sa release na ito:

## Mga Mahahalagang pagbabago: ##

### 'lite' na bersyon ng ZAP ###

Para sa release na ito kami ay nagbibigay ng *'lite'* na bersyon ng ZAP bilang karagdagan sa *'buo'* na bersyon. Ito ay eksaktong naglalaman ng parehong core code, pero ito lamang ay nagbibilang ng mas kaunting mga default na add-on. Siyempre, maaring mong i-download lahat ng mga 'nawawala' na mga add-on mula sa ZAP marketplace para -ma-upgrade' ang 'lite' na bersyon sa 'full'.
Ang *'lite'* na bersyon ay para sa mga taong bago sa seguridad na nangangailangan ng mababang inisyal na functionality na sana ay mas madaling masimulan. Ito rin ay magiging angkop para sa mga tao na naghahanap ng mas maliit na download o sa mga nais na eksaktong i-customize ang anumang add-ons na na-install.

### Suporta para sa panig-kliyente (browser) na mga pangyayari ###

Maari mo nang tingnan, maharang, manipulahin, ipadalang muli at magpalabo ng **mga pangyayari sa panig-kliyente**. Ito ay kinabibilangan ng postMessages, kaya maari mo ng tuklasin ang DOM batay sa XSS na mga kahinaan sa postMessages. Ito ang unang yugto ng isang serye ng planadong mga pagbabago upang suportahan ang pagsusuri ng mga AJAX at HTML5 application nang mas epektibo.

### Pinahusay na suporta ng pagpapatunay ###

Ang suporta ng ZAP sa pagpapatunay ay lubos na na naayos para madaling mapangasiwaan ang mga kumplikadong uri ng **paraan at mga sitwasyon ng pagpapatunay**. Naidagdag din ang suporta para sa mga itinakdang script na magpapahintulot sa iyo na pangasiwaan ang mga pamamaraan ng pasadyang pagpapatunay. Bukod pa rito, ang ZAP ay nag-uunawa na ngayon at nagpapahintulot sa iyo ng magkumpigura ng **mga gumagamit ng mga aplikasyon ng web** upang maisagawa ang iba't-ibang mga aksyon sa buong ZAP mula sa pananaw ng mga itinakdang manggagamit. Para makapagsimula, tingnan ang bagong *Pagpapatunay* at *Mga Gumagamit* na mga panel sa Katangian ng Sesyon para sa bawat isa sa mga itinukoy na konteksto.

### Suporta para sa mga di-karaniwang app ###

Ang release na ito ay kinabibilangan ng suporta para sa **mga aplikasyon ng 'iisang pahina'** at **di-karaniwang key-value na panghiwalay**. Maari mo nang kontrolin ang mga setting na ito gamit ang bagong *Istraktura* na panel sa Katangian ng Sesyon.

### Bagong Input Vectors kabilang ang mga itinakdang script ###

Ang ZAP ay sumusuporta ng mga bagong opsyon para sa pagtukoy ng **input vectors** halimbawa ang mga elemento ng isang kahilingan na aatakihin ng ZAP. Ang mga bagong opsyon ay magagamit sa *Aktibong Scan Input Vectors* panel ng mga opsyon. Ang suporta ay idinagdag para sa pagtukoy ng mga pasadyang script na nagtutukoy ng bagong input vectors.

### Patakaran ng pag-scan - pinong grained kontrol ###

Ang patakaran ng pag-scan ngayon ay may isang **pinong grained kontrol**, nagpapahintulot sa iyo upang baguhin ang indibidwal na mga patakaran ng scanner. Maari mo ring tukuyin, i-load at i-save ang mga patakaran ng pag-scan, nagpapahintulot sa iyo na mapanatili ang isang hanay ng mga patakaran na maiging gumagawa sa iba't-ibang sitwasyon.
Bukod pa rito, sa pamamagitan ng default, ang ZAP ay hindi na ngayon mag-scan ng mga kilalang parameter ng serbisyo (e.g. \_\_VIEWSTATE) nagpapabilis ng kabuuang proseso ng pag-scan. Ito ay ganap na maaring ikumpigura ng mga gumagamit, na nagpapahintulot sa iyo sa eksaktong tukuyin ang mga parameter na dapat balewalain ng ZAP.

### Diyalogo ng Advanced na Aktibong Pag-scan ###

Ang bagong *'Advanced na Aktibong Pag-scan'* na diyalogo ay nagpapahintulot sa iyo na eksaktong tukuyin kung paano mo gustong gumana ang aktibong scanner. Ito ay nagpapahintulot sa iyo na tukuyin ang **‘custom vectors’** na pinagtitiwalaan na tukuyin ang anumang mga string na gusto mo atakihin. Ito rin ay sumusuporta ng opsyon na mag-scan ng anumang natukoy na mga gumagamit para sa aplikasyon sa ilalim ng pagsusuri. Simulan ang isang *Advanced na Aktibong Pag-scan* sa pamamagitan ng *Mga Kagamitan* na menu o sa pamamagitan ng *Atake* seksyon ng right click popup menu.

### Mga opsyon ng pinalawak na command line ###

Maari mo nang patakbuhin ang ZAP nang 'inline' halimbawa **nang hindi sinisimulan ang ZAP UI o ang daemon**. Sa paraang ito, maaring kang magpatakbo ng mga simpleng atake o magpatakbo ng mga script na maaring mag-access sa lahat ng ZAP functionality. Maari mo na ring i-override ang anumang opsyon na tinukoy sa file ng kumpigurasyon sa pamamagitan ng command line parameters.

### Mas marami pang suporta ng API ###

Ang API ay pinalawak upang suportahan ang mas higit pang ZAP functionality.

### File ng pina-internasyonal na tulong ###

Ang file ng tulong ay pina-internasyonal at nasa proseso ng pagiging isinalin sa maraming mga wika sa pamamagitan ng https://crowdin.net/project/owasp-zap-help. Kung gumagamit ka ng ZAP sa isa sa maraming wika na sinuportahan namin, ang mga file ng tulong ay kinabibilangan ng lahat ng magagamit na pagsasalin para sa wikang iyon habang binabalik ang default sa Ingles para sa mga parirala na hindi pa naisalin.
Ang mga wika na may makabuluhang halaga ng isinalin na mga pahina ng tulong ay kinabibilangan ng:

 *  Bosnian
 *  Pranses
 *  Wikang Hapon
 *  Espanyol

### Mga shortcut ng keyboard ###

Lahat ng item sa menu ay maaring nang matawag sa pamamagitan ng keyboard shortcut. Tinukoy ang mga default para sa halot lahat ng mga kaso, ngunit maaring mo itong ma-configure sa iyong sariling kagustuhan sa mga *Keyboard* panel ng mga opsyon.

### Bagong mga opsyon ng UI ###

May isang bagong opsyon para baguhin ang display upang ang napiling tab tumatagal ng hanggang sa **buong screen**. Ito ay kapaki-pakinabang kapag ginagamit ang ZAP sa maliit na screens. Mayroon ring opsyon para **mag-toggle ng pagkakakita ng mga pangalan ng tab** sa isang off para lalong makatipid ng espasyo.

Karamihan sa mga listahan ng UI ay pinapalitn ng tables, kung saan nagpapahintulot sa iyong palitan ang lapad ng kulumna at eksaktong tukuyn ang anumang ipanapakitang kulumna, at paano nagkasunod-sunod ang mga table.

### Karagdagang functionality na inilipat sa add-ons ###

Higit pa sa mga pangunahing functionality ay nailipat sa add-ons na nagpapahintulot sa atin na makapaghatid ng mga update sa pamamagitan ng ZAP Marketplace sa halip na mangangailangan ng mga bagong buong release.
Ito ay kinabibilangan ng mga pangkat ng wika, kaya ang pagsasalin na ginawa sa ZAP UI sa pamamagitan ng https://crowdin.net/project/owasp-zap ay maaring i-download sa loob ng ZAP o kahit na awtomatikong i-install.

### Bago at mas pinabuting aktibo at pasibong patakaran ng pagsusuri ###

Marami sa mga kalidad ng release na aktibo at pasibong patakaran ng pagsusuri ay napabuti. Mayroong bagong alpha at beta na mga patakaran ng kalidad at maraming patakaran ang naitaguyod mula sa alpha hanggang beta at mula beta hanggang sa kalidad ng release.

### Iba pang mga samut-saring pagbabago at pagdaragdag ###

 *  Isang bagong opsyon para ihinto ang mga patakaran ng pang-indibidwal na pag-scan nang hindi hinihinto ang buong pag-scan
 *  Isang bagong toolbar button na nagpapahintulot sa iyo na mapabilis at mapadali ang pagtala ng mga Zest script.
 *  Isang bagong grupo para mabahagi ang mga ZAP script (https://groups.google.com/group/zaproxy-scripts) ay nalikha.
 *  Ang kakayahan na magamit ng spider ay batay sa pinagmulan ng kontrol metadata (SVN at Git) na nakalantad sa pamamagitan ng isang web server
 *  Ang kakayahan upang pilitin ang mga break mula sa loob ng Proxy script

## Buong listahan ng mga pagbabago: ##

 *  Isyu 122: Ang ProxyThread nagtatala ng mga readings ng timeout na may maling mensahe (URL)
 *  Isyu 207: Paghuhusay: Hotkeys
 *  Isyu 362: Payagan ang mga listahan ng mga alerto na salain sa pamamagitan ng pagpapipilian sa Sites pane
 *  Isyu 399: pagpangangasiwa ng directory ng zap.sh
 *  Isyu 412: Pagpapagana ng hindi ligtas na muling pagsasaayos ng opsyon ng SSL/TLS ay hindi na-save
 *  Isyu 416: Normalisahin kung paano pamahalaan ang maraming kaugnay na mga opsyon sa pamamagitan ng ZAP at pagpapahusay ng paggamit ng ilang mga opsyon sa Paggamit
 *  Isyu 485: Ginawang add-ons ang mga pangkat ng wika
 *  Isyu 503: Binago ang footer tabs para matingnan ang data na may tables sa halip ng mga listahan ng Paggamit
 *  Isyu 572: Binago ang generate\_root\_ca property sa isang function sa Python API
 *  Isyu 575: Binalik ang listahan ng mga alerto sa Python API sa halip ng diksyunaryo na may isang tala
 *  Isyu 585: Proxy - Mga kamalian na "502 Maling Gateway" ay tumugon ilang "504 Gateway Timeout"
 *  Isyu 589: Ilipat ang Ihayag na extension sa proyekto ng ZAP extensions
 *  Isyu 590: Sapilitang Browse ay gumagamit ng maling pamamaraan kapag "umaatake" ng isang site na ma-access sa isang ligtas na koneksiyon (HTTPS) sa isang non-default port
 *  Isyu 591: Nawawal ang mga magagamit na sites/hosts (sa footer panels) kapag ang paraan ay binago sa "Ligtas"
 *  Isyu 595: Bigong makapagsimula (footer panel) ang spider kapag may isang site na nag-access sa isang ligtas na koneksiyon (HTTPS) sa isang non-default port
 *  Isyu 606: Huwag paganahin ang pang-scan na button na "Simulan" kapag ang "--Pumili ng Site--" na opsyon ay pinili
 *  Isyu 607: Manu-manong hiniling na mga sites na ipinapakita bilang na-scan sa footer panels kapag ang napili sa "Sites" tab
 *  Isyu 609: Pagbigay ng isang karaniwang interface upang i-query at i-access ang data (HttpMessage and HistoryReference) na naka-display sa mga tab
 *  Isyu 613: Ilipat ang Save Raw HttpMessage extension sa proyekto ng ZAP extensions
 *  Isyu 619: Ilipat ang Sapilitang Pag-Browse na extension sa proyekto ng ZAP extensions
 *  Isyu 620: Ilipat ang Sapilitang Pag-browse na mga file sa proyekto ng ZAP extensions
 *  Isyu 783: ang shutdown ay dapat isang paraan sa python zap.core api
 *  Isyu 788: I-update ang Java para sa release ng Mac
 *  Isyu 793: Ang dinamikang pag-load ng Pagpapatunay / Pamamaraan ng SessionManagement sa APIs ay hindi maaasahan
 *  Isyu 799: Magdagdag HttpAuthentication bilang isang paraan ng Pagpapatunay
 *  Isyu 803: Patch para sa /trunk/src/help/zaphelp/zaphelp/credits.html
 *  Isyu 804: Magdagdag ng suporta para sa iba't-ibang uri ng pagpapatunay para sa isang konteksto
 *  Isyu 805: Magdagdag ng suporta para sa iba't-ibang uri ng pamamahala ng sesyon para sa isang konteksto
 *  Isyu 806: Magdagdag ng suporta para sa mga gumagamit ng webapp
 *  Isyu 807: Kamalian habang nag-lo-load ng ZAP kapag ang Quick Start Tab ay nakasara
 *  Isyu 816: Magdagdag ng right-click Kopya/I-paster & Humanap ng mga opsyon sa Encode/Decode/Hash na diyalogo
 *  Isyu 817: Hindi napangasiwaan ng Python API ang "ibang" operasyon nang tama
 *  Isyu 822: Hindi gumagana ang Java API: ApiResponseSet.getAttributes()
 *  Isyu 825: Lumang bersyon ng Rhino ay sinama sa lib directory
 *  Isyu 827: Default na mga token ng sesyon ay hindi maliit na titik kapag idinagdag sa pamamagitan ng diyalogo ng mga opsyon
 *  Isyu 828: NullPointerException habang nag-a-access ng HttpSessions API view "sessionTokens" kapag ang site ay hindi umiiral o walang mga token
 *  Isyu 829: JSONException kapag tumatawang ng API view nang walang kailangang parameter(s)
 *  Isyu 830: Ang Java Client API ay hindi nag-encode ng mga parameter ng query kapag nagpapadala ng mga kahilingan sa ZAP API
 *  Isyu 832: Tab ng mga sesyon ng Http ay dapat alisin kapag nalikha ang isang bagong sesyon
 *  Isyu 837: I-update, lagi, ang mga kahilingan ng HTTP na ipinadala ng proxy ng ZAP
 *  Isyu 838: API ng Paghahanap - Magdagdag ng mga view ng paghahanap na nagbabalik ng mga mensahe ng HTTP
 *  Isyu 839: API ng Paghahanap - Magdagdag ng mga view ng paghahanap na nagbabalik ng mg mensahe sa format ng HTTP Archive
 *  Isyu 840: Core API - Nagpapahintulot na kunin ang mga mensahe sa format ng HTTP Archive
 *  Isyu 841: NullPointerException pagkatapos ng pagpapadala ng manu-manong kahilingan ng HTTP na hindi pinagana ang ExtensionHistory
 *  Isyu 842: NullPointerException habang nag-scan nang aktibo na hindi pinagana ang ExtensionAntiCSRF
 *  Isyu 843: NullPointerException pagkatapos ng pagpapadala/pagpo-proxy ng isang kahilingan ng HTTP na hindi pinagana ang ExtensionAntiCSRF
 *  Isyu 844: NullPointerException habang tinatawang ang "Patakaran ng Pag-scan"na dylogo na hindi pinagana ang ExtensionPassiveScan
 *  Isyu 845: Naidagdag ang AbstractPanel nang dalawang beses sa TabbedPannel2 sa ExtensionLoader\#addTabPanel
 *  Isyu 846: NullPointerException habang nag-scan nang aktibo na hindi pinagana ang ExtensionScript
 *  Isyu 849: NullPointerException habang nagpapatunay na hindi pinagana ang ExtensionHistory
 *  Isyu 852: API ng Paghahanap - Ang mga view ng URL ay nagbabalik ng parehong URL nang ilang ulit
 *  Isyu 853: Core API - Nagpapahintulot na kunin ang bilang nga mga alerto
 *  Isyu 854: Core API - Nagpapahintulot na kunin ang bilang ng mga mensahe
 *  Isu 855: Core API - Nagpapahintulot na kunin ang mensahe ayon sa ID
 *  Isyu 856: Core API - Nagpapahintulot na kunin ang alerto ayon sa ID
 *  Isyu 857: Core API - ang view ng "mga alerto" ay maaaring magbalik ng hindi inaasahang mga alerto kapag gumamit ng pagbilang ng pahina
 *  Isyu 858: Core API - "mga mensahe" na view ay maaari magbalik ng hindi inaasahang mga mensahe kapag gumamit ng pagbilang ng pahina
 *  Isyu 859: PScan API - Nagpapahintulot na paganahin/hindi paganahin ang pasibong pag-scan
 *  Isyu 860: PScan API - Nagpapahintulot na ilista/kunin ang mga pasibong scanner
 *  Isyu 861: PScan API - Nagpapahintulot na paganahin/hindi paganahin ang lahat ng mga pasibong scanner
 *  Isyu 862: PScan API - Nagpapahintulot na paganahin/hindi paganahin ang ibinigay na pasibong scanner
 *  Isyu 863: AScan API - Nagpapahintulot na ilista/kunin ang mga aktibong scanner
 *  Isyu 864: AScan API - Nagpapahintulot na paganahin/hindi paganahin ang lahat ng mga aktibong scanner
 *  Isyu 865: AScan API - Nagpapahintulot na paganahin/hindi paganahin ang ibinigay na aktibong scanner
 *  Isyu 866: Alerto ay nagpapanatili sa HttpMessage nang mas matagal kaysa sa kinakailangan kapag ang HistoryReference ay itinakda/magagamit
 *  Isyu 867: HttpMessage\#getFormParams ay dapat magbalik ng isang walang laman na TreeSet kapag ang laman ng kahilingan ay hindi "x-www-form-urlencoded"
 *  Isyu 868: Core API - view ng "mga mensahe" ay hindi dapat magbalik ng panloob/pansamantalang mga mensahe
 *  Isyu 869: Ikaiba ang mga naka-proxy na mga kahilingan mula sa mga kahilingan ng (ZAP) gumagamit
 *  Isyu 870: Baguhin ang palawakin na pindutan ng MainToolbarPanel upang gumamit ng ButtonGroup at Aksyon
 *  Isyu 871: Hindi nabago ang titulo kapag ang pangalan ng sesyon ay nabago sa pamamagitan ng pindutan sa pangunahing tool bar na "Mga Katangian ng Sesyon..."
 *  Isyu 872: Core API - Nagpapahintulot na ipadala ang isang manu-manong kahilingan
 *  Isyu 873: Core API - Nagpapahintulot na ipadala ang manu-manong kahilingan sa HAR format
 *  Isyu 874: Baguhin ang BreakPanelToolbarFactory na gumamit ng mga Aksyon
 *  Isyu 875: Alisin ang i18n directory
 *  Isyu 876: Itakwil ang FuzzerPanel\#PANEL\_NAME
 *  Isyu 877: Natawag nang dalawang beses ang ExtensionPopupMenuItem\#isEnableForComponent sa ilang mga menu ng pop up sa bawat panahon na ito ay ipanapakita gamit ang MainPopupMenu
 *  Isyu 878: ExtensionPopupMenuItem\#getMenuIndex() bilang walang epekto sa MainPopupMenu
 *  Isyu 879: Pop up menu na "Konteksto ng Spider..." ay pinagana kahit na ang ExtensionSpider ay hindi pinagana
 *  Isyu 880: Tandaan ang huling napiling directory kapag nagdadagdag ng mga pasadyang fuzz file
 *  Isyu 881: Biguin kaagad kapag ang zapdb.script file ay hindi natagpuan
 *  Isyu 882: Alisin ang "Kopya" na aytem ng pop up menu na ipanapakita sa tab na "Sapilitang Pag-browse"
 *  Isyu 884: 2 na yugto ng Plug-n-Hack
 *  Isyu 885: API - tugon ng mga aksyon ay hindi ipinapakita kapag gumagamit ng HTML format
 *  Isyu 886: Tinawag nang dalawang beses ang pangunahing pop up menu sa ilang mga bahagi
 *  Isyu 887: Pindutan na pause ng scanner ay may hindi alinsunod na pagpipilian/pinaganang estado
 *  Isyu 888: API ng Paghahanap - mga view ng URL ay maaaring magbalik ng hindi inaasahan na mga URL kapag gumamot ng pagbilang ng pahina
 *  Isyu 889: JSONException habang tinatawag ang isang API na "iba" na wala ang mga kinakailangang parameter(s)
 *  Isyu 890: Nagpapahintulot na alisin ang tab na "Output"
 *  Isyu 891: Target build na "generate-javadocs" ay dapat maglapat ng katangian ng SVN mime-type sa lahat ng mga nabuong file
 *  Isyu 892: Cache ng haba ng laman ng tugon sa HistoryReference ay maaaring hindi wasto
 *  Isyu 896: PnH: I-flag ang anumang fuzz na mga atake na tumama sa DOM XSS oracle
 *  Isyu 897: Magdagdag ng isang JToggleButton na nagpapahintulot upang itakda ang teksto ng tool tip batay sa estado ng pindutan
 *  Issue 898 : Replace all toggle buttons that set a tool tip text based on button's state with ZapToggleButton
 *  Issue 899 : Remove "manual" update of toggle buttons' icon based on button's state
 *  Issue 900 : IllegalArgumentException when invoking the main pop up menu with menus or super menus with high menu index
 *  Issue 901 : Pop up menu "succeed" separator is not added when using sub-menu in MainPopupMenu
 *  Issue 902 : Change all ExtensionAdaptor\#hook(ExtensionHook) overriding methods to call the base implementation
 *  Issue 903 : Change options' thread sliders to use the same component
 *  Issue 904 : Add a button group that allows to deselect the selected button
 *  Issue 905 : Incorrect link in "Break tab" help pages
 *  Issue 910 : Forced User cannot be changed
 *  Issue 911 : AScan API - Change the "scanners" view to include the state of the active scanner
 *  Issue 912 : PScan API - Change the "scanners" view to include the state of the passive scanner
 *  Issue 913 : AScan API - Allow to list/get the active scanner policies
 *  Issue 914 : AScan API - Allow to set the active scanner policies enabled
 *  Issue 915 : Dynamically filter history based on selection in the sites window
 *  Issue 919 : Allow vulnerabilities.xml to be localized IdealFirstBug
 *  Issue 920 : Add include/exclude url patterns to history filter
 *  Issue 921 : PnH2: open as monitored url
 *  Issue 923 : Allow individual rule thresholds and strengths to be set via GUI
 *  Issue 925 : HTML report issues
 *  Issue 929 : AScan API - Allow to set the attack strength and alert threshold of active scanner policies and active scanners
 *  Issue 930 : AScan API - Allow to list/get the active scanners by policy ID
 *  Issue 931 : Allow extensions to pick up command line args in GUI mode
 *  Issue 932 : Allow scripts to be specified on the command line
 *  Issue 933 : Automatically determine install dir
 *  Issue 934 : Handle files on the command line via extension
 *  Issue 935 : Improve the identification of Java version
 *  Issue 939 : ZAP should accept SSL connections on non-standard ports automatically
 *  Issue 947 : Spider fails on URLs with illegal characters
 *  Issue 950 : Cope with add-ons containing files copied directly into the plugins directory
 *  Issue 951 : TLS' versions 1.1 and 1.2 not enabled by default
 *  Issue 954 : Changes to certain fields in the GUI are not saved after clicking OK/Proceed
 *  Issue 955 : keyboard focus lost when large body found
 *  Issue 956 : Copy URLs doesn't copy multiple
 *  Issue 957 : Reference for alert "X-Content-Type-Options header missing"
 *  Issue 963 : Add-on added to blocklist if it cant be deleted on update
 *  Issue 965 : Support 'single page' apps and 'non standard' parameter separators
 *  Issue 966 : Quickstart command line option
 *  Issue 967 : InvalidParameterException while updating the "Script Console" add-on
 *  Issue 968 : Allow to choose the enabled SSL/TLS protocols
 *  Issue 969 : Proxy - Do not include the response body when answering unsuccessful HEAD requests
 *  Issue 970 : Body of DELETE requests should be sent/forward
 *  Issue 974 : Scan URL path elements
 *  Issue 975 : Inverse Search Fuzz Results Buggy
 *  Issue 976 : Spider Context Attack causes spidering outside of context
 *  Issue 979 : Sites and Alerts trees can get corrupted
 *  Issue 981 : Internationalize help file
 *  Issue 982 : API key
 *  Issue 986 : New ScanProgress dialog implementation and plugin skipping functionality
 *  Issue 987 : Allow arbitrary config file values to be set via the command line
 *  Issue 988 : ZAP Help crashes before starting
 *  Issue 989 : Add a right click option "Add user" on an HTTP session
 *  Issue 991 : Add-on/Scan rule review request - Persistent XSS
 *  Issue 996 : Ensure all dialogs close when the escape key is pressed
 *  Issue 997 : Session.open complains about improper use of addPath
 *  Issue 998 : Silly regexp search kills ZAP
 *  Issue 999 : History loaded in wrong order
 *  Issue 1002 : Add support for Authentication via Scripts
 *  Issue 1003 : XXE Vulnerability Testing Plugin
 *  Issue 1004 : Source Code disclosure using Git meta-data
 *  Issue 1005 : Source Code disclosure using Subversion meta-data
 *  Issue 1006 : Spidering of web applications using using Git meta-data
 *  Issue 1007 : Spidering of web applications using using Subversion (SVN) meta-data
 *  Issue 1010 : Allow to sort fuzz results
 *  Issue 1012 : Encode / Decode dialog - support HTML and JavaScript encoding IdealFirstBug
 *  Issue 1016 : HTML encoding display issue in credits.html
 *  Issue 1017 : Proxy set to 0.0.0.0 causes incorrect PAC file to be generated
 *  Issue 1018 : Give AbstractAppParamPlugin implementations access to the parameter type
 *  Issue 1019 : ZAP startup with bad JAVA\_HOME shows confusing error message
 *  Issue 1020 : Duplicate "Body: Table" plug-able view on Request/Break tabs
 *  Issue 1021 : OutOutOfMemoryError while running the active scanner
 *  Issue 1022 : Proxy - Allow to override a proxied message
 *  Issue 1023 : Script Console - Run/Stop buttons with inconsistent state
 *  Issue 1024 : Large Response view is shown even if a response body is not present
 *  Issue 1025 : NullPointerException while pressing a key with "Script Console" text areas selected
 *  Issue 1030 : Load and save scan policies
 *  Issue 1031 : Adding Parameter Exclusion capabilities to the Active Scanner
 *  Issue 1032 : Add API support for Script Based Authentication
 *  Issue 1033 : org.zaproxy.clientapi.core.Alert does not override equals() method
 *  Issue 1037 : JSON RPC parameters are not set correctly
 *  Issue 1039 : Improve External Redirect plugin Accuracy
 *  Issue 1041 : Active Scan plugins don't start if the site is local to 127.0.0.1
 *  Issue 1042 : Having significant issues opening a previous session
 *  Issue 1043 : Custom active scan dialog
 *  Issue 1044 : Forced User Mode is not persisted across Session saves/loads
 *  Issue 1046 : The getHttpCookies() method in the HttpResponseHeader does not properly set the domain
 *  Issue 1047 : Backup Files not detected by Zap
 *  Issue 1049 : Fast multiple pattern search component
 *  Issue 1050 : Scripting based Input Vectors
 *  Issue 1051 : Zap can bound services to all network interfaces
 *  Issue 1052 : Callback API for active scan plugins
 *  Issue 1053 : String similarity and LCS algorithm component
 *  Issue 1055 : Load extensions before plugins
 *  Issue 1057 : Add a Extension.postInstall() method for post install actions
 *  Issue 1059 : Add Jython support for Script-Based Authentication
 *  Issue 1060 : Add JRuby support for Script-Based Authentication
 *  Issue 1061 : Select proper Script Type, Engine and Template when creating new script
 *  Issue 1063 : Option to decode add gzipped content (was handle compression for scripts)
 *  Issue 1065 : Rename ExtensionScripts to ExtensionScriptsConsole Maintainability
 *  Issue 1066 : Add support for quickly setting Script Based Authentication from scripts UI
 *  Issue 1068 : Zap does not detect source code in responses
 *  Issue 1069 : Support .-: in Zest variable names
 *  Issue 1071 : Using Zest-Script "Replace in response-body" delivers wrong Content-Length header.
 *  Issue 1072 : SQLDataException: data exception: string data, right truncation
 *  Issue 1074 : Add option to only display output from the displayed script
 *  Issue 1075 : Change TableHistory to delete records in batches Performance
 *  Issue 1076 : Change active scanner to not delete the temporary messages generated Performance
 *  Issue 1077 : Change (HTTP) fuzzer to not delete the temporary messages generated Performance
 *  Issue 1078 : Change ExtensionBreak to fallback to base message type breakpoint manager implementation
 *  Issue 1079 : Remove misplaced main pop up menu separators
 *  Issue 1080 : User Guide HTML pages incorrectly relying on the platform default encoding
 *  Issue 1081 : ExtensionPopupMenu should "notify" child ExtensionPopupMenu (and ExtensionPopupMenuItem) when the pop up is invoked
 *  Issue 1082 : Search URL matches highlighted in incorrect position
 *  Issue 1083 : Deprecate the method ExtensionPopupMenuItem\#isSuperMenu()
 *  Issue 1084 : NullPointerException while selecting a node in the "Sites" tab
 *  Issue 1085 : Do not add/remove pop up menu items through the method View\#getPopupMenu()
 *  Issue 1086 : Allow to dynamically add/remove passive scanners
 *  Issue 1087 : Change extensions to dynamically add passive scanners
 *  Issue 1088 : Deprecate the method ExtensionPopupMenu\#prepareShow
 *  Issue 1089 : Change ExtensionPopupMenu to honour the extension pop up methods
 *  Issue 1090 : Do not add pop up menus if target extension is not enabled
 *  Issue 1091 : CoreAPI - Do not get the IDs of temporary history records
 *  Issue 1092 : SearchThread - Do not get the IDs of discarded messages
 *  Issue 1093 : Add an HTTP request body view that warns of large body
 *  Issue 1094 : Change ExtensionManualRequestEditor to only add view components if in GUI mode
 *  Issue 1095 : Replace main pop up sub menus with ExtensionPopupMenu when appropriate
 *  Issue 1096 : AddOnLoader calls incorrect notify method after uninstalling add-on files
 *  Issue 1097 : Move "Run applications" (invoke) extension to zap-extensions project
 *  Issue 1098 : Move AJAX Spider help pages to "Ajax Spider" add-on (and update them)
 *  Issue 1099 : Allow to annotate option methods as ignored for ZAP API
 *  Issue 1100 : Annotate option methods that shouldn't be exposed in the ZAP API
 *  Issue 1101 : Change passive scanners to expose its IDs
 *  Issue 1102 : Ajax Spider - Replace ajax spider proxy with core proxy
 *  Issue 1103 : Script Console - Allow to clear output even if "clear on run" is enabled
 *  Issue 1104 : Replace all toggle buttons that set a tool tip text based on button's state with ZapToggleButton (add-ons)
 *  Issue 1105 : Remove "manual" update of toggle buttons' icon based on button's state (add-ons)
 *  Issue 1106 : HistoryList's mapping of history ID to list indexes not updated when history entry is deleted
 *  Issue 1110 : Spider API - Unable to set how parameters are handled using API
 *  Issue 1111 : Check for Updates on startup gets (automatically) disabled when accessing the "Options" dialogue
 *  Issue 1112 : Change ZAP (core) to support new add-on dir structure
 *  Issue 1113 : Change add-on dir structure (help and resources)
 *  Issue 1118 : Alerts Tab can get out of sync
 *  Issue 1119 : Spider doesn't detect multiple forms on the same URL
 *  Issue 1120 : Uninstall add-on fails if rules use message bundle in uninstall
 *  Issue 1121 : Scan progress dialog can cause UI freezes
 *  Issue 1122 : Add-on additional info
 *  Issue 1125 : Can't re-import jython script as a proxy script
 *  Issue 1126 : Bugs in breakpoint filters
 *  Issue 1127 : Feature request: Allow scripts to generate breaks
 *  Issue 1131 : Support Zest Intercept actions in add-on
 *  Issue 1132 : HttpSender ignores the "Send single cookie request header" option
 *  Issue 1134 : Passive Scan Rule regexes not validated
 *  Issue 1135 : Marketplace tab cant be updated if cfu runs on start
 *  Issue 1137 : ZAP locks up when deleting nodes
 *  Issue 1138 : Passive Scan Rule changes not saved
 *  Issue 1145 : Cookie parsing error if a comma is used

## See also ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Introduction</a></td>
   <td>the introduction to ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpReleasesReleases" rel="nofollow">Releases</a></td>
   <td>the full set of releases</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpCredits" rel="nofollow">Credits</a></td>
   <td>the people and groups who have made this release possible</td>
  </tr> 
 </tbody>
</table>