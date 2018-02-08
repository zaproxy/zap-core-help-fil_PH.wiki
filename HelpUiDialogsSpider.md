# Diyalogo ng Spider #

Ang diyalogong ito ay naglulunsad ng [spider][].


## Saklaw ##

Ang unang tab ay nagpapahintulot sa iyo na pumili o baguhin ang panimula.
Kung ang panimulang punto ay nasa isa o higit pang [Konteksto][] magagawa mong pumili ng isa sa kanila.
Kung ang kontekstong iyon ay mayroong anumang [Mga Gumagamit][] na itinutukoy, magagawa mong pumili ng isa sa kanila.
Kung pumili ka ang isa sa mga gumagamit, ang spider ay magsasagawa bilang gumagamit na iyo, na ang ZAP ay (muli)nagpapatunay bilang gumagamit kung kinakailangan.

Kung pumili ka ng 'recurse' ang lahat ng mga noda sa ilalim ng isa sa pinili ay magagamit din upang mag-seed sa spider.

Kung pumila ka 'Spider Subtree Lamang', ang spider ay mag-a-access lamang ng mga mapagkukunan na nasa ilalin ng panimulang punto(URI). Kapag sinusuri kung aang mapagkukunan ay natagpuan sa loon ng tinutukoy na subtree, ang spider ay itinuturing lamang ang pamamaraan, host, port, at ang mga bahagi ng path ng URI.

Kung pumili ka ng 'Ipakita ang mga advance na opsyon', ang mga sumusunod na tab ay ipapakita na nagbibigay mg pinong kontrol ng grain sa proseso ng spider.

Pag-click sa 'I-reset' na pindutan ay magri-reset sa lahat ng mga opsyon sa kanilang default na halaga.

## Advanced ##

Ang mga parameter sa tab na ito ay tumutugon sa parehong parameter sa [Mga Opsyon ng Spider screen][].

## Na-access sa pamamagitan ng ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsSpider" rel="nofollow">Spider tab</a></td>
   <td>'Bagong Pag-scan' na pindutan</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsSites" rel="nofollow">Tab ng mga Site</a></td>
   <td>'Atake / Spider...' right click menu item</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsHistory" rel="nofollow">Tab ng Kasaysayan</a></td>
   <td>'Atake / Spider...' right click menu item</td>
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


[spider]: HelpStartConceptsSpider
[Konteksto]: HelpStartConceptsContexts
[Mga Gumagamit]: HelpStartConceptsUsers
[Mga Opsyon ng Spider screen]: HelpUiDialogsOptionsSpider