# Pangbreak na tab #

Ang Pangbreak na tab ay magpapahintulot sa iyo na baguhin ang hiling o tugon kapag ito ay mahuli ng ZAP gamit ang [punto ng pagbreak][].
Ito ay magpapahintulot sa iyo na baguhin ang mga elemento na hindi mo mababago sa normal na paraan gamit ang iyong browser, kasali ang:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Ang header</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Natatagong mga field</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Hindi mapaganang mga field</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Ang mga field na gumagamit ng javascript upang masala palabas ang ilegal na mga karakter</td>
  </tr> 
 </tbody>
</table>

Ang pamamaraang ito ay susi upang epektibong ma-pen test ang iyong aplikasyon.

Ang dalawang mga panel ay mananatili lamang na maglalaman ng kahit ano kapag ang ZAP ay makakuha ng hiling o tugon.
Maari mong baguhin ang kahit ano sa dalawang mga panel at i-forward ang hiling o tugon gamit ang mga button sa [Pinakamataas na Lebel ng Toolbar][].

Ang paghila pababa ay magpapahintulot sa iyo na pumili ng ibang [Mga View][] para sa hiling o tugon na header at katawan.

Habang ang Pangbreak na tab ay hindi magagamit ang icon na ito ay naka-grey na krus:   ![101grey.png][] 
Kapag ang [punto ng pagbreak][] ay natamaan ang pangtab na icon ay magiging pulang krus:   ![101.png][] .


## Kanang pagclick ng menu ##

Ang kanang pagclick sa isang noda ay magdadala pataas ng menu na magpapahintulot sa iyo na:

### Hanapin... ###

Ito ay magdadala pataas ng [Hanapin ang dialogo][].

### Pagencode/Pagdecode/Paghash... ###

Ito ay magdadala pataas ng [Pagencode/Pagdecode/Paghash ng dialogo][Pagencode_Pagdecode_Paghash ng dialogo].
Kung na-highlight mo na ang kahit anong teksto ay ito ay automatikong masasali sa loob ng dialogo.

### Kopya ###

Ito ay magkokopya ng napiling string sa klipboard.

## Tingnan din ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Ang Kabuuan ng UI</a></td>
   <td>para sa kabuuan ng interface sa gagamit</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTabsBreakpoints" rel="nofollow">Mga pangbreak point na tab</a></td>
   <td>para sa mga detalye kung paano baguhin o burahin ang mga break point</td>
  </tr> 
 </tbody>
</table>


[punto ng pagbreak]: HelpStartConceptsBreakpoints
[Pinakamataas na Lebel ng Toolbar]: HelpUiTltoolbar
[Mga View]: HelpUiViews
[101grey.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/101grey.png
[101.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/101.png
[Hanapin ang dialogo]: HelpUiDialogsFind
[Pagencode_Pagdecode_Paghash ng dialogo]: HelpUiDialogsEnc_dec