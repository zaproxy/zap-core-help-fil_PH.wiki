# Diyalogo ng Progreso sa Pag-scan #

Ito ay nagpapakita sa iyo sa katayuan ng isang [aktibong pag-scan][].


### Tab ng Progreso ###

Ito ay nagpapakita kung aling patakaran ng pag-scan ang tumatakbo para sa bawat host na na-scan, pati na rin ang ibang mga detalye gaya ng lumipas na oras na sila'y tumatakbo at ang bilang ng mga kahilingang ginawa sa bawat panuntunan.
Ito rin ay nagpapahintulot sa iyo na laktawan ang patuntunan na kung saan ay kasalukuyang tumatakbo sa pag-click sa 'Laktawan ang kasalukuyang tumatakbo na aktibong pag-scan' na pindutan ![137.png][] sa kulumna ng Katayuan.

### Tab ng Tsart ng Tugon ###

Ito ay nagpapakita ng bilang ng mga tugon kada segundo na natanggap ng ZAP habang aktibong nag-scan sa isang site.
Ang mga tugon ay naka-tsart kada 'Grupo ng code sa katayuan ng tugon ng HTTP':

 *  1xx Nakapagtuturo
 *  2xx Tagumpay
 *  3xx Pag-redirect
 *  4xx Kamalian sa Client
 *  5xx Kamalian sa Server

Maaari mong i-zoom sa pamamagitan ng pagpili sa isang parte ng tsart gamit ang iyong mouse.
Maaari mo ring i-right click ang tsart para sa mga karagdagang opsyon.
Ang mga patindig na bar ay humigit-kumulang na nagpapahiwatig kapag ang bawat patakaran ng pag-scan ay nagsisimula (ito ay masyadong mahirap para maging tumpak).
Ang tsart ay mababago lamang habang nakabukas, kung isara mo at muling buksan ang tsart, ang nakaraang data ay mawawala.
Bilang default, ang pinakamataas na oras na isasakop ng tsart ay 10 minuto, maaari mong baguhin ito sa pamamagitan ng [Opsyon ng screen ng Aktibong Pag-scan][].

## Na-access sa pamamagitan ng ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsAscan" rel="nofollow">Tab ng Aktibong Pag-scan</a></td>
   <td></td>
  </tr> 
 </tbody>
</table>

## Tingnan din ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Pangkalahatang-ideya ng UI</a></td>
   <td>para sa pangkalahatang-ideya ng interface ng gumagamit</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsDialogs" rel="nofollow">Mga Diyalogo</a></td>
   <td>para sa mga detalye ng mga diyalogo o popup </td>
  </tr> 
 </tbody>
</table>

## Mga Panlabas na mga Link ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="https://en.wikipedia.org/wiki/List_of_HTTP_status_codes" rel="nofollow">https://en.wikipedia.org/wiki/List_of_HTTP_status_codes</a></td>
   <td></td>
  </tr> 
 </tbody>
</table>


[aktibong pag-scan]: HelpStartConceptsAscan
[137.png]: https://github.com/zaproxy/zap-core-help/wiki/images/10/137.png
[Opsyon ng screen ng Aktibong Pag-scan]: HelpUiDialogsOptionsAscan