Jak nahlásit problém
====================

Dobře zdokumentovaný tiket zkracuje dobu řešení, protože technikům hned na první pohled poskytne přesně ten kontext, který potřebují k reprodukci a izolaci problému.

Každý požadavek na podporu by měl obsahovat následující údaje:

* Shrňte problém v několika větách.
* Uveďte, co se stalo, co jste očekávali, že se stane, a přesné chybové hlášení nebo vrácený stavový kód HTTP. Přiložte snímky obrazovky, na kterých je problém a úplná chybová hlášení vidět.
* Uveďte přesné datum, čas a časové pásmo, kdy problém začal, zda trvá nebo se objevuje občas a kdy byl vyřešen.
* Upřesněte, zda se problém týká jednoho uživatele, konkrétního resolveru, určitého procenta provozu nebo všech uživatelů.
* Vypište přesné domény, u kterých se problém projevuje.
* Uveďte postup kroků, podle kterého mohou technici Whalebone problém spolehlivě reprodukovat.
* Přiložte snímky celého okna, záznamy obrazovky nebo logy z konzole.

Níže je šablona, která vám pomůže odeslat úplný tiket:

.. code-block:: text

    Shrnutí
    [Podrobný popis problému.]

    Dopad
    - Pozorované chování: [Co se skutečně děje, včetně přesných chybových hlášení]
    - Očekávané chování: [Co by se mělo dít místo toho]
    - Začátek: RRRR-MM-DD HH:MM (Trvá / Vyřešeno v HH:MM)
    - Dotčení uživatelé: [např. 1 uživatel / ~25 % organizace / všichni uživatelé]
    - Dotčené domény: [např. portal.clientdomain.com, api.example.com]
    - Závažnost: [např. webová stránka je nedostupná, webová stránka se nezobrazuje správně]

    Postup reprodukce
    1. Přejděte na [URL].
    2. Proveďte [konkrétní akci s ukázkovým vstupem].
    3. Sledujte [chybu/chování].

    Doplňující informace
    - Nedávné změny: [Jakákoli nedávná nasazení nebo změny konfigurace]
    - Přílohy: [Snímky obrazovky a logy]

Tikety můžete zakládat na `helpdesk portálu <https://helpdesk.whalebone.io>`_ nebo e-mailem na adrese support@whalebone.io.

Technici Whalebone mohou ke zkoumání nahlášených problémů stahovat logy z lokálních resolverů. Pokud se však resolver nemůže připojit ke cloudu, funkce stahování logů nemusí být dostupná. V takovém případě vás technici Whalebone mohou požádat, abyste soubory s logy z lokálního resolveru shromáždili ručně a poslali je prostřednictvím tiketu na helpdesku. Níže je návod, jak logy shromáždit v několika jednoduchých krocích.

#. Na dotčeném resolveru vytvořte v domovské složce uživatele textový soubor s názvem ``get_logs.sh``.
#. Obsah souboru najdete `zde <bash_script_>`_.
#. Nastavte souboru práva ke spuštění příkazem ``chmod 755 ~/get_logs.sh``.
#. Spusťte skript příkazem ``sudo ~/get_logs.sh``.
#. Po dokončení budou všechny logy uloženy v souboru tar.gz. Cesta k archivu se vypíše do konzole.

.. _bash_script:

Obsah skriptu ``get_logs.sh``:

.. code-block:: bash

    #!/bin/bash

    CONTAINERS=$(docker ps -a --format '{{.Names}}')

    TMP_LOGS_DIR="whalebone_logs_$(date +'%Y%m%d_%H%M%S')"

    mkdir $TMP_LOGS_DIR
    for CONTAINER in $CONTAINERS; do
        echo "Getting logs from $CONTAINER"
        docker logs $CONTAINER > $TMP_LOGS_DIR/$CONTAINER.log 2>&1
    done

    cp -r /var/log/whalebone $TMP_LOGS_DIR
    cp /var/log/syslog $TMP_LOGS_DIR
    dmesg > $TMP_LOGS_DIR/dmesg.log
    docker ps > $TMP_LOGS_DIR/docker_ps.log
    if [ -f /lib64/ld-linux-x86-64.so.2 ]; then
        /lib64/ld-linux-x86-64.so.2 --help > $TMP_LOGS_DIR/ld-linux-debian.log
    fi
    if [ -f /lib/ld-linux-x86-64.so.2 ]; then
        /lib/ld-linux-x86-64.so.2 --help > $TMP_LOGS_DIR/ld-linux-rhel.log
    fi

    echo "Creating an archive with log files"
    tar -czvf $TMP_LOGS_DIR.tar.gz $TMP_LOGS_DIR
    echo "Cleaning"
    rm -r $TMP_LOGS_DIR
    echo "All logs have been saved to $TMP_LOGS_DIR.tar.gz"
