.. _Private feeds:

Private feeds
=============

Private feeds umožňují používat k blokování na vašich resolverech Whalebone vlastní threat intelligence. Domény posíláte do Whalebone přes `Private feeds API <@PRIVATE_TI_FEED_URL@>`__ a vaše resolvery je blokují navíc k hrozbám, které detekuje Whalebone.

Privátní feed se používá pouze na vašich resolverech a ostatní zákazníky neovlivňuje. Ve výchozím stavu je jeho obsah přísně soukromý a nesdílí se s ostatními zákazníky ani tenanty (podrobnosti najdete v části :ref:`Private feeds a správa tenantů<Private feeds multitenancy>`). Sdílení řídíte u každé domény pomocí :ref:`úrovně TLP<Private feeds domains>`.

.. toctree::
   :hidden:

   Dokumentace Private feeds API <@PRIVATE_TI_FEED_URL@>

Proč používat Private feeds
---------------------------

:ref:`Seznamy povolených a blokovaných domén<Bezpecnostni politiky>` se upravují v administračním portálu a dohromady pojmou nejvýše 10 000 domén. Private feeds jsou určené pro větší a často se měnící seznamy:

* **Automatizace**: vaše vlastní systémy, například platforma pro threat intelligence, přidávají a odebírají domény přes API.
* **Objem**: feed pojme mnohem více domén než seznamy povolených a blokovaných. Jediný požadavek na API může obsahovat až 500 000 domén.
* **Kontext**: každá doména může mít vlastní typ hrozby, expiraci a úroveň sdílení (TLP).
* **Dohledatelnost**: každý požadavek a jeho výsledek je zaznamenán. Zkontrolovat je můžete přes API a v administračním portálu.

Pokud potřebujete ručně blokovat jen malý počet domén, použijte seznam blokovaných.

Kdo může Private feeds používat
-------------------------------

Private feeds jsou dostupné pro:

* zákazníky Immunity s více než 4 000 licencemi
* zákazníky Immunity DNS4GOV
* zákazníky Aura

Pokud do žádné z těchto skupin nepatříte, můžete o výjimku požádat svého account executive.

Funkce není ve výchozím stavu aktivní. Pro aktivaci kontaktujte `podporu Whalebone <https://www.whalebone.io/support>`__.

Jak začít
---------

#. **Kontaktujte** `podporu Whalebone <https://www.whalebone.io/support>`__ a požádejte o privátní feed. Uveďte název feedu (nebo názvy, pokud jich požadujete více), které resolvery ho mají používat a zda ho chcete :ref:`vidět v administračním portálu<Private feeds visibility>`.
#. **Whalebone feed připraví.** Podpora ho vytvoří, přiřadí vaší organizaci, nakonfiguruje vaše resolvery a zapne požadované zobrazení v administračním portálu.
#. **Obdržíte přístupové údaje**: hostitele API, access key a secret key a ID vašeho feedu. Pokud požádáte o vynucení mTLS, obdržíte také klientský certifikát.
#. **Odešlete první domény** přes API a zkontrolujte výsledek podle postupu níže.

.. important:: Klíče pro Private feeds API vydává pouze podpora Whalebone. Klíče, které si vygenerujete v nabídce **API keys** v administračním portálu, s tímto API nefungují.

.. note:: Když přidáte nový resolver, kontaktujte podporu Whalebone, aby na něm mohl být privátní feed také nakonfigurován.

Jak se Private feeds uplatňují
------------------------------

Privátní feed platí pro **celé resolvery**. Vůči feedu se kontroluje veškerý provoz na resolveru, na kterém je nastaven. Feed nelze přiřadit jednotlivé bezpečnostní politice, síti ani zařízení.

Private feeds můžete používat na:

* **lokálních resolverech**
* **cloudových resolverech s backendem vyhrazeným pro vaši organizaci**

Na sdílených cloudových resolverech nejsou Private feeds dostupné.

Seznamy povolených a blokovaných domén přiřazené bezpečnostní politice mají před privátním feedem přednost:

* Doménu na **seznamu povolených** privátní feed neblokuje. Seznam povolených použijte, pokud potřebujete výjimku pro konkrétní politiku.
* Doména na **seznamu blokovaných** zůstane blokovaná i po odebrání z privátního feedu.

Odebrání domény z feedu ji proto nemusí vždy odblokovat. Stále ji může blokovat seznam blokovaných, právní omezení, obsahová filtrace nebo threat intelligence od Whalebone. Více o prioritách filtrů najdete v části :ref:`Bezpečnostní politiky<Bezpecnostni politiky>`.

.. _Private feeds domains:

Jak spravovat domény
--------------------

Přes API můžete domény přidávat a odebírat, vypsat obsah feedu a zjistit stav požadavku. Všechny endpointy, limity, chybové kódy a příklady najdete v `dokumentaci Private feeds API <@PRIVATE_TI_FEED_URL@>`__.

U každé přidávané domény lze nastavit:

* **Typ hrozby**: ``malware``, ``phishing``, ``c&c``, ``coinminer``, ``compromised``, ``spam`` nebo ``blacklist``. Výchozí hodnota je ``blacklist`` jako obecná kategorie hrozeb.
* **Expirace**: datum a čas, kdy má být doména z feedu odebrána. Bez expirace zůstane doména ve feedu, dokud ji neodeberete.
* **TLP**: úroveň podle Traffic Light Protocol, která určuje, jak smí být doména sdílena. Výchozí hodnota je ``amber``. Domény označené ``red``, ``amber`` nebo ``amber+strict`` se používají pouze pro vaši organizaci. Domény označené ``green`` nebo ``clear`` může Whalebone využít také ke zlepšení threat intelligence pro ostatní zákazníky.

Kdy je doména blokována
~~~~~~~~~~~~~~~~~~~~~~~

Požadavky se zpracovávají na pozadí, protože jeden požadavek může obsahovat stovky tisíc domén:

#. API požadavek přijme a vrátí jeho ID.
#. Domény se ověří a uloží do feedu. Stav požadavku se poté změní na ``success``, nebo na ``partial_success``, pokud byly některé domény odmítnuty.
#. Změna se odešle na vaše resolvery. Obvykle to trvá několik sekund, při velmi vysokém objemu až několik minut.

Stav ``success`` znamená, že jsou domény uložené ve feedu. Blokovat se začnou, jakmile se změna propaguje na vaše resolvery.

.. _Private feeds visibility:

Kde najdete Private feeds v administračním portálu
--------------------------------------------------

Ve výchozím stavu nejsou Private feeds v administračním portálu viditelné. Zobrazení je konfigurovatelné a na vaši žádost ho zapne podpora Whalebone. Můžete požádat o obě možnosti, nebo jen o jednu z nich:

* **Feed a jeho obsah**: stránku **Private feeds** v nabídce **Konfigurace**, kde feed uvidíte, stáhnete jeho obsah a zkontrolujete historii požadavků.
* **Název feedu**: zobrazuje se na stránce **Hrozby** a v nástroji **Analýza domény**.

Blokování funguje stejně bez ohledu na to, zda je feed viditelný. Pokud zobrazení názvu feedu není zapnuté, blokované domény se na stránce **Hrozby** objeví s typem hrozby a skóre, ale bez názvu feedu.

Následující části popisují administrační portál se zapnutými oběma možnostmi.

Feedy a jejich obsah
~~~~~~~~~~~~~~~~~~~~

Feedy přiřazené vaší organizaci najdete v nabídce **Konfigurace** pod položkou **Private feeds**. Tlačítkem **Stáhnout** získáte aktuální obsah feedu jako soubor CSV s doménou, typem hrozby a expirací.

.. figure:: ./img/private-feeds-list.png
   :alt: Seznam privátních feedů v nabídce Konfigurace
   :align: center

   Private feeds v nabídce Konfigurace

Feed zde lze pouze prohlížet. Domény se přidávají a odebírají přes API.

Historie požadavků
~~~~~~~~~~~~~~~~~~

Po kliknutí na název feedu se zobrazí všechny požadavky, které na něj byly odeslány. Tlačítko **Detail** zobrazí domény v požadavku a stav každé z nich. Důvod, proč některá doména selhala, najdete ve stavu požadavku v API.

.. figure:: ./img/private-feeds-requests.png
   :alt: Historie požadavků privátního feedu s otevřeným detailem požadavku
   :align: center

   Historie požadavků s otevřeným detailem

Hrozby
~~~~~~

Na stránce **Hrozby** mají domény nalezené v privátním feedu ve sloupci **Kategorie hrozeb** štítek **Soukromý kanál** (v angličtině **Private feed**). Po najetí myší na štítek se zobrazí název feedu. Pokud chcete zobrazit pouze tyto události, klikněte na štítek nebo použijte stejnojmenný filtr. Název feedu obsahuje i export do CSV.

.. figure:: ./img/private-feeds-threats.png
   :alt: Štítek privátního feedu v logu hrozeb
   :align: center

   Štítek privátního feedu v logu hrozeb

Analýza domény
~~~~~~~~~~~~~~

Když doménu ověříte v nástroji **Analýza domény**, výsledek obsahuje její kategorii, skóre a název privátního feedu, ve kterém se nachází.

.. figure:: ./img/private-feeds-domain-analysis.png
   :alt: Výsledek analýzy domény s názvem privátního feedu
   :align: center

   Výsledek analýzy domény z privátního feedu

.. _Private feeds multitenancy:

Private feeds a správa tenantů
------------------------------

Se :doc:`správou tenantů (Multi-tenancy) <multitenancy>` mohou mít podřízení tenanti k privátnímu feedu vlastní přístup:

* **Přístup pro čtení**: podřízený tenant může vidět feed ve svém administračním portálu (**Konfigurace** → **Private feeds**) a stáhnout si jeho obsah. Může také vidět název feedu na stránce **Hrozby** a v nástroji **Analýza domény**. Obojí konfiguruje podpora Whalebone samostatně a ve výchozím stavu to podřízený tenant nevidí.
* **Přístup pro zápis**: podřízený tenant přidává a odebírá domény přes API. Whalebone může vydat samostatné API klíče pro každého tenanta s přístupem pro zápis.

Tato oprávnění nastavuje podpora Whalebone ručně, ve výchozím nastavení až pro 10 tenantů (výjimky můžete probrat se svým account executive). Podřízení tenanti přístup pro čtení automaticky nedědí.
