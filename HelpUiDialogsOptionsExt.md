# Mga Opsyon ng Screen ng mga Extension #

Ang screen na ito ay nagpapahintulot sa iyo na paganahin/hindi paganahin ang mga extension na magagamit sa ZAP, sa core man o idinagdag ng [add-ons][].

### Paganahin/Hindi Paganahin ang mga Extension ###

Ang mga gumaganang extension ay nai-load ng ZAP, kaya naman nagdaragdag ng mga andar na ibinigay sa pamamagitan ng mga extension na iyon. Ang mga hindi pinagana na extension ay hindi mai-load.

### Mga Core Extension ###

Ang mga core extension ay mga extension na kapag hindi pinagana ay makapaghina sa napakaliit na pag-andar ng ZAP. Ang mga extension na minarkahan bilang core ay hindi maaaring hindi paganahin.

*Paalala: Ang mga core extension ay maaaring hindi paganahin sa pamamagitan ng file ng kumpigurasyon, kahit na ito ay hindi inirerekomenda.*

### Extensions' Dependencies ###

Ang mga extension ay maaaring nakasalalay sa iba pang mga extension para gumana. Kapag ang isa sa mga extension na iyon (dependencies) is hindi pinagana, gagawin nito awtomatikong hindi paganahin ng ZAP ang lahat ng mga extension na nakasalalay sa mga ito. Kaaya maaaring mangyari na kapag hindi pinapagana ang isang extension, ang ibang extension (na nakasalalay nito) ay hindi din paganahin. Awtomatikong hindi pinagana na mga extension ay hindi papahintulutan na paganahin hangga't ang lahat nga dependencies ay pinagana na.

*Paalala: Kailangan mong i-restart ang ZAP para magkabisa ang mga pagbabago.*

## Tingnan din sa ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiOverview" rel="nofollow">Kabuuan ng UI</a></td> 
   <td>para sa kabuuan ng interface ng gumagamit</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiDialogsOptionsOptions" rel="nofollow">Mga Diyalogo ng mga Opsyon</a></td> 
   <td>para sa mga detalye ng ibang mga Opsyon ng screen ng diyalogo</td> 
  </tr> 
 </tbody>
</table>


[add-ons]: HelpStartConceptsAddons