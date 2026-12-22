
.. _Integrace API:

Integrace API
-------------
.. only:: not (Immunity or Aura or DNS4GOV)

  Whalebone API jsou praktický způsob, jak číst data shromažďovaná službami Whalebone a automatizovat konfiguraci různých služeb. Dokumentace API má dvě oddělená schémata. Jedno pro získávání událostí od Whalebone a druhé pro získávání a konfiguraci nastavení.

.. only:: Immunity or Aura or DNS4GOV

  Whalebone API jsou praktický způsob, jak číst data shromažďovaná službami Whalebone a automatizovat konfiguraci různých služeb. Dokumentace API má tři oddělená schémata. Jedno pro získávání událostí od Whalebone, druhé pro získávání a konfiguraci nastavení a třetí pro správu domén ve vašem privátním deny-feedu threat intelligence.


* **Reporting API**

  Pokud chcete získávat incidenty, data DNS provozu, auditní záznamy, incidenty Identity Protection a metriky resolveru, použijte `Reporting API. <https://apidocs.whalebone.io/public/>`__

* **Policy Config API**

  Pokud chcete konfigurovat resolver, aktualizovat politiky, přidávat domény na seznamy povolených/zakázaných nebo získat nastavení, použijte `toto schéma. <https://portal.whalebone.io/api/public/v1/doc>`__

.. private-ti-feed-start

* **Private TI Feed API**

  Pokud chcete spravovat domény ve svém privátním deny-feedu threat intelligence, použijte `referenční dokumentaci Private TI Feed API. <@PRIVATE_TI_FEED_URL@>`__

  Pro Private TI Feed API vám Whalebone poskytne vše potřebné k jeho volání: hostitele API,
  access key a secret key, ID každého vašeho feedu a v případě, že je mTLS vynuceno na vaši
  žádost, také klientský certifikát. Pro jejich získání kontaktujte `podporu Whalebone <https://www.whalebone.io/support>`__.
  Tyto klíče negenerujete v portálu: níže uvedené kroky pro **API keys** platí pro ostatní dvě schémata.

.. toctree::
   :hidden:

   Private TI Feed API <@PRIVATE_TI_FEED_URL@>

.. private-ti-feed-end

Pro autentizaci k API potřebuje každý uživatel sadu klíčů **Access Key** a **Secret Key**. Tyto lze spravovat v nabídce **API keys** v rozbalovacím menu pod účtem uživatele.

Video návod krok za krokem můžete shlédnout :ref:`zde<API video>`.

   
* **Generování API klíče**

Generování API klíče lze provést kliknutím na tlačítko **Generate new key**.

.. image:: ./img/key-generation.gif
  :align: center

.. note:: Nezapomeňte si zkopírovat `Key secret`, protože jej nelze získat opětovně.


* **Deaktivace API klíče**

V případě, že se API klíč ztratí nebo bude kompromitován, jeho zrušení lze provést ve stejném menu kliknutím na ikonu červeného koše.
Každý klíč je úzce spojen s ID uživatele a neexistuje centrální správa klíčů. Aby bylo možné zneplatnit klíč, ke kterému nemáte přístup, musí příslušný uživatel klíč sám smazat, nebo musí být smazán celý uživatelský účet.

.. image:: ./img/key-revocation.gif
  :align: center