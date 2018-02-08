# Mga Parametro ng Estruktura #

Mga parametro ng Estruktura ay isang tipo ng [Pag-iiba ng Estruktura][] kung saan tinutukoy ang mga parametro ng kumakatawan sa aplikasyon ng estruktura sa halip na gumamit ng datos.


Sa 'tradisyonal' na mga aplikasyon ng web ang estruktura ng mga aplikasyon ay tipikal na tinukoy sa pamamagitan ng mga path ng URL at ang datos ay naglalaman ng mga parametero ng URL at datos ng POST.
Mga URL gaya ng:

 *  https://www.example.com/app/aaa?ddd=eee
 *  https://www.example.com/app/aaa?ddd=fff
 *  https://www.example.com/app/aaa?ddd=ggg

ay kinakatawan ng [Mga site tab][] bilang isang 'node' sa puno:

 *  Mga Site
    
     *  https://www.example.com
        
         *  app
            
             *  GET:aaa(ddd)

Ang mga Site ng puno ay napakahalaga bilang ito ay mga sumasalamin ng ZAP sa pag-unawa ng aplikasyon ng estruktura.
Kung hindi ito magandang representasyon ng estraktura pagkatapos ng ZAP ay hindi magagawang umatake ng epektibo sa aplikasyon.

Sa 'solo' na pahina ng mga aplikasyon sa isang parametro ay ginamit sa pagpapahiwatig ng lohikal ng 'pahina':

 *  https://www.example.com/app/aaa?page=p1&ddd=eee
 *  https://www.example.com/app/aaa?page=p2&ddd=fff
 *  https://www.example.com/app/aaa?page=p3&ddd=ggg

itong 3 mga URL na kumakatawan sa iba't ibang lohikal ng mga pahina, pero sa pamamagitan ng default ZAP ay maaari pa rin kumatawan para sa kanila bilang isang node:

 *  Mga Site
    
     *  https://www.example.com
        
         *  app
            
             *  GET:aaa(ddd,page)

Ito ay isang problema dahil ang ZAP ay hindi na ngayon aatakihin ang lahat ng pagpapaandar ng aplikasyon.

Sa mga term ng ZAP ang 'pahina' ng parametro ng URL ay isang 'parametro ng estruktura' - ang isang parametro ay mga tumutukoy ng parte ng estruktura ng aplikasyon.
Maaari mong tukuyin ang estruktura ng mga parametro sa pamamagitan ng pagdagdag ng aplikasyon sa isang [Konteksto][] at pagkatapos ng mga ito kumpigurahin sa pamamagitan ng [Konteksto ng Sesyon sa Estruktura ng Iskrin][].
Kapag nagawa mo na itong mga pahina ay magiging tama ang kinatawan bilang 3 mga node:

 *  Mga Site
    
     *  https://www.example.com
        
         *  app
            
             *  aaa
                
                 *  GET:p1(ddd,page)
                 *  GET:p2(ddd,page)
                 *  Get:p3(ddd,page)

## Na-access sa pamamagitan ng ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsSessionContext-struct" rel="nofollow">Konteksto ng Sesyon sa Estruktura ng Iskrin</a></td>
  </tr> 
 </tbody>
</table>

## Maaari ring tingnan sa ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiOverview" rel="nofollow">Pangkalahatang ideya ng UI</a></td>
   <td>para sa pangkalahatang ideya ng gumagamit ng interface</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpStartConceptsConcepts" rel="nofollow">Mga tampok</a></td>
   <td>ibinigay ng ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpStartConceptsStructmods" rel="nofollow">Mga babaguhing estruktura</a></td>
   <td>mga kontrol kung saan babaguhin kung paano ang mga kumakatawan sa ZAP ng estruktura ng aplikasyon</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpStartConceptsDdc" rel="nofollow">Nilalaman ng Driven na Datos</a></td>
   <td>kung saan tinutukoy ang mga path ng URL sa kinatawan ng datos</td>
  </tr> 
 </tbody>
</table>


[Pag-iiba ng Estruktura]: HelpStartConceptsStructmods
[Mga site tab]: HelpUiTabsSites
[Konteksto]: HelpStartConceptsContexts
[Konteksto ng Sesyon sa Estruktura ng Iskrin]: HelpUiDialogsSessionContext-struct