# Mga Opsyon ng Screen ng Koneksyon #

Ang mga Opsyon ng Screen ng Koneksyon ay nagpapahintulot sa iyo na magkumpigura ng mga opsyon sa koneysyon ng ZAP:

### Timeout sa segundo ###

Ginagawa nitong mas madaling suriin ang mga mabagal na application.

### Default na User Agent ###

Ang user agent na dapat gamitin ng ZAP sa paglilikha ng mga mensahe ng HTTP (halimbawa, mga mensahe ng spider o mga kahilingan ng CONNECT na papalabas na proxy).

### Header ng Kahilingan ng Solong Cookie ###

Kumukontrol kung ang ang mga pinamamahalang cookies ng ZAP ([Paganahin ang Pagsusubaybay ng Sesyon (Cookie)][Paganahin ang Pagsusubaybay ng Sesyon _Cookie]) ay dapat itakda sa isang solong "Cookie" header ng kahilingan o maramihang "Cookie" header ng kahilingan, kapag nagpapadala ng isang HTTP na kahilingan sa server.

### DNS ###

#### Mga Matagumpay na Query ng TTL ####

Tumutukoy sa kung gaano katagal dapat naka-cache ang matagumpay na mga query ng DNS:

 *  Negatibong bilang, i-cache magpakailanman;
 *  Zero, hindi pinapagana ang caching;
 *  Positibong bilang, ang bilang ng segundo na maka-cache ang mga query.

**Paalala:** Ang mga pagbabago ay inilapat pagkatapos ng restart.

Ang opsyon ay maaari ring itakda gamit ang `-config` na argumento ng command line na may key `connection.dnsTtlSuccessfulQueries`.

### Mga Protocol sa Seguridad ###

Nagpapahintulot na makapili ng mga bersyon ng SSL/TLS na pinagana para sa papalabas na mga koneysyon (halimbawa, sa mga server). Kahit na isang bersyon ay dapat na pinagana, mga bersyon na hindi suportado ng JRE ay hindi mapipili and hindi paganahin.
Ang opsyon na SSLv2Hello ay dapat piliin kaugnay sa kahit isang bersyon ng SSL/TSL.

### Gumamit ng Proxy chain ###

Ang bahaging ito ay nagpapahintulot sa iyo na kumonekta ng isa pang proxy para sa mga papalabas na koneksyon.
Ito ay madalas na kinakailangan sa isang corporate environment.

### Pagpapatunay ng Proxy ###

Ang bahaging ito ay nagpapahintulot sa iyo na magkumpigura ng papalabas na pagpapatunay ng proxy.

## Tingnan din sa ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Kabuuan ng UI</a></td>
   <td>para sa kabuuan ng interface ng gumagamit</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsOptionsOptions" rel="nofollow">Mga diyalogo ng mga opsyon</a></td>
   <td>para sa mga detalye ng ibang mga Opsyon ng screen ng diyalogo</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpCmdline" rel="nofollow">Command Line</a></td>
   <td>para sa mga detalye ng Command Line</td>
  </tr> 
 </tbody>
</table>


[Paganahin ang Pagsusubaybay ng Sesyon _Cookie]: HelpUiTlmenuEdit