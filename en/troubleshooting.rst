How to report an issue
======================

A well-documented ticket cuts resolution time by giving engineers the exact context they need to reproduce and isolate an issue at first glance.

Every support ticket should include the following details:

* Summarize the issue in several sentences.
* State what happened, what you expected to happen, and the exact error message or HTTP status code returned. Attach screenshots showing the issue and full error messages.
* Note the precise date, time, and time zone when the issue started, whether it is ongoing or intermittent, and when it resolved.
* Specify whether the issue impacts a single user, a specific resolver, a percentage of traffic, or all users.
* List the exact domains experiencing the problem.
* Provide a list of actions that reliably allow Whalebone engineers to reproduce the issue.
* Attach full-window screenshots, screen recordings, or console logs.

Below is a template to help you submit a valid ticket:

.. code-block:: text

    Summary
    [A detailed description of the issue.]

    Impact
    - Observed behavior: [What actually happens, including exact error messages]
    - Expected behavior: [What should happen instead]
    - Start time: YYYY-MM-DD HH:MM UTC (Ongoing / Resolved at HH:MM UTC)
    - Affected users: [e.g., 1 user / ~25% of org / All users]
    - Affected domains: [e.g., portal.clientdomain.com, api.example.com]
    - Severity: [e.g., a web page is inaccessible, a web page is not rendered correctly]

    Steps to reproduce
    1. Navigate to [URL].
    2. Perform [specific action with sample input].
    3. Observe [error/behavior].

    Additional context
    - Recent changes: [Any recent deployments or config updates]
    - Attachments: [Screenshots and logs]

You can report tickets on the `helpdesk portal <https://helpdesk.whalebone.io>`_ or by emailing support@whalebone.io.

Whalebone engineers can download logs from on-premises resolvers to investigate reported issues. However, the log download feature may become unavailable if the resolver can't connect to the cloud. In that case, Whalebone engineers may ask you to manually collect log files from an on-premises resolver and submit them via a helpdesk ticket. Below are instructions to collect logs in a few easy steps.

#. Create a text file called ``get_logs.sh`` in the user's home folder on an affected resolver.
#. The file content is `here <bash_script_>`_.
#. Make the file executable by running ``chmod 755 ~/get_logs.sh``.
#. Execute the script by running ``sudo ~/get_logs.sh``.
#. Once finished, all logs will be saved in a tar.gz file. The path to the archive will be written to the console.

.. _bash_script:

The content of the ``get_logs.sh`` script:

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