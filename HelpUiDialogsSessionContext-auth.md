# Ang konteks ay nag papatunay sa iskren ng session #

Ito ay isa sa mga [Sesyon konteks iskren][] ito ay nag papahintulot sa iyo na pamahalaan ang mga paraan [Nag pagpapatunay][] ito ay ginawa para sa kontekto. Tandaan Ang pagpapalit ng patunay matapos ito ay gamitin ay magiging paraan para ito ay matukoy at ito ang magiging dahilan para ito ay matanggal, at ang uri ng gumagamin ng kridensial ay kaylangan maging pareho sa pamamaraan ng nag papatunay. Matapos mapili ng paraan at uri ng pagpapatunay ang pagpipilian ay kaylangan maisaayos base sa paraan ng pagpapatunay.

#### Ang Manu manung pagpapatupad ####

Walang kaylangan isaayos sa paraan ng pagpapatunay. Basahin [more][]...

#### Batay sa anyo ng pagpapatunay ####

Para maisaayos ang paraan ng pagpapatunay kaylangan mong bigyan **ang login url**, para mapalitan ang login Kahilingan ay tuparin, ang **nilalaman ng kahilingan** (POST data), Kung kinakaylangan, kilalanin ang **mga parameter** ginagamit para masupplayan ang 'username' at 'password'. Kung ang request body ay walang maibigay, ang login request ang gaganap dito bilang isang HTTP GET, at Kung Hindi man ang HTTP POST ang gagamitin. Ang mga kredensyal mismo ang umaayos sa [Mga gumagamit][] tab. Basahin [more][more 1]...

#### Pagpapatunay ng HTTP/NTLM ####

Para maisaayos ang paraan ng pagpapatunay, kaylangan mung suplayan **ang hostname** at ang **port** at ang server Ang pagpapatunay ay natapos na at ang **nasasakupan** ang kredensiyal ay nag aplay. para ang kredensiyal mismo ang magsaayos ng [Mga gumagamit][] tab. Basahin [more][more 2]...

#### Base sa iskrip ng pagpapatunay ####

Para magamit ang paraan ng pag papatunay. Ikaw **una** kaylangan sumulat (and save) ng **Ang iskrip ng pagpapatunay** gamit ang **Mga iskrip** tab (tignan ang halimbawang ibinigay ng templates para sa script type at sa script tab). At kaylangan mung lagyan ng pangalan ang script sa listahan ng dropdown. Pagkatapos mung piliin ang script, kaylangan mung pindutin ang **Load** pindutan, naglo-load ang lahat ng hinihinge ng script. Anuman mga parameter ang tinurukoy mo bilang *kinakaylangan* o *opsyonal* sa script makikita ang pagtukoy sa interface. Ang pag papahalaga ay maaaring gamitin sa script, upang mapatunayan, ang nakakita ang mag bibigay ng halimbawa sa pagpapatunay ng mga script. Siguraduhin matapos mung gawin ang anuman pagbabago sa parameters ay hinihinge ng pagpapatunay ng script at marireload mo ang script. Kung Hindi, ang mga parameter na nakikita sa interface ay hindi na magagamit pa sa pagpapatunay at ang mga error ay maaring mangyari. Ang *ang mga kredensiyal* ginamit para sa bawat gumagamit Sa panahon ng otentikasiyon prosessend ganun din pinatunayan ito ng otentikasiyon script at ito ay isinaayos ng mga [Mga gumagamit][] tab. Basahin [more][more 3]...

## Sa pamamagitan ng pag aakses ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTlmenuFile" rel="nofollow">Itaas ang antas ng payl menu</a></td>
   <td>Ang mga properties...'menu item</td>
  </tr> 
 </tbody>
</table>

## Tignan din ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiOverview" rel="nofollow">Ang kabuoan ng UI</a></td>
   <td>para sa pangkalahatang ideya ng mga gumagamit ng interface</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsDialogs" rel="nofollow">Ang mga dialog</a></td>
   <td>para sa mga detalye ng mga dialog o mga popup </td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsSessionContexts" rel="nofollow">Sesyon konteks screens</a></td>
   <td>para sa detalye ng mga iba pang Conteks screen</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpStartConceptsAuthentication" rel="nofollow">Otentikasyon</a></td>
   <td>para sa pangkalahatan ideya ng otentikasyon </td>
  </tr> 
 </tbody>
</table>


[Sesyon konteks iskren]: HelpUiDialogsSessionContexts
[Nag pagpapatunay]: HelpStartConceptsAuthentication
[more]: HelpStartConceptsAuthentication#manual
[Mga gumagamit]: HelpUiDialogsSessionContexts#users
[more 1]: HelpStartConceptsAuthentication#formBased
[more 2]: HelpStartConceptsAuthentication#httpAuth
[more 3]: HelpStartConceptsAuthentication#scriptBased