# Integració entre BMX6 i BGP en dispositius basats en LEDE

Autor: Víctor

Les xarxes basades en el protocol [BMX6](http://bmx6.net/projects/bmx6) o mesh en el sentit més ampli, constitueixen part de la xarxa guifi.net des de fa alguns anys. BMX6 és un protocol de routing dinàmic de capa 3 de tipus vector de distància. BMX6 permet establir un domini de routing intern, és a dir, els nodes que el conformen són capaços d'anunciar i calcular la distància a certa destinació, i finalment triar el veí més adient. Fóra d'aquests dominis BMX6 l'anunci de prefixes i càlcul de rutes es
fa amb protocols diferents, ja sigui OSPF o bé BGP.

Un dels principals problemes que hi ha és la correcte integració entre una xarxa basada en BMX6 i els nodes frontera BGP de tal manera que:
 
- Els prefixes de xarxa del domini BMX6 s'anunciïn cap els peers BGP
- Els prefixes de xarxa provinents dels peers BGP s'anunciïn dins el domini BMX6
- Que dos o més routers frontera BGP anunciïn els prefixes externs al domini i que aquest permeti el trànsit
 
En una primera fase els dos primers punts s'han implementat amb èxit a les xarxes de Sant Andreu, La Sagrera i P9SF. En aquests moments es troben sota el mateix domini de routing BMX6 a través d'enllaços metropolitans FTTH. El tercer punt és el que presenta més dificultats.

La única implementació de BMX6 no és inclosa en cap producte o firmware comercial. Les xarxes mesh implantades a Guifi.net fan servir [QMP](http://qmp.cat) com *third-part* firmware. Aquest firmware suporta el maquinari més emprat en aquestes xarxes, és a dir, Nanostation M5 de Ubiquiti Networks.

Tanmateix, els nodes que han de implementar les funcions de integració amb BGP requereixen de configuracions massa específiques que estan fóra de l'abast de QMP.

Hem abordat una solució al problema de la manera més general possible per tal que sigui reproduïble a d'altres xarxes. Passem doncs a descriure el plantejament de l'escenari i a avaluar-ne els resultats.

## Descripció de l'escenari i objectius

Considerem una xarxa basada en BMX6 com les desplegades actualment a Guifi.net a Barcelona. Quasi tots els nodes incorporen una o més interfícies WLAN a 5GHz 802.11n amb maquinari de baix cost, típicament Nanostation M5. En uns pocs emplaçaments es disposa de maquinari especialitzat en l'intercanvi de rutes i accés a Internet. Aquests emplaçaments compten (o poden comptar fàcilment) amb encaminadors amb **únicament interfícies Ethernet, amb força més recursos de CPU i memòria* que la resta de nodes WLAN.

Considerem que tenim dins d'una xarxa o domini BMX6 dos d'aquests encaminadors que anomenem *Nodes de intercanvi mesh (MXN)*. Aquests estan enllaçats d'una banda a un supernode veí de *infraesctructura (ISN)* i de l'altra a la resta de la xarxa BMX6 per interfícies Ethernet. Considerem també que els supernodes veïns implementen BGP i tenen números d'AS diferents.

Segons veiem a la següent figura, els nodes ISN1 i ISN2 estableixen les corresponents connexions BGP amb els MXN1 i MXN2. Donat que tenen números de AS diferents, apliquen la variant eBGP del protocol BGP. Com que estan connectats a través d'una mateixa interfície de xarxa, els prefixes anunciats des de ISNx i rebuts per ISNx es tradueixen en rutes de tipus *reachable* a les respectives taules del kernel. Tanmateix MXN1 i MXN2 en general no estan connectats directament. BMX6 no estableix túnels entre els nodes de manera permanent i completament bidireccionals, de manera que a efectes del daemon de routing BGP no es consideren directament connectats.

~~~ {}
   (E)                                                                   (F)
    |                                                                     |
+---+---+                                                             +---+---+
|  ISN1 |                                                             |  ISN2 |
|  AS1  |                                                             |  AS3  |
+---+---+                                                             +---+---+
    | ^                                                                  ^|
    | |(A)    +------+             +----+                +------+     (B)||
    | +------>| MXN1 |             |    |                | MXN2 |<-------+|
    +---------+ AS2  +-----\...\---+ MN +-----\....\-----+ AS2  +---------+
              |      |<------(C)-->|    |<------(D)----->|      |
              +------+             +----+                +------+
~~~

**Els objectius són:**

1. Permetre l'intercanvi dels prefixes de xarxa entre ISN1 i ISN2 de manera que un paquet provinent de (E) i de (F) arribi a la seva destinació a través del domini de routing BMX6
2. Anunciar els prefixes a tot el domini BMX6 provinents de ISN1 i ISN2
3. Anunciar els prefixes de les xarxes contingudes dins el domini cap a ISN1 i ISN2

## Estratègia general

Comencem discutint els anteriors punts (2) i (3). En el nostre escenari BMX6 fa les funcions de *Protocol d'Encaminament Intern (IGP)*. BMX6 calcula quin és el millor veí per assolir totes les destinacions (prefixes) anunciats per altres nodes (MN) que també implementen BMX6. En acabat, insereix a la taula de rutes la corresponent ruta cap aquella subxarxa. Per defecte aquesta taula és la *main* en sistemes Linux. D'altra banda BMX6 compta amb una extensió de programari (plugin Table) que permet anunciar automàticament els prefixes continguts a qualsevol taula de routing del sistema. Per tant, si usem una nova taula d'encaminament i fem que el daemon que implementa el protocol BGP insereixi les rutes anunciades pels peers BGP (A) i (B), podem satisfer l'objectiu 2. De manera inversa, el protocol BGP pot anunciar els prefixos que BMX6 ha inserit prèviament en forma de rutes a la taula *main* corresponents a subxarxes de dins el domini, satisfent l'objectiu 3.

Si un paquet cap a E arriba a ISN2, no té encara manera de saber que MXN2 pot encaminar-lo. Per resoldre aquest problema i per tant assolir l'objectiu 1, recorrem a l'establiment d'un peer BGP entre MXN1 i MXN2, és a dir, un BGP intern (iBGP). Amb una configuració adequada del daemon de BGP és possible transferir directament a rutes assolibles (*reachable*) els prefixes anunciats dins el peer iBGP. En aquest cas, ISN2 si que sabrà on enviar el paquet cap a E: el seu veí MXN2. Aquest encaminador per la seva banda ja ha rebut l'anunci per BMX6 del prefix de E i sap que MXN1 pot encaminar-lo.

**Aquesta solució implica que els anuncis enviats per iBGP i per BMX6 siguin coherents, és a dir, que mai s'anunciï un prefix pels peers eBGP que no pugui ser encaminat per BMX6.**


## Descripció de les plataformes de proves

Tot i que en en les xarxes en producció els nodes MN implementen [QMP](http://qmp.cat) sobre maquinari típicament de Ubiquiti Networks, hem trobat dificultats en usar aquest mateix firmware en els nodes MXN basats en configuracions avançades. [QMP](http://qmp.cat) permet la incorporació senzilla de nodes MN i per això implementa processos automàtics d'autoconfiguració basats en hipòtesis que no apliquen en els MXN. Hem preferit una alternativa minimalista, és a dir, que només implementi el programari estrictament necessari sense automatismes i plantejaments de programació *a priori*.

Pels MXN hem compilat una imatge de [LEDE](https://www.lede-project.org/) amb els següents paquets:

1. luci
2. bmx6, bmx6-uci-config, bmx6-json, bmx6-table i bmx6-sms
3. bird4, birdc4, bird4-uci
4. luci-app-bmx6 i luci-app-bird4

De manera complementària hem incorporat els paquets i mòduls del kernel *gre* i *ipip* per tal de poder usar els túnels GRE/IPIP per establir enllaços per FTTH a d'altres MXN.

Hem optat per [Bird](http://bird.network.cz/) com a daemon de routing dinàmic BGP, tot i que implementa altres protocols. Aquest programari és força versàtil i relativament fàcil de configurar. Permet també implementar filtres força sofisticats gràcies a un llenguatge d'scripting força potent i suporta taules de routing múltiples de manera natural.

Pel que fa al maquinari hem triat plaques Alix 2D2/2D3 Geode x86.

### Compilar LEDE

Comencem per clonar el repositori *git* de LEDE. Donem per suposat que el nostre sistema de compilació compta amb els paquets necessaris per fer-ho. Consulteu requeriments [aquí](https://wiki.openwrt.org/doc/howto/buildroot.exigence).

~~~ {.bash}
git clone http://git.lede-project.org/source.git
~~~
això crearà el directori de treball *source*. Si estem interessats en configurar túnels GRE/IPIP amb extrems amb IPs dinàmiques, podeu instal·lar el paquet *dtun* que de moment no es troba en els repositoris oficials. En aquest cas editeu l'arxiu *feeds.conf.default* i afegiu la darrera línia:

~~~ {}
src-git dtun https://github.com/dyangol/dtun.git
~~~

Després hem de descarregar i instal·lar els *feeds* de tots els paquets de LEDE per tal de triar els que volem incloure en la imatge.

~~~ {.bash}
cd source
./scripts/feeds update -a
~~~

En el nostre cas hem obtingut les següents versions de cada paquet rellevant:

- bmx6: revisió [2a87b770d3f9c254e3927dc159e2f425f2e0e83a](https://github.com/axn/bmx6/tree/2a87b770d3f9c254e3927dc159e2f425f2e0e83a), versió r2015080701
- bird: versió 1.6.0
- bird4-openwrt: versió 0.2

El darrer paquet *bird4-openwrt* permet gestionar l'arxiu de configuració de Bird des de la interfície de gestió web. Aquesta extensió de LuCI per gestionar el daemon Bird, conté diversos *bugs* que hem hagut de resoldre. D'altra banda hem hagut d'ampliar el suport de determinats protocols que han estat necessaris per implementar la solució. En el moment d'escriure aquestes línies encara no s'ha aprovat el *push request* en el repositori oficial. El patch és [aquest](/001-filters_fix_new_protocols.patch) que cal incloure en un nou directori *feeds/routing/bird-openwrt/bird4-openwrt/patches/*. Quan es compili la imatge s'aplicarà el patch. Instal·lem els paquets en l'estructura d'arxius de LEDE:

~~~ {.bash}
./scripts/feeds install -a
~~~

Creem un nou arbre de directoris per tal d'incorporar les configuracions per defecte incloses en el moment de la compilació. En concret afegim l'arxiu *rt_tables* modificat per tal de crear la taula 251 sota l'àlies *ebgp*:

~~~ {.bash}
mkdir -p files/etc/iproute2
~~~

Aquest arxiu ha de tenir aquesta forma:

~~~ {}
#
# reserved values
#
128     prelocal
255     local
254     main
253     default
0       unspec
#
# local
#
#1      inr.ruhep
251     ebgp
~~~


Triem els paquets, l'arquitectura i compilem la imatge:

~~~ {.bash}
make menuconfig
make
~~~

En el cas d'Alix 2D2/2D3 obtindrem la imatge *bin/targets/x86/geode/lede-x86-geode-combined-ext4.img.gz*, la descomprimim i la gravem a una targeta CF:

~~~ {.bash}
gunzip lede-x86-geode-combined-ext4.img.gz
sudo dd if=lede-x86-geode-combined-ext4.img of=/dev/sdX
~~~

amb *gparded* o una eina similar, ampliem la partició fins a ocupar tota l'espai lliure de la CF


## Diagrama funcional dels daemons de routing Bird i BMX6

Per configurar correctament els daemons de routing cal entendre els blocs funcionals de cada programa. Bird defineix de manera genèrica un conjunt de *protocols* representats en el diagrama per blocs. Cada protocol sincronitza els anuncis que rep i els envia a una taula de routing pròpia. Cada taula de Bird està vinculada a una taula de kernel real a través de protocols tipus *kernel*. Cada protocol pot acceptar filtres sobre els prefixes de rutes que intercanvia de manera que pot controlar els prefixos anunciats i acceptats. La sincronització entre taules diferents de Bird es fa amb el protocol *Pipe*.
A la següent figura també es pot apreciar el nom del filtre aplicat en cada vincle funcional.

~~~ {}
        BMX6        |     LINUX KERNEL   |         BIRD                   
                    |                    |               (export ISNn)  (import ISNn)        
                    |                    |                            ^|
                    |                    |                            |~ (ebgp_in/out)
                    |                    |                        +---------+
                    |                    |                        |   BGP   |
                    |                    |                        |Peer ISNn|
                    |                    |                        +---------+
                    |                    |                            ^|
                    |                    |                            ||
                    |                    |               (import)     |~
     +--------+     |       +-----+      |     +-------+ (all)     +-----+        +---------+
     | Table  |     |       |Table|------+---->|kernel2|---------->|Table|------->|  BGP    |------>(export MXNn)(ibgp_out)
<----| plugin |<----+-------|251  |<-----+-----|       |<----+-----|251  |<-------|Peer MIXn|<------(import MXNn)(ibgp_in)
     +--------+     |       +-----+      |     +-------+     |     +-----+        +---------+
                    |                    |                   |        ^|
                    |                    |                   |        || (import accept_from_peer_ISNn)
                    |                    |        (export)   |        |~ (export reject_no_zone2_prefix)
                    |                    |(reject_from_peer_MXNn)  +-----+
                    |                    |                         |pipe1|
                    |                    |                         +-----+
                    |                    |                            ^|
                    |                    |                            ||
                    |                    |                (import)    |~
     +------+       |       +-----+      |     +-------+   (all)   +------+       +-------+
---->| core |-------+------>|Table|------+---->|kernel1|---------->|Table |       |direct1|
<----|      |<---+  |       |main |<-----+-----|       |<----------|master|<------|       |<------(local ifaces)
     +------+    |  |       +-----+      |     +-------+  (export) +------+       +-------+
                 |                                          (all)
        (local networks)
~~~

BMX6 per la seva banda anuncia els prefixes que té pre-configurats, normalment els corresponents a les interfícies de xarxa *br-lan*. D'una altra banda, importa a la taula *main* els prefixes de la resta d'anuncis del domini BMX6. Els anuncis dels prefixes arribats de Bird, es fa a través del plugin Table referit a la taula d'intercanvi 251.


### Detall de les configuracions finals

Ha calgut crear un conjunt de filtres a Bird per tal d'implementar les següents polítiques destinades a assolir tots els objectius. Hem ubicat l'arxiu de filtres a */etc/bird4/filters/bgp*. Aquest és l'arxiu corresponent a un dels nodes MXN. L'altre és bàsicament el mateix però canviant la variable *krt_prefsrc* per tal de definir l'atribut d'adreça preferent d'origen amb una IP d'una de les interfícies de xarxa. Això permet que els paquets generats pel propi router tingui aquesta IP com origen. Una altre part que depèn del node és la inclusió del filter *reject_from_peer_X*, on *X* és el nom del protocol de BGP intern.

~~~ {}
function match_zone1_prefix() {

        return net ~ [
#                10.1.0.0/21{24,28},
#                10.1.192.0/21{24,28},
#                10.1.72.0/21{24,28},
#                10.1.8.0/21{24,28},
                 10.1.24.0/21{24,28},
                10.139.6.0/23{24,28},
#               10.138.27.0/24{24,28},
                10.139.16.0/20{24,28},
                10.139.36.0/22{24,28},
#               10.139.88.0/21{24,28},
                10.90.224.0/20{24,28},
                10.228.192.0/20{24,28},
                10.38.140.0/22{24,28},
#               10.35.124.0/22{24,28}
        ];

}

function match_zone2_prefix() {

        return net ~ [
                10.1.56.0/21{24,28},
                10.1.192.0/21{24,28}
        ];
}

function match_guifi_prefix() {

        return net ~ [
                10.0.0.0/8{9,28}
        ];
}

filter ebgp_in {

        krt_prefsrc = 10.1.56.193;

        if match_zone1_prefix() then accept;
        else reject;
}

filter ebgp_out {

        if match_guifi_prefix() then accept;
        else reject;

}

filter ibgp_out {

        if match_guifi_prefix() then accept;
        else reject;

}

filter ibgp_in {

        if match_guifi_prefix() then accept;
        else reject;

}

filter reject_no_zone2_prefix {             
                                            
        if match_zone2_prefix() then accept;
        else reject;                      
                                          
}

filter accept_from_peer_BCNRembrandt {
                                            
        if proto="BCNRembrandt" then accept;
        else reject;
}                                    
                                          
filter reject_from_peer_BCNLaFabra {      
                                          
        if proto="BCNLaFabra" then reject;
        else accept;

~~~

Les tres primeres funcions comproven que un determinat prefix pertany o no a una de les tres zones:

- Zona 1: corresponent a prefixes de xarxa situats en lloc geogràficament propers
- Zona 2: corresponent a prefixes continguts dins el domini BMX6 local
- Guifi: corresponent a tot Guifi.net

Si un prefix encaixa en aquestes condicions, la funció retorna un *TRUE*, si no, un *FALSE*. El filtre *ebgp_in* rebutja tots aquells prefixes que no pertanyin a la zona 1. El filtre *ebgp_out* els exporta tots sempre que pertanyin a Guifi.net. Els filtres *ibgp_in/out* permeten incloure a la taula de Bird *ebgp* tots els prefixes provinents del peer BGP intern. Per tant, la taula de Bird *ebgp* (251) contindrà tots els prefixos rebuts des de peers externs dins la zona 1 i els del peer intern, siguin quins siguin, de Guifi.net. El filtre *reject_no_zone2_prefix* s'aplica a la exportació del protocol *pipe1*. És a dir, que la taula *ebgp* no rebrà de la taula Bird *master* cap prefixe que no sigui del domini BMX6 intern. Finalment el filtre *reject_from_peer_BCNLaFabra* evitarà que la taula del kernel *ebgp* (251) contingui rutes que no hagin estat anunciades pel peer extern.

La configuració de Bird d'un node MXN és:

~~~{}
config bird 'bird'
        option use_UCI_config '1'
        option UCI_config_file '/tmp/bird4.conf'

config global 'global'
        option log_file '/tmp/bird4.log'
        option log 'all'
        option router_id '10.1.56.193'
        option debug 'off'

config table
        option name 'ebgp'

config kernel 'kernel2'
        option scan_time '10'
        option learn '1'
        option disabled '0'
        option table 'ebgp'
        option kernel_table '251'
        option import 'all'
        option export 'filter reject_from_peer_BCNLaFabra'

config bgp_template 'bgp_common'
        option import_limit_action 'warn'
        option export_limit_action 'warn'
        option export_limit '3000'
        option receive_limit '3000'
        option import_limit '3000'
        option receive_limit_action 'warn'
        option local_as '49174'
        option import 'all'
        option export 'all'
        option next_hop_self '0'

config bgp 'BCNRembrandt'
        option import_limit_action 'warn'
        option export_limit_action 'warn'
        option receive_limit_action 'warn'
        option template 'bgp_common'
        option import_limit '3000'
        option export_limit '3000'
        option receive_limit '3000'
        option import 'filter ebgp_in'
        option export 'filter ebgp_out'
        option table 'ebgp'
        option neighbor_address '172.25.63.202'
        option neighbor_as '57824'

config filter 'ebgp_default'
        option type 'bgp'
        option file_path '/etc/bird4/filters/bgp'
        option instance 'BCNRembrandt'

config device 'device1'
        option disabled '0'
        option scan_time '10'

config direct 'direct1'
        option disabled '0'
        option interface '"br-lan"'

config bgp 'BCNLaFabra'                          
        option import_limit_action 'warn'        
        option export_limit_action 'warn'        
        option receive_limit_action 'warn'       
        option template 'bgp_common'             
        option import_limit '3000'               
        option export_limit '3000'               
        option receive_limit '3000'              
        option neighbor_as '49174'               
        option import 'filter ibgp_in'           
        option export 'filter ibgp_out'
        option table 'ebgp'               
        option neighbor_address '10.228.204.129'
        option igp_table 'master'
        option next_hop_self '1'
                                                        
config kernel 'kernel1'                         
        option disabled '0'                     
        option learn '1'                        
        option scan_time '10'                   
        option import 'all'                     
        option export 'all'                     
                                                
config pipe 'pipe1'                             
        option disabled '0'                     
        option peer_table 'ebgp'                
        option export 'filter reject_no_zone2_prefix'
        option import 'filter accept_from_peer_BCNRembrandt'

config table
        option name 'master'

~~~

i per BMX6:

~~~{}
config bmx6 'general'
        option tun4Address '10.1.56.193/27'
        option tun6Address '2012:0:0:a7f9:0:0:0:1/64'

config plugin 'bmx6_config_plugin'
        option plugin 'bmx6_config.so'

config plugin 'bmx6_json_plugin'
        option plugin 'bmx6_json.so'

config plugin 'bmx6_sms_plugin'
        option plugin 'bmx6_sms.so'

config plugin 'bmx6_table_plugin'
        option plugin 'bmx6_table.so'

config syncSms
        option syncSms 'chat'

config ipVersion 'ipVersion'
        option ipVersion '6'

config dev 'mesh'
        option dev 'mesh_12'
        option linklayer '1'

config tunDev 'tmain'
        option tunDev 'tmain'
        option tun6Address '2012:0:0:a7f9:0:0:0:1/64'
        option tun4Address '10.1.56.193/27'

config tunOut 'qmp_cloud'
        option tunOut 'cloud'
        option network '10.0.0.0/8'
        option minPrefixLen '24'

config tunOut 'qmp_cloud6'
        option tunOut 'cloud6'
        option network '::/0'
        option minPrefixLen '48'

config tunOut 'qmp_community6'
        option tunOut 'community6'
        option network '::/0'
        option minPrefixLen '32'
        option maxPrefixLen '48'

config tunIn 'qmp_inet4_offer'
        option tunIn 'inet4_offer'
        option network '0.0.0.0/0'

config tunIn 'qmp_community_offer'
        option tunIn 'community_offer'
        option network '10.0.0.0/8'

config redistTable 'bgp'
        option redistTable 'bgp'
        option table '251'
        option network '10.0.0.0/8'
        option aggregatePrefixLen '24'
        option minPrefixLen '8'
        option maxPrefixLen '28'
        option all '1'
~~~

## Proves i conclusions

En el nostre banc de proves, hem mirat de simular una xarxa com la descrita. En un entorn de producció els encaminadors ISN poden arribar a exportar de l'ordre de 2500 prefixes. Per provar la viabilitat de la plataforma per nodes MXN, hem fet les següents proves:


### Prova amb llista completa de prefixos

Desactivació dels filtres de rebuig de prefixes zonals, és a dir, la taula *ebgp* contenia tots el prefixos possibles, uns 2500. BMX6 en conseqüència examina la taula 251, mira d'agregar prefixes i els anuncia dins del domini intern. El resultat  ha estat l'aturada eventual del daemon BMX6 i l'aparició d'errors del tipus:

~~~ {.syslog}
Fri Jul  1 15:38:57 2016 daemon.err bmx6[928]: INFO  redist_table_routes():  CHANGED out.items=1345 in.items=2111 opt.items=1 net_advs=1345
Fri Jul  1 15:38:57 2016 daemon.err bmx6[928]: WARN  critical system time drift detected: ++ca 11 s, 553578 us! Correcting reference!
Fri Jul  1 15:38:57 2016 daemon.err bmx6[928]: ERROR create_description_tlv_tunXin6_net_adv_msg(): NO description space left for src=fd66:66:66:ff00:20d:b9ff:fe2e:a7f8 dst=::a8a:6200
Fri Jul  1 15:38:57 2016 daemon.err bmx6[928]: ERROR create_description_tlv_tunXin6_net_adv_msg(): NO description space left for src=fd66:66:66:ff00:20d:b9ff:fe2e:a7f8 dst=::a8a:8d00
Fri Jul  1 15:38:57 2016 daemon.err bmx6[928]: WARN  muting further messages (with equal first 30 bytes) for at most 100 seconds
Fri Jul  1 15:38:57 2016 daemon.err bmx6[928]: WARN  create_description_tlv_tunXin6_net_adv(): created 153 of 1348 v4 advs due to lack of description space!!
Fri Jul  1 15:39:21 2016 daemon.err bmx6[928]: INFO  redist_table_routes():  CHANGED out.items=1344 in.items=2110 opt.items=1 net_advs=1344
Fri Jul  1 15:39:21 2016 daemon.err bmx6[928]: WARN  critical system time drift detected: ++ca 20 s, 534118 us! Correcting reference!
Fri Jul  1 15:39:21 2016 daemon.err bmx6[928]: WARN  create_description_tlv_tunXin6_net_adv(): created 153 of 1347 v4 advs due to lack of description space!!
Fri Jul  1 15:39:45 2016 daemon.err bmx6[928]: INFO  redist_table_routes():  CHANGED out.items=1343 in.items=2109 opt.items=1 net_advs=1343
Fri Jul  1 15:39:45 2016 daemon.err bmx6[928]: WARN  critical system time drift detected: ++ca 20 s, 332879 us! Correcting reference!
Fri Jul  1 15:39:45 2016 daemon.err bmx6[928]: WARN  create_description_tlv_tunXin6_net_adv(): created 153 of 1346 v4 advs due to lack of description space!!
Fri Jul  1 15:40:08 2016 daemon.err bmx6[928]: INFO  redist_table_routes():  CHANGED out.items=1343 in.items=2109 opt.items=1 net_advs=1343
Fri Jul  1 15:40:08 2016 daemon.err bmx6[928]: WARN  critical system time drift detected: ++ca 19 s, 870972 us! Correcting reference!
Fri Jul  1 15:40:08 2016 daemon.err bmx6[928]: WARN  create_description_tlv_tunXin6_net_adv(): created 153 of 1346 v4 advs due to lack of description space!!
~~~

i un consum de CPU molt alt:

~~~{}
Mem: 20848K used, 233720K free, 700K shrd, 712K buff, 8452K cached
CPU: 100% usr   0% sys   0% nic   0% idle   0% io   0% irq   0% sirq
Load average: 0.54 0.30 0.14 2/47 18928
  PID  PPID USER     STAT   VSZ %VSZ %CPU COMMAND
  928     1 root     R     1936   1% 100% /usr/sbin/bmx6 -f /etc/config/bmx6 -d
~~~

**Conclusió** La versió de BMX6 provada no és capaç d'anunciar de l'ordre de 2500 prefixos. Les possibles raons serien que s'assoleix la mida màxima del descriptor i que el procés d'agregació automàtic consumeix una quantitat enorme de recursos. Del missatge d'error

~~~{}
Fri Jul  1 15:39:45 2016 daemon.err bmx6[928]: WARN  create_description_tlv_tunXin6_net_adv(): created 153 of 1346 v4 advs due to lack of description space!!
~~~

es dedueix que la versió provada de BMX6 no admet més de 153 anuncis de prefixes en un sol descriptor.

### Prova amb llista parcial de prefixos

Enlloc d'anunciar tots el 2500 prefixos de xarxa, només anunciem per iBGP i dins el domini BMX6 una part. En concret els prefixes que es trobem més propers geogràficament. A l'anterior arxiu de filtres, a la funció *match_zone1_prefix* només permet la importació de prefixos de l'àrea del Barcelonés i les seves zones mesh. En conseqüència l'anunci iBGP i BMX6 només transfereixen els prefixos que encaixen. En el nostre cas obtenim un total de 197 prefixos anunciats per iBGP i 142 (amb agregació de rutes) per BMX6.

~~~{}
Mem: 16272K used, 238296K free, 152K shrd, 572K buff, 6320K cached
CPU:   0% usr   0% sys   0% nic  99% idle   0% io   0% irq   0% sirq
Load average: 0.01 0.01 0.00 1/42 2084
  PID  PPID USER     STAT   VSZ %VSZ %CPU COMMAND
 1721     1 root     S     1400   1%   0% /usr/sbin/bmx6 -f /etc/config/bmx6 -d
~~~

Un problema indirecte conseqüència de l'increment del número de prefixes anunciats, és que el firmware QMP, té problemes per per mostrar la llista completa dels túnels BMX6 per la interfície web de gestió. Això, passa en els nodes de tipus Nanostation M5.

**Conclusió:** Amb 197 rutes a la taula de intercanvi i 142 anuncis agregats, el BMX6 no presenta cap problema de bloqueig i consum de recursos, tal com s'esperava en no superar els 153 anuncis.
