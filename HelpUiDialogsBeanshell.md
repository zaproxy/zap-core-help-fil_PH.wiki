# BeanShell Console diyalogo #

### Pambungad o ano ang BeanShell ###

Ang [BeanShell][] ay isang interactive na shell ng Java na maaaring magamit upang isagawa ang BeanShell script. Ang mga script na ito ay pinasimpleng porma ng Java na gumamit ng maraming elemento mula sa syntax ng Java, ngunit sa mas panisimpleng scripting format. Lahat ng Java code ay balido ding Beanshell code. Integrasyon ng BeanShell sa OWASP ZAP ay nagbibigay-daan sa iyo na magsulat ng script gamit ang mga function ng ZAP at data set. Ito ay maaaring maging isang napaka na malakas na tampok para sa pagsusuri ng mga web application.

### BeanShell Console ###

Ang console ay nagsimula mula sa kasangkapan menu, at naglalaman ng isang split screen na kung saan ay sa itaas na kalahati ng interactive console ng BeanShell at sa ilalim ay kalahati sa isang simpleng text editor. Para sa mga kumplikadong script, ikaw ay hinihikayat na gamitin ang isang editor ng Java. Ang mga script ay pwedeng ma-load, naligtas at nasuri mula sa editor.

Kapag ang BeanShell ay nagsimula sa isang numero ng mga bagay mula sa ZAP ay magagamit para sa paggamit, namely:

 *  ang *modelo* pareho, sa pamamagitan ng mga bagay na ito ay pinangalanan ng ***modelo***
 *  sa *SiteTree* puno ng kasalukuyang site sa pamamagitan ng ang ***site*** na bagay
 *  isang halimbawa ng *HttpSender* sa pamamagitan ng ang mga pakay ng ***nagpadala***

Pansinin na ang BeanShell ay maluwag na uri. Samakatuwid, ito ay hindi kinakailangan upang ipahayag ang mga variable bago gamitin ang mga ito - dahil ito ang mga script na medyo maikli kaysa regulat na Java. Pero Siyempre, kung gusto mong tukuyin ang uri ng maaari mong.

### Ang paggamit sa Mapa sa site ###

Magsimula tayo sa isang bagay kapaki-pakinabang at karaniwang: Iterate sa pamamagitan ng lahat ng mga site na noda at suriin para sa pagkakaroon ng isang file na ito. Isang script na ito ay nalikha na isinasagawa ang mga ito, pinili *na Load* at pumili ng mga file na *example.tree.bsh*.

``````````
import org.apache.commons.httpclient.URI;
import org.parosproxy.paros.network.HttpMessage;
import org.parosproxy.paros.model.*;

Tree () {
	
	find (SiteNode node, String resource) {
		if (node == null) return;
		ref = node.getHistoryReference();
		if ((ref != null) && (!node.isLeaf())) {
			checkExists(ref, resource);    
		}
		for (i=0;i<node.getChildCount();i++) {   
			try {
				find (node.getChildAt(i), resource);
			} catch (Exception e) {
				e.printStackTrace();
			}
		}
	}
	
	checkExists(ref, resource) {
		u = ref.getHttpMessage().getRequestHeader().getURI().toString() + "/" + resource;
		msg = ref.getHttpMessage();
		msg.getRequestHeader().setURI(new URI(u));
		sender.sendAndReceive(msg, true);
		if (msg.getResponseHeader().getStatusCode() == 200) {
			print("Found: "+msg.getRequestHeader().getURI().toString());
		}
	}

	return this;
}
``````````

Bago pag-click Evaluate, una mag-browse sa isang site sa pamamagitan ng ZAP dagdagan ang puno:

Ngayon i-click ang evaluate para magsagawa ng script na nasa editor. Kung walang mga mali, saka ikaw ay pwedeng mag-umpisa gamit ang object defined na nasa script sa pamamagitan ng issuing sa mga command na ito:

``````````
t = Tree();
``````````

Ito ay nagtayo ng isang bagong bagay sa puno at nagtatalaga ng isang reference sa *t*.

``````````
t.find(sites.getRoot(), "index.html");
``````````

Tawagan ang *Maghanap ng* paraan sa h, na kung saan ay tumatagal ng isang *SiteNode* bilang ang unang argument at sanggunian upang mahanap ang bilang ikalawang. Sa kasong ito, ang pamamaraan ay iterate sa pamamagitan ng lahat ng mga nodes sa mga puno, dahil tayo ay nagsimula sa ugat, at makikita ang index.html file.

Sa halip na iterating sa pamamagitan ng lahat ng mga nodes, din makakapili tayo upang simulan ang isang partikular na node gamit ang *findChild* na pamamaraan.

Ito ay dapat magbigay sayo ng ilang ideya ng kapangyarihan ng BeanShell sa ZAP. Ngunit lubos na kasakapanin ito, kailangan mong pag-aralang mabuti ang mga panloob na API at mga BeanShell na mga tampok. Ang Beanshell ang naging setup para mabigyan na ganap na access sa lahat ng mga panloob na mga bagay ay mga pamamaraan - maging pribadong isa.

### Ang Simpleng HTTP na hiling ###

Sa susunod na halimbawa, lumikha kami at magpadala ng direktang HTTP sa interactive console:

``````````
TBD
``````````

Upang lubos na magamit ang kapangyarihan ng BeanShell, dapat mong pamilyar sa mga internasyonal na ZAP. Ang nagpadala na object ay parehong instance sa paggamit ng Manual Request Editor at nga awtomatiko na gumamit ng proxy na mga setting na nagtakda sa ZAP na configurasyon.

``````````
TBD
``````````

### Mga tip ###

Gamitin ang unset(String) command para ma-unset ang anumang idineklarang mga variable, mga pamamaraan o mga bagay. Ito ay kapaki-pakinabang kung gusto mong palitan ang isang paraan na pagpapahayag sa kasalukuyang namespace. Tandaan na ang utos ay tumatagal ng isang String argumento, hindi isang bagay, kaya sa pag-unset sa bagay na ginagamit natin sa itaas, ito ay dapat: unset(“t”); at hindi unset(t)

## Ma-access sa pamamagitan ng ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTlmenuTools" rel="nofollow">Itaas ang antas ng menu ng Tools</a></td>
   <td>Item na 'BeanShell Console'</td>
  </tr> 
 </tbody>
</table>

## Tignan din ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Ang UI Overview</a></td>
   <td>para sa kabuoan gumagamit ng interface</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsDialogs" rel="nofollow">Mga dialogo</a></td>
   <td>para sa mga detalye ng diyalogo o mga popup </td>
  </tr> 
 </tbody>
</table>


[BeanShell]: http://www.beanshell.org/