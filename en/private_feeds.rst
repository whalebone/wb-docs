.. _Private feeds:

Private feeds
=============

Private feeds let you use your own threat intelligence for blocking on your Whalebone resolvers. You send the domains to Whalebone through the `Private feeds API <@PRIVATE_TI_FEED_URL@>`__, and your resolvers block them in addition to the threats detected by Whalebone.

A private feed is used only on your resolvers and does not affect other customers. By default, its content is strictly private and not shared with other customers or tenants (see :ref:`Private Feeds with Multi-tenancy<Private feeds multitenancy>` for detailed information). You control sharing for each domain with its :ref:`TLP level<Private feeds domains>`.

.. toctree::
   :hidden:

   Private feeds API documentation <@PRIVATE_TI_FEED_URL@>

Why Use Private Feeds
---------------------

:ref:`Allow and deny lists<Security policies>` are edited in the Admin Portal and hold up to 10,000 domains in total. Private feeds are built for larger and frequently changing lists:

* **Automation**: your own systems, such as a threat intelligence platform, add and remove domains through the API.
* **Volume**: a feed can hold far more domains than the allow and deny lists. A single API request can carry up to 500,000 domains.
* **Context**: each domain can have its own threat type, expiration, and sharing level (TLP).
* **Traceability**: every request and its result is recorded. You can check them through the API and in the Admin Portal.

If you only need to block a small number of domains by hand, use a deny list.

Who Can Use Private Feeds
-------------------------

Private feeds are available to:

* Immunity customers with more than 4,000 licences
* Immunity DNS4GOV customers
* Aura customers

If you are not in one of these groups, you may ask your account executive for an exception.

The feature is not active by default. Contact `Whalebone support <https://www.whalebone.io/support>`__ for activation.

How to Get Started
------------------

#. **Contact** `Whalebone support <https://www.whalebone.io/support>`__ and ask for a private feed. State the name of the feed (or the names, if you request more than one), which resolvers should use it, and whether you want to :ref:`see it in the Admin Portal<Private feeds visibility>`.
#. **Whalebone prepares the feed.** Support creates it, assigns it to your organization, configures your resolvers, and turns on the visibility in the Admin Portal that you asked for.
#. **You receive the access details**: the API host, the access key and secret key, and the ID of your feed. If you ask for mTLS to be enforced, you also receive a client certificate.
#. **Send your first domains** through the API and check the result, as described below.

.. important:: The keys for the Private feeds API are issued only by Whalebone support. Keys that you generate under **API keys** in the Admin Portal do not work with this API.

.. note:: When you add a new resolver, contact Whalebone support so that the private feed can be configured on it as well.

How Private Feeds Are Applied
-----------------------------

A private feed applies to **whole resolvers**. All traffic on a resolver with the feed is checked against it. A feed cannot be assigned to a single security policy, network, or device.

You can use private feeds on:

* **Local resolvers**
* **Cloud resolvers with a backend dedicated to your organization**

Private feeds are not available on shared cloud resolvers.

Allow and deny lists assigned to a security policy take precedence over a private feed:

* A domain on an **allow list** is not blocked by the private feed. Use an allow list to make an exception for a specific policy.
* A domain on a **deny list** stays blocked even after you remove it from the private feed.

Removing a domain from the feed therefore does not always unblock it. It can still be blocked by a deny list, a regulatory restriction, content filtering, or Whalebone threat intelligence. See :ref:`Security policies<Security policies>` for more on filter priorities.

.. _Private feeds domains:

How to Manage Domains
---------------------

With the API you can add domains, remove domains, list the content of the feed, and check the status of a request. All endpoints, limits, error codes, and examples are in the `Private feeds API documentation <@PRIVATE_TI_FEED_URL@>`__.

You can set these attributes for each domain you add:

* **Threat type**: ``malware``, ``phishing``, ``c&c``, ``coinminer``, ``compromised``, ``spam``, or ``blacklist``. The default is ``blacklist`` as a general threat type category.
* **Expiration**: the date and time when the domain should be removed from the feed. Without it, the domain stays in the feed until you remove it.
* **TLP**: the Traffic Light Protocol level, which states how the domain may be shared. The default is ``amber``. Domains marked ``red``, ``amber``, or ``amber+strict`` are used only for your organization. Domains marked ``green`` or ``clear`` can also be used by Whalebone to improve its threat intelligence for other customers.

When Is a Domain Blocked
~~~~~~~~~~~~~~~~~~~~~~~~

Requests are processed in the background, because one request can contain hundreds of thousands of domains:

#. The API accepts the request and returns its ID.
#. The domains are validated and stored in the feed. The request status then changes to ``success``, or to ``partial_success`` if some domains were rejected.
#. The change is sent to your resolvers. This usually takes seconds and can take up to several minutes in case of very high volume.

The ``success`` status means that the domains are stored in the feed. Blocking starts once the change propagates to your resolvers.

.. _Private feeds visibility:

Where to See Private Feeds in the Admin Portal
----------------------------------------------

Private feeds are not visible in the Admin Portal by default. Visibility is configurable, and Whalebone support turns it on at your request. You can ask for both of these options or just one:

* **The feed and its content**: the **Private feeds** page in **Configuration**, where you can see the feed, download its content, and check the request history.
* **The name of the feed**: shown on the **Threats** page and in **Domain analysis**.

Blocking works the same whether or not the feed is visible. If the name of the feed is not turned on, blocked domains still appear on the **Threats** page with their threat type and score, but without the feed name.

The following sections describe the Admin Portal with both options turned on.

Feeds and Their Content
~~~~~~~~~~~~~~~~~~~~~~~

Go to **Configuration** and select **Private feeds** to see the feeds assigned to your organization. Click **Download** to get the current content of a feed as a CSV file with the domain, threat type, and expiration.

.. figure:: ./img/private-feeds-list.png
   :alt: List of private feeds in the Configuration menu
   :align: center

   Private feeds in the Configuration menu

The feed can only be viewed here. Domains are added and removed through the API.

Request History
~~~~~~~~~~~~~~~

Click the name of a feed to see all requests sent to it. Click **Detail** to see the domains in a request and the status of each one. For a failed domain, the reason is available in the request status in the API.

.. figure:: ./img/private-feeds-requests.png
   :alt: Request history of a private feed with an open request detail
   :align: center

   Request history with an open request detail

Threats
~~~~~~~

On the **Threats** page, domains found in a private feed have the **Private feed** label in the **Blocking reason** column. Hover over the label to see the name of the feed. To see only these events, click the label or use the **Private feed** filter. The CSV export contains the name of the feed as well.

.. figure:: ./img/private-feeds-threats.png
   :alt: Private feed label in the threat log
   :align: center

   Private feed label in the threat log

Domain Analysis
~~~~~~~~~~~~~~~

When you check a domain in **Domain analysis**, the result shows its category, score, and the name of the private feed that contains it.

.. figure:: ./img/private-feeds-domain-analysis.png
   :alt: Domain analysis result with the name of the private feed
   :align: center

   Domain analysis result for a domain in a private feed

.. _Private feeds multitenancy:

Private Feeds with Multi-tenancy
--------------------------------

With :doc:`Multi-tenancy <multitenancy>`, sub-tenants can get their own access to a private feed:

* **Read access**: the sub-tenant can see the feed in its Admin Portal (**Configuration** → **Private feeds**) and download its content. It can also see the name of the feed on the **Threats** page and in **Domain analysis**. Each of these is configured separately by Whalebone support, and neither is visible to the sub-tenant by default.
* **Write access**: the sub-tenant adds and removes domains through the API. Whalebone can issue separate API keys for each tenant with write access.

Whalebone support configures these permissions manually, for up to 10 tenants by default (exceptions can be discussed with your account executive). Sub-tenants do not inherit read access automatically.
