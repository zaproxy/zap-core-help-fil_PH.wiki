# Mag pakawala 2.1.0 #

Ang mga sumusunod na pagbabago ay ginawa sa pagpapakawala na ito:

## Hindi lubhang mahalaga na mga pagbabago: ##

### Usapin 355: Ipahintulot ang Posisyonal na Pag fuzzing ###

### Usapin 475: Http Mga Sesyon na ugali sa kahalagahan ng cookie ###

### Usapin 484: Suriin ang java bersyon sa zap.sh ###

### Usapin 496: Minarapat na makita ang paki usap at tugon sa parehong oras sa pangunahin ng window ###

### Usapin 505: Http Sesyon Pagsasakatuparan ng API ###

### Usapin 515: Baguhin ang mga add-on upang magamit sa kusang pag karga ng mga mensahe ###

### Usapin 516: Baguhin ang mga susi sa mensahe ng mga add-on para magkaroon ng walang katulad na unlapi ###

### Usapin 518: Magdagdag ng sumusuporta sa OData ###

### Usapin 537: Opsyon para Ipilit ang Browse files/mga pinagkukunan na may user-defined na mga pagdudugtong ###

### Usapin 538: Pinahintulutan na walang pinagsunod sunod na guhit para mapili sa talaan ng kasaysayan ###

### Usapin 542: browse api - maagap sa window para gumana ###

### Usapin 551: Magdagdag ng csrfmiddlewaretoken para sa listahan ng default sa Anti csrf mga token ###

### Usapin 552: Gumawa ng ZapPortNumberSpinner ng pangpalit na klase ng ZapNumberSpinner ###

### Isyu 553: Magdagdag ng opsyon sa pagsala ng mga alerto sa pamamagitan ng scope ###

### Usapin 561: Kopyahin ang mga URL pindutin ang kaliwang opsyon ###

### Usapin 566: Klase ng paraan para sa pag gawa ng generic na mga popup ###

### Usapin 568: Pinahihintulotan na mag ekstensyon para tumakbo mula sa ipinag utos na guhit ###

### Usapin 569: Payagan ang Spider Scan para magsimula ng walang unang pagbisita ###

### Usapin 587: Iupgrade sa BroFuzz 2.5 ###

### Usapin 592: Huwag ipakita ang pinaka pop up menu kung hindi ito pinapakita sa pop up menu na mga item ###

### Usapin 597: Ipakita ang "May akda" sa larangan na magagamit magdagdag ng ("Marketplace" tab) ###

### Usapin 602: Payagan na mag (explicitly) piliin ang file type kapag magpadala ng mga URL sa file ###

### Usapin 605: Pilitin ang mga intercepto sa pamagitan ng header ###

### Usapin 621: Hawakan ang mga pakiusap para sa pag halili sa URL (at pag gawa ng PAC file) ###

### Usapin 638: Manatili at mag snapshot na mga sesyon sa halip na iligtas sila ###

## Bug Fixes: ##

### Usapin 150: java.io.IOPagbubukod sa org.owasp.jbrofuzz.system.Logger.icheckOGumawa ng Dirs ###

### Usapin 205: Nang mga nakaraan ay nakapag save ng opsyon (Toolbar) ay hindi nakaayos sa "Pag uudyok sa proxy ng mga kredensyal na pag-sisimula" ay sinusuri. ###

### Usapin 317: Kumilos (o protektahan) ang 'Bin' na pindutan ###

### Usapin 452: API - pagsasara ng asynchronously ###

### Usapin 488: Mga kategorya ng Fuzz ay magagamit para sa default na kategoryang hindi updated pagkatapos i install/uninstalling ang add-on (na may fuzz na mga file) ###

### Usapin 490: Ang muling pagpapatibay lamang ang nagpapagana sa isang aktibong scanner ###

### Usapin 499: NullPointerException habang inaalis sa pagkainstall ang add-on na mayroong manwal na pakikiusap sa editor ###

### Usapin 500: NullPointerException habang inaalis mula sa pagka install ang add-on ay kusang mag-iinstall ###

### Usapin 501: ExtensionFactory isinasaalang-alang ang mga reperensya upang maalis sa pagka install ang mga add-on (na may mga ekstensyon) ###

### Usapin 502: Mano-manong pag-install ng mga add-on huwag manatili na naka install ###

### Usapin 504: Ang Talaan ng mga naka-install na mga add-on ay hindi ma-update pagkatapos mano-manohing pagka install ng mga add-on ###

### Usapin 507: Magsimula agad sa tab na walang scroll pane ###

### Usapin 508: Ang ibang mga add-on ay hindi nag didiskarga ang lahat ng mga komponent kapag itoy hindi na na-install ###

### Usapin 509: Alisin ang add-on Bungkos na Pinagkukunan kapag ang add-on ay hindi na install ###

### Usapin 510: Alisin ang add-on HelpSet kapag ang add-on ay hindi naka install ###

### Usapin 511: Payagan ang mga add-on para mag-alis ng katayuan ng mga label ng footer ###

### Usapin 512: Payagan na alisin ang katayuan na label ng footer na idinagdag ng ScanPanel ###

### Usapin 513: ang katayuan na label ng footer ay hindi agad nakikita kapag ang add-on ay na install na ###

### Usapin 514: Pilitin ang Browse na katayuan ng label ng footer gumitin palagi ang spanner icon ###

### Usapin 517: Ang mga Add-on ay idinaragdag sa "pinaka" loader ng class kapag na install na ###

### Usapin 520: NawawalangPinagkukunanEksepsyon kapag nakalikha ng "Mga alerto" na balita ###

### Usapin 524: Ang Awtentikasyon ng Host ay nagagamit kahit na hindi gumagana ###

### Usapin 525: "Balita / Iluluwas ang lahat ng mga URL sa File ..." mga pagkakamali ###

### Usapin 528: I-scan ang progreso ang dyalogo ay makikitaan ng negatibong pagunlad sa mga panahon ###

### Usapin 533: Default na mga port 80 at 443 ay nakadugtong sa mga site sa site na nasa site tree ###

### Usapin 540: Ang Maximised work tabs ay nakatago kapag tumugon at ang posisyon ng tab ay nagbago ###

### Usapin 548: Ang Diff na mensahe ay naidudugtong sa dialogo ng "Diff" ###

### Usapin 549: Ang menu aytem sa Diff ay gumagana kapag ang "MgaSite" ng tree root node at ang child node ay pinili ###

### Usapin 550: Fuzzer - Ang pag Overflow ng Buffer ay huminto dahil ito sa java.sql.SQLDataException: data exception: string data, right truncation ###

### Usapin 558: Kusang pagkasira ng pag-tag ###

### Usapin 564: Ang Aktibong scanner ay maaring mag-hang kapag nagamit ang dependencies ###

### Usapin 565: Marketplace: Ang mga pag Download ay hnd magagamit sa pagkilala sa kasalungat ng proxy ###

### Usapin 567: pagkakamali sa pagbabaybay ng mga salita ###

### Issue 574: Ang pagkakamali ng Spider ay nang manawagan sa pamamagitan ng API ###

### Usapin 579: Ang ilan ay (gumagawa) ang mga target ay hindi wasto sa pag pagtitiwala sa plataporma na default sa pag-encode ###

### Usapin 582: NullPointerException habang nagbubukas ang sesyon sa kalakaran ng daemon ###

### Usapin 583: NullPointerException habang pinamamahalaan ang sesyon sa kalakaran ng daemon na may "WebSockets" ang add-on ay naka install ###

### Usapin 588: Pinalawak na kasaysayan.historyIdToRef ay magiging mas malinaw kapag nagpalit na ng sesyon ###

### Usapin 593: Ang Pagsisimula ng Mabilis ay magsisimula sa aktibong pag-scan bago maghintay sa spider hanggang matapos ###

### Usapin 614: PagpirmisaSesyon ang mga label ay mali ###

### Usapin 616: Ang Spider ay hinahawakan ang mga hindi tamang anyo mga kilos na naglalaman ng mga fragment (\#) ###

### Usapin 617: NullPointerException habang nagspidering ang konteksto ###

### Usapin 622: Ang Lokal na proxy ay hindi maari na wastong humuli ng mga habilin sa kanyang sarili ###

### Usapin 626: Ang Scroll bar ng alerto na teksto sa mga lugar ay palaging nasa ilalim ###

### Usapin 627: Pahintulotan ang mga add-on para alisin ang pinaka tool bar na mga pindutan/mga panghiwalay ###

### Usapin 628: Payagan na mag add-ons para alisin ang nakarehistro na API ###

### Usapin 632: Manwal na Hiling sa Editor diyalogo (HTTP) mga kumpigurasyon na hindi naka save ng wasto ###

### Usapin 633: Kusang nagta-tag ang mga scanner ay nakikita sa pasibong mga scanner na talaan ###

### Usapin 634: Walang laman na pasibong scanner ay nakikita sa talaan ng mga pasibong scanner ###

## Tingnan din ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Pagsisimula</a></td>
   <td>ang pagsisimula sa ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpReleasesReleases" rel="nofollow">Mga Pagpapakawala</a></td>
   <td>ang buong kabuoan ng mga pagpapakawala</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpCredits" rel="nofollow">Kredito</a></td>
   <td>ang mga tao at grupo na ginawang posible ang releasena ito</td>
  </tr> 
 </tbody>
</table>