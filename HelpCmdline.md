# Linya ng Utos #

Para patakbuhin ang ZAP sa pamamagitan ng linya ng utos, kailangan mong mahanap ang panimulang script ng ZAP.
**Mga Bintana:**


``````````
C:\Program Files (x86)\OWASP\Zed Attack Proxy\zap.bat
``````````

**Mac:**


``````````
/Applications/OWASP\Zap.app/Contents/Java/zap.sh
``````````

**Linux:**
`zap.sh` ay mapupunta sa ibaba ng directory kung saan ang ZAP ay naka-install.

Bilang panghalili, pwede mong patakbuhin ang JAR file nang direkta:


``````````
java -jar zap.jar
``````````

Lahat ng mga opsyon sa ibaba ay maaring mapasa sa kahit alinman sa mga ito.

## Mga Opsyon ##

Ang ZAP ay sumusuporta sa mga sumusunod na mga opsyon ng linya ng utos:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-bersyon</td>
   <td>Nag-uulat sa bersyon ng ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-cmd</td>
   <td>Patakbuhin ang inline (lumalabas kapag ang mga opsyon ng linya ng utos ay kumpleto)</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-daemon</td>
   <td>Sinisimulan ang ZAP na naka-daemon mode, ie walang UI</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-config &lt;kvpair&gt;</td>
   <td>Pinapawalang-bisa ang espesipikong susi=pares ng halaga sa kumpigurasyon na file.<code>-kumpig</code>ang mga opsyon ng linya ng utos ay aplikado sa order na naka-espisipiko sa kanila.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-configfile&lt;path&gt;</td>
   <td>Pinapawalang-bisa ang susi=pares ng halaga kasama ang espesipikong katangian ng file</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-dir &lt;dir&gt;</td>
   <td>Ginagamit ang espesipikong directory sa halip na ang default nito</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-installdir &lt;dir&gt;</td>
   <td>Pinapawalang-bisa ang code na tumutuklas kung saan ang ZAP ay naka-install kasama ang espesipikong directory</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-h</td>
   <td>Nagpapakita sa lahat ng opsyon ng linya ng utos na magagamit, kasama na rin yung idinagdag ng add-ons</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-help</td>
   <td>Katulad ng -h</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-newsession &lt;path&gt;</td>
   <td>Lumilikha ng isang bagong sesyon sa binigay na lokasyon</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-session &lt;path&gt;</td>
   <td>Nagbubukas ng binigay na sesyon pagkatapos masimulan ang ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-host &lt;host&gt;</td>
   <td>Pinapawalang-bisa ang host na ginagamit sa proxying na naka-espesipiko sa kumpigurasyon na file</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-port &lt;port&gt;</td>
   <td>Pinapawalang-bisa ang port na ginagamit sa proxying na naka-espesipiko sa kumpigurasyon na file</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-lowmem</td>
   <td>Gamitin ang database sa halip na ang memorya kung maari, ito ay eskperimental pa rin</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-experimentaldb</td>
   <td>Gamitin ang eksperimental na code ng generik na database, kung saan hindi rin nakakagulat na ito ay eksperimental pa rin</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-addoninstall &lt;addon&gt;</td>
   <td>I-install ang espesipikong add-on mula sa Marketplace ng ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-addoninstallall</td>
   <td>I-install lahat ang pwedeng magamit na mga add-on mula sa Marketplace ng ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-addonuninstall &lt;addon&gt;</td>
   <td>I-uninstall ang espesipikong add-on</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-addonupdate</td>
   <td>I-update lahat ng nabagong add-on mula sa Marketplace ng ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-addonlist</td>
   <td>Ilista ang lahat ng mga naka-install na mga add-on</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-script &lt;script&gt;</td>
   <td>Patakbuhin ang espesipikong script (daanan ng sistema ng file) kung ang linya ng utos/daemon, o i-load lang kung ito ay GUI</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-last_scan_report &lt;path&gt;</td>
   <td>Likhain ang 'Huling Report ng Pagsusuri' papunta sa espisipikong landas</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>-suppinfo</td>
   <td>Nagpapalabas ng nauugnay na mga detalye bilang suporta at pag-troubleshoot (papunta sa console/labas na pamantayan). Tulad ng: bersyon ng ZAP, bersyon ng java, naka-install na mga add-on at bersyon, lokal na impormasyon, gumaganang sistema, at iba pa.</td>
  </tr> 
 </tbody>
</table>


Ang mga opsyon `-session` at `-newsession` ay kapwa eksklusibo. Ang isang error ay ipapalabas at lalabas ang ZAP (kung wala sa GUI) kung naka-set ang parehong mga opsyon.
Mga relatibong landas papunta sa file ng sesyon ay nalutas laban sa "sesyon" directory na matatagpuan sa home directory ng ZAP (default or naka-espesipiko sa `-dir` opsyon).
Mga susi ng kumpigurasyon ay dapat naka-espesipiko gamit ang notasyon na dot na naka-base ang kanilang lokasyon sa XML ng kumpigurasyon, eg:


``````````
<zap-script> -config api.key=12345 -config connection.timeoutInSecs=60
``````````

Tandaan na ang mga add-on ay maaring magdagdag ng extrang mga opsyon sa linya ng utos.

Mga Halimbawa:

 *  Simulan ang ZAP sa mode na 'deamon' kasama ang bagong sesyon na ginawa sa naibigay na landas:
    
    ``````````
    <zap-script> -daemon -newsession session
    ``````````
 *  Gumawa ng isang ulat tungkol sa huling iskan ng isang nabuo nang sesyon at lumabas ng ZAP pag natapos na:
    
    ``````````
    <zap-script> -last_scan_report /full/path/to/save/report.xml -session /full/path/to/existing/session -cmd
    ``````````

## Tingnan rin ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Panimula</a></td>
   <td>ang panimula ng ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartConceptsApi" rel="nofollow">API</a></td>
   <td>para kontrolin ang ZAP nang naka-program</td>
  </tr> 
 </tbody>
</table>