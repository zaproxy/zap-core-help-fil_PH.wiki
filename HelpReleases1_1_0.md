# Release 1.1.0 #

Ang mga sumusunod na pagbabago ay ginawa para sa release na ito:

## Mga Mahahalagang pagbabago: ##

### Rebranding ng OWASP ###

Ang ZAP ay tinanggap biliang isang OWASP na proyekto.
Ang homepage nito ngayon ay: https://www.owasp.org/index.php/OWASP\_Zed\_Attack\_Proxy\_Project

### Brute Force ###

Ang kakayahanang mag-brute force ng mga file at mga directory batay sa code mula sa OWASP DirBuster na proyekto.
Ang bagong Brute Force tab ay nagpapakita ng mga file at mga directory na natagpuan.

### Scan ng Port ###

Ang kakayahang mag-scan ng port sa mga site.
Ang bagong Scan ng Port na tab ay nagpapakita ng mga port na natagpuan.

### Aktibong Scan tab ###

Ang bagong [Aktiboong Scan tab][] ay nagpapakita ng mga request at mga response bilang resulta ng mga aktibong pag-scan ng site.

### Spider tab ###

Ang [Spider tab][] ngayon ay nagpapahintulot sa iyong ipagpatuloy ang paggamit ng ZAP habang nag-spider ng isang site.
Maaring mo ring itigil at ituloy ang spider.

### Suporta ng Smartcard ###

Ang suporta ng Smart Card ay naidagdag ng proyekto ng Andiparos.
Ang sumusunod na aparato ng smartcard ay nasubok na sa Windows:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Safeguard</td>
   <td>Aladdin eToken</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td></td>
   <td>Aladdin eToken Pro</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Omnikey</td>
   <td>Omnikey 3121</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td></td>
   <td>CardMan 6121</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Gemalto</td>
   <td>Reflex 20 V2</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td></td>
   <td>Swiss Stick</td>
  </tr> 
 </tbody>
</table>

Ang sumusunod na mga aparato ng smartcard ay inulat na gumana:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Omnikey</td>
   <td>CardMan 4040</td>
  </tr> 
 </tbody>
</table>

### Attack menu ###

Ang bagong [Sites tab][] i-right click ang 'Attack' menu ay nagpapahintulot sa iyo na simulan ang iba't-ibang mga scan.

### Higit pang internationalisation ###

Lahat ng mga pangunahing mga tab at mga item ng menu ay na-internationalise na.

### Lokalisasyon ###

Ang suporta para sa sumusunod nga mga wika ay naisagawa sa bersyong ito:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Ingles</td>
   <td>Ang default na wika</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Brazilian Portuguese</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Aleman</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Polish</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Espanyol</td>
   <td></td>
  </tr> 
 </tbody>
</table>

### Pagpipilian ng Wika ###

Sa simula ay papipiliin ka ng wikang gagamitin.
Ang mga bagong wika ay awtomatikong natuklas ng presensiya ng mga file na may mga pangalan ng form na Messages\_<locale>.properties sa ZAP directory.

## Maliit na mga pagbabago: ##

### Hindi pinagana na mga 'default file' plugin ###

Ang mga plugin na nagtutuklas ng default na mga file ay epektibong ginawang paulit-ulit ng bagong scanner ng brute force.
Ang mga ito ay hindi pinagana.

### Mga buod ng scanner ###

Ang mga bilang ng mga numero at mga uri ng kasalukuyang scan ay ipinapakita na ngayon sa [footer][].

## Tingnan din sa ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Panimula</a></td>
   <td>ang panimula ng ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpReleasesReleases" rel="nofollow">Mga Release</a></td>
   <td>ang buong set ng mga release</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpCredits" rel="nofollow">Credits</a></td>
   <td>mga tao at grupo na ginawang posible ang release na ito</td>
  </tr> 
 </tbody>
</table>


[Aktiboong Scan tab]: HelpUiTabsAscan
[Spider tab]: HelpUiTabsSpider
[Sites tab]: HelpUiTabsSites
[footer]: HelpUiFooter