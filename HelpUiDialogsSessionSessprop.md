# Ang mga katangian ng sesyon sa dayalugo #

Ito ang nagpapahintulot sayo na maset ang katangian ng sesyon na binubuo ng mga sumusunod na iskren:

### Pangkalahatan ###

Ito ay nagpapahintulot sa iyo na lagyan ng pangalan ang sesyon at ilarawan.

### Ibukod mula sa proxy ###

Ito ay nagpapahintulot sayo na pamahalaan ang mga URL na hindi pinansin ng lokal na mga proxie.

### Ibukod mula sa scanner ###

Ito ay nag papahintulot sa iyo na pamahalaan ang mga URL na hindi pinansin ng scanner.

### Ibukod mula sa spider ###

Ito ay nagpapahintulot sa iyo na pamahalaan ang mga URL na hindi pinansin ng spider (standard and AJAX).

### Konteksto ###

Isang set ng mga screen para sa namamahala [konteksto][]

## Mga regex ng URL ##

Sa mga *Hiniwalay mula \** ang mga dialog na naipasok mo ng regular sa expresyon upang matukoy ang mga URL habang ikaw ay umaalis sa nagiisang meta-karakter kasama ang backslash, maari murin gamitin ang **\\Q...\\E** alisin ang pagkakasunod-sunod. ang lahat ng mga karakter sa pagitan ng **\\Q** at ng **\\E** ang interpreted ay literal na karakter ng. E.g. \\Q\*\\d+\*\\E katugma ng literal natekstong \*\\d+\* ang pag kakaalis ng pag kakasunod-sunod ay magagamit sa ZAP kung hindi ka kasama sa mga URL sapamamagitan ng mga menu.
**Tandaan:** Kung ang iyong URL ay naglalaman ng "\\E", at kaylangan mong sundin ang mga step. kung gagamit ka ng **\\Q...\\E** alisin ang pagkakasunod-sunod:

 *  Buksan ang nasirang pagkakasunod-sunod
 *  Isarado ang nasirang pagkakasunod-sunod bago ang karakter na"\\E
 *  Alisin ang backslash
 *  Buksan pagkatapos ng "\\E" ang iba pang nasirang pagkakasunod-sunod;
 *  Isarado ang nasirang pagkakasunod-sunod tulad ng karaniwan.


Halibawa: subdomain.example.com/path?a=**\\E**&moredata=2 ay dapat lumitaw bilang *\\Qsubdomain.example.com/path?a=\\E***\\\\E***\\Q&moredata=2\\E*

## Sa pamamagitan ng akses ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTlmenuFile" rel="nofollow">Itaas ang antas ng payl ng menu</a></td>
   <td>ang mga propertie...' menu item</td>
  </tr> 
 </tbody>
</table>

## Tignan din ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Kabuoan ng UI</a></td>
   <td>para sa kabuoang gumagamit ng interface</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsDialogs" rel="nofollow">Mga dayalogo</a></td>
   <td>para sa mga detalye ng mga dayalogo o mga popup </td>
  </tr> 
 </tbody>
</table>


[konteksto]: HelpStartConceptsContexts