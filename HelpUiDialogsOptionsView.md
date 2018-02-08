# Mga opsyon ng display screen #

Ang mga Display screen ay nagpapahintulot sa iyo na magkumpigura sa:

### Imahe ###

Kung ang ZAP ay nagproproseso ng mga imahe.

### Ipakita ang (lokal) na CONNECT ng mga kahilingan ###

Kung ang mga kahilingan ng HTTP CONNECT ay matatanggap sa pamamagitan ng [Lokal na Proxies][] dapat ay magpatuloy sa kasalukuyang [sesyon][] at ipinapakita sa [History tab][]. Ang default ay para sa hindi pagpapakita ng mga kahilingan, ito ay nangyayaring madalas (sa paghahanda para sa TLS/SSL, Websocket... koneksyon) at, maliban pagaralan ang ugali ng kliyenteng may application, ay hindi (gaano) nakakainteresado.

### Display ###

Ang layout ng 3 pangaunahing mga panel.
Ang mga sumusunod na mga opsyon ay magagamit:

 *  Palakihin ng labis ang kaliwang (mga Site) tab - Ang 'tatlong' panel ay naglalaman ng mga site tab na pwedeng makadagdag Mula sa buong haba ng kaliwang kamay. Mababawasan nito ang halaga ng espasyo na pwedeng gamitin para sa 'impormasyon' sa panel.
 *  I-maximise ang buttom (History etc) mga tab- Ang 'impormasyon' ng panel ay palawigin para sa Ang buong haba ng buttom. Mababawasan nito ang halaga ng espasyo na pwedeng gamitin para sa 'tatlong' panel.
 *  Ang kabuoang Layout - Ang napiling tab ay kukuwa ng buong screen. ito ay kagamit-gamit sa tuwing gagamit ng ZAP sa maliit na mga screen.

### Tumugon sa Posisyon ng Panel ###

Ang pagpapahintulot upang ma i-configure ang posisyon ng tab sa pagtugon at respeto sa tab ng kahilingan.
Ang mga sumusunod na mga opsyon ay maaaging magamt:

 *  Ang mga tab side by side - Ang kahilingan at pagtugon na mga tabs ay gilid sa gilid din. Ang pagtaas na ito ang impormasyon na maaaring makita pero ibig sabihin hindi mo maaaring makita ang parehong kahilingan at katugunan sa parehong oras.
 *  Mga magkakatabing panel - Ang kahilingan ng panel ay maipakita ang natitira sa mga katugunan sa panel. Ang pagbawas ng impormasyon na maaaring maipakita pero ibig sabihin maaari mong makita pareho ang kahilingan at katugunan sa magkaparehang oras.
 *  Ang kahilingan ay makikita sa taas ng pagtugon - Ang hiling na panel ay makikita sa taas ng pagtugon sa panel. Ang pagbaba na ito ay ang impormasyon na maaaring makita pero ibig sabihin maaari mo rin itong makita pareho ang kahilingan at pagtugon sa magkaparihong oras.

Ang katugunan na panel sa posisyon ng opsyon ay hindi ma-a-apply kapag ang opsyon ng display ay naitakda na sa kabuoang layout.

### Ipakita ang mga break button ###

Ang lokasyon ng mga break button.

### Ang malaking kahilingan na makita ang laki ng min ###

Ang minimum na laki ng isang katawan ng aplikasyon sa mga byte na kung saan ang punto ng isang 'malaking katawan ng aplikasyon' ang minsahe ay maaaring makita kaysa sa aktwal na katawan.
Ito ay para maiwasan ang pinakamalaking katawan sa pagkababa ng UI.
Ang paglagay ng halaga sa -1 ay resulta sa aplikasyon ito ay laging makikita gaano man kalaki ito.

### Ang malaking pagtugon na makikita ang laki ng min ###

The minimum size of a response body in bytes at which point a 'large response body' message will be shown instead of the actual body.
Ito ay para maiwasan ang pagbagal ng malaking katawan ng UI.
Ang paglagay ng halaga sa -1 ay resulta sa aplikasyon ito ay laging makikita gaano man kalaki ito.

### Opsyon ng Output ng mga tab ng Time Stamp ###

Sa oras na pinagana mo ang time stamps sa output tab maaari mo itong i-configure ang pormat na nais mong lumabas na mga time stamp. Alinman ang piliin sa isang pre-defined na pormat mula sa listahan ng drop-down o ilagay ang isa sa iyong napili. Ang pormat ay base sa Java SimplengdatePormat. Pagkatapos mong mamili o ilagay ang pormat ng time stamp kung pipindutin mo ang enter ang halimbawa sa kanan ay maga-update para magrepleka sa iyong napili. Kung ang ZAP ay di maaaring magamit para magamit ang isang pormat na iyong nilagay kung magkagayon ang halimbawa ay makikita base lamang sa pormat ng Default.

<table> 
 <tbody>
  <tr> 
   <td> Mahaba &amp; Default </td> 
   <td> yyyy-MM-dd HH:mm:ss </td> 
  </tr> 
  <tr> 
   <td> ISO8601 </td> 
   <td> yyyy-MM-dd'T'HH:mm:ssZ </td> 
  </tr> 
  <tr> 
   <td> Oras Lamang </td> 
   <td> HH:mm:ss </td> 
  </tr> 
 </tbody>
</table>

### Laki ng Font ###

Ang default na laki ng teksto ay ginamit para sa display ng ZAP. Kung itatakda mo ito sa -1 kung magkagayon ang sistema ng laki ng default ay maaaring gamitin.
Ang 'Halimbawa ng Font' ay maipapakita sayo ang larangan kung gaano kalagi ang defualt ng teksto na lumabas.
Ang setting ay magkakaroon lamang ng epekto kapag ang ZAP ay nagsimulang muli.

## Tignan din ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Kabuoang ideya ng UI</a></td>
   <td>para sa kabuoang ideya ng gumagamit ng interface.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsOptionsOptions" rel="nofollow">Opsyon ng dayalogo</a></td>
   <td>para sa detalye ng iba pang mga opsyon ng mga dayalogo sa screen.</td>
  </tr> 
 </tbody>
</table>

## Ekstenal na mga Link ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html" rel="nofollow">Mga detalye ng Java Simplengdatepormat</a></td>
  </tr> 
 </tbody>
</table>


[Lokal na Proxies]: HelpUiDialogsOptionsLocalproxy
[sesyon]: HelpUiTlmenuFile
[History tab]: HelpUiTabsHistory