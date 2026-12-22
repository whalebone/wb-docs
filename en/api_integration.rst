
.. _API Integration:

API Integrations
----------------
.. only:: not (Immunity or Aura or DNS4GOV)

  Whalebone APIs are a practical way to read the data gathered by Whalebone services and to automate the configuration of various services.
  The API documentation has two separate schemas. One for getting the events from Whalebone and one for getting and configuring the settings. 

.. private-ti-feed-start

.. only:: Immunity or Aura or DNS4GOV

  Whalebone APIs are a practical way to read the data gathered by Whalebone services and to automate the configuration of various services.
  The API documentation has three separate schemas. One for getting the events from Whalebone, one for getting and configuring the settings, and one for managing domains in your private threat intelligence deny-feed. For more information about the Private feeds API, see :ref:`Private feeds<Private feeds>`.

.. private-ti-feed-end

* **Reporting API**

  If you want to retrieve incidents, DNS traffic data, audit logs, Identity Protection incidents, and resolver metrics use the `Reporting API. <https://apidocs.whalebone.io/public/>`__

* **Policy API**

  If you want to configure the resolver, update policies, add domains to allow/deny lists or get the settings, use the `Policy API. <https://portal.whalebone.io/api/public/v1/doc>`__  

.. private-ti-feed-start

* **Private feeds API**

  If you want to manage domains in your private threat intelligence deny-feed, use the `Private feeds API documentation. <@PRIVATE_TI_FEED_URL@>`__

.. important:: The keys for the Private feeds API are issued only by Whalebone support. Keys that you generate under **API keys** in the Admin Portal do not work with this API.

.. private-ti-feed-end

In order to authenticate to the API, every user needs a set of **Access Key** and **Secret Key**. These can be managed from the option **API keys** on the dropdown menu, under the user's account.

You can watch step-by-step video guide :ref:`here<API video>`.
   
* **API Key Generation**

The generation of the API key can be achieved by clicking the **Generate new key** button.

.. image:: ./img/key-generation.gif
  :align: center

.. note:: Make sure to copy the `Key secret` as it cannot be retrieved again.

* **API Key Revocation**

In case an API key gets lost or compromised, its revocation can be achieved  by the same menu by clicking the red trash bin icon.
Every key is tightly-coupled with the user ID and there is no central key management. In order to invalidate a key that you do not have access to, the respective user needs to delete the key himself or the entire user must be deleted.

.. image:: ./img/key-revocation.gif
  :align: center