#####################
Whalebone admin guide
#####################

Whalebone is a service for security filtering of DNS traffic. It uses logic on top of own DNS resolvers. 
Such resolvers could be either cloud ones maintained directly by Whalebone, or on-premise software resolvers using cloud just for threat intelligence updates and reporting. 
For threat prevention Whalebone relies on external intelligence sources as well as on own methods.
More information about the product and company is available on the official `Whalebone website. <https://whalebone.io>`_

.. toctree::
   :maxdepth: 1
   :caption: Deployment Options

   deployment_immunity
   deployment_cloud

.. toctree::
   :maxdepth: 1
   :caption: Quickstart

   quickstart

.. toctree::
   :maxdepth: 1
   :caption: Configuration

   local_resolver
   resolvers
   resolver_changelog
   security_policies
   dns_resolution
   knot_tips_tricks
   blocking_pages
   resolver_agent
   cloud_resolver
   uninstalling

.. toctree::
   :maxdepth: 1
   :caption: Data Analysis
   
   data_analysis_overview
   data_analysis_content
   data_analysis_dns_traffic
   data_analysis_threats
   domain_resolution_analysis

.. toctree::
   :maxdepth: 1
   :caption: Alerting and Reporting

   reporting
   alerts

.. toctree::
   :maxdepth: 1
   :caption: Integrations

   api_integration
   private_feeds
   syslog_integration
   active_directory
   snmp_monitoring
   logmanager_integration

.. toctree::
   :maxdepth: 1
   :caption: Organization Settings
   
   user_management
   organization_settings
   multitenancy
   audit_logs

.. toctree::
   :maxdepth: 1
   :caption: Home Office Security
   
   hos_overview
   hos_installation
   hos_operation

.. toctree::
   :maxdepth: 1
   :caption: Identity protection
   
   idp_overview

.. toctree::
   :maxdepth: 1
   :caption: Single Sign-On (SSO)
   
   sso_overview
   sso_configuration

.. toctree::
   :maxdepth: 1
   :caption: Troubleshooting

   troubleshooting
   hos_troubleshooting
   sso_troubleshooting

.. toctree::
   :maxdepth: 1
   :caption: Step-by-Step Video Guides

   video_guides

.. toctree::
   :maxdepth: 1
   :caption: About
   
   licence_disclaimer
