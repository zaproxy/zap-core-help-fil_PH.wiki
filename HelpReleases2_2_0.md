# Ang ika 2.2.0 Paglabas #

Ang mga sumusunod na pagbabago ay ginawa sa paglabas na ito:

## Mga Pangunahing pagbabago: ##

### Isyu 717: Iskrip: sumusuporta sa maramihang iskrip at pag-embed sa loob ng mga komponent ng ZAP ###

### Suporta para sa Mozilla Zest: https//developer.mozilla.org/en-US/docs/zest ###

### Suporta para sa Mozilla Plug-n-Hack: https://developer.mozilla.org/en-US/docs/Plug-n-Hack ###

### Suporta para sa pag-scan ng mga header pati na rin ang mga JSON at XML pormat ###

## Maliit na mga pagbabago: ##

### Isyu 711 : Kahilingan para Suportahan ang pag scan sa XML ###

### Isyu 713 : Idagdag ang mga numero ng CWE at WASC sa mga isyu ###

### Isyu 719 : Pasadyang mga break point sa http na may marami pang mga pagpipilian ###

### Isyu 738 : Mga pagpipilian para magtago ng tab / windows ###

### Isyu 750 : I-upgrade ang iskrip konsol para suportahan ang mga hindi textbased na mga iskripting lenguwahe ###

### Isyu 752 : Gumawa ng bagong ugat ng CA pagka unang takbo ###

### Isyu 775 : Hayaang ang host na ma i-set ang komand line ###

## Pag-aayos ng Bug: ##

### Isyu 555 : Kakulangan ng mga panel ng Http sa pag-view ng hex ###

### Isyu 599 : Ang save sesyon api ay hindi pinahihintulutan na i-overwrite ang sesyon na may parehong pangalan ###

### Isyu 630 : URLCanonicalizer.getCanonicalURL ay gumagawa ng mga URL na "kalahating" decoded ###

### Isyu 631 : URLCanonicalizer.buildCleanedParametersURIRepresentation nagbabalik ng mga URL sa porsyento-naka-encode na form at i-decode ###

### Isyu 652 : Pagsasara matapos ng malaking pag scan ay tumatagal ng napakahaba (pagbubura sa mga talaan ng scan) ###

### Isyu 655 : Mga isyu ng pag-encode ng API ###

### Isyu 665 : NullPointerException habang nagsisilbing proxy sa isang URI na may walang laman na komponent ###

### Isyu 666 : JSONException kapag tumatawag sa isang aksyon API nang walang kinakailangan parameter(s) ###

### Isyu 696 : Mga limitasyon sa Sertipiko ng algorithm sa java 1.7 ###

### Isyu 674 : Magdagdag ng HttpsessionAPI sa ApiGeneratorUtils ###

### Isyu 685 : Magdagdag ng dummy payl sa direktaryo ng "mga fuzzer" ###

### Isyu 686 : mag-log sa HttpExceptio (bilang error) na nasa ProxyThread ###

### Isyu 687 : Pagbabago sa HTTP response header parser upang maging mas mahigpit ###

### Isyu 690 : Ang mga URL na nagpapatunay sa mga konteksto upang hindi mabigo sa manu manong pag overwrite. ###

### Isyu 691 : Pangasiwaan ang mga lumang plugin ###

### Isyu 692 : Ipagbigay alam ang bersiyon ng java na natagpuan ng zap.sh ###

### Isyu 693 : Nararapat na ipakita ng command line ang lahat ng opsyon ###

### Isyu 694 : Ang API UI ay nabigo sa IE ###

### Isyu 695 : Ang mga puno ng site ay hindi malinaw sa bagong sesyon na nilikha ng API ###

### Isyu 696 : Pagbabago sa mga add-on opsyon ng "Ajax Ispayder" upang magamit ang ZapNumberSpinner ###

### Isyu 697 : Ang pagkilos ng API sa "proxy.pac" ay maaaring bumalik sa hindi tamang domain/port ###

### Isyu 698 : Ang Passive Scanner API ay nakikita ang mga "recordToScan" return -1 pagkatapos na ma-scan ang mensahe ###

### Isyu 699 : Ayusin ang mga error sa mga help page ng HTML ###

### Isyu 702 : Huwag mag-load ng mga mas bagong bersyon ng add-on kung hindi ito naka-target para sa tumatakbong ZAP bersyon ###

### Isyu 703 : Ang mga hadlang na Add-on ZAP bersyon "hindi-bagong-bersyon" at "hindi-mula sa-bersyon ay hindi iganagalan ng mga add-on na "naka-instal na " ###

### Isyu 706 : Ang ZAP API ay hindi ma-parse nang wasto ang query ng mga parameter sa pamamagitan ng mga & karakter ###

### Isyu 710 : URLCanonicalizer.getCanonicalURL ay nabigong iwasto ang parse ng mga query parameter sa pamamagitan ng & at "=" mga karakter ###

### Isyu 712 : Httpsession API aksyon "setsessionTokenValue" dapat idagdag ang pangalan ng sesyon token sa mga site ng sesyon token ###

### Isyu 720 : Hindi maaaring magpadala ng hindi standard ang mga pamamaraan ng http ###

### Isyu 721 : Ang kahilingan ng mga hindi POST at PUT ay makakatangap ng 504 kapag ang request body ay inaasahan ng server ###

### Isyu 724 : Huwag i-clone ang mga alerto ng mensahe na ipinapakita sa mga panel ng mensahe ###

### Isyu 725 : I-Clear ang mga alerto ng mga panel field ###

### Isyu 726 : Makuha ang aktibong scanner ng mga variant exception ###

### Isyu 727 : Ang Pangalan na automatikong gumagawa ng HTTP sesyon ay laging nasa English ###

### Isyu 728 : Pinahihintulutan na gumawa ng isang sesyon na may isang pangalan sa pamamagitan ng HttpSessions API ###

### Isyu 729 : I-Update ang NTLM authentication code ###

### Isyu 730 : MisingResourceException habang pumipili ng isang disabled extension (mula sa add-on) na nasa mga "Extension" opsyon panel ###

### Isyu 731 : MissingResourceException na may ExtensionFuzz enabled at ExtensionBruteForce disabled ###

### Isyu 736 : Baguhin ang klase ng loading strategy sa parent-last ###

### Isyu 737 : Ibalik ang "Ajax ispayder" add-on dependencies ###

### Isyu 756 : Pinahihintulutan ang mga context panel intercommunication ###

### Isyu 763 : ANg report ng XML ay walang laman kapag gamit sa daemon mode ###

### Isyu 764 : Ang resulta ng HTTP fuzz ay hindi sinusuportahan ang mga kanang click menu ###

### Isyu 766 : Ang Paghahanap ng mga fuzz result ay hindi kasama ang header ###

### Isyu 767 Maaring ang HttP Sesyon API ay mas mahigpit ###

### Isyu 772 : Restructuring ng pag save/Loading ng context data ###

### Isyung 774 : Ang paggawa ng mga script directory ay hindi isinasama ###

### Isyu 776 : Pinahihintulutan ang mga add-on na balaan ang gumagamit kung isinasara nila ang ZAP na may ruong hindi na i-save sa mga bukas na resources ###

### Isyu 777 : Hindi mapahinto ang mga pagbabago kapag ginagamit isama sa/Exclude mula sa kontesto ###

### Isyu 782 : NoSuchMethodError kapag hindi kasama ang isang Websocket channel URL mula sa kontesto ###

### Isyu 785 : Baguhin ang zap.sh para makaya ang java 1.8 ###

### Isyu 786 Ang item menu ng Snapshot sesyon ay hindi gumagana ###

## Tignan din ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Pambungad</a></td>
   <td>ang panimula sa ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpReleasesReleases" rel="nofollow">Mga inilabas</a></td>
   <td>ang buong set ng mga inilabas</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpCredits" rel="nofollow">Mga kredito</a></td>
   <td>ang mga tao at grupo na ginawang possible ang pag labas na ito</td>
  </tr> 
 </tbody>
</table>