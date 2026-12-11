.. meta::
   :description: Reference documentation for all relation endpoints supported by the Pollen charm.

.. _reference_relation_endpoints:

Relation endpoints
==================

The Pollen charm supports the following relation endpoints.

``cos-agent``
-------------

* **Interface**: ``cos_agent``
* **Supported charms**: `grafana-agent <https://charmhub.io/grafana-agent>`_,
  `opentelemetry-collector <https://charmhub.io/opentelemetry-collector>`_

The ``cos-agent`` relation provides the charm's metrics, alert rules and Grafana
dashboards to the Canonical Observability Stack (COS) through a subordinate
observability agent. Pollen exposes its metrics on port ``2112`` at the
``/metrics`` path.

See :doc:`Integrate with COS </how-to/relate-to-cos>` for a full walkthrough.

Example ``cos-agent`` integrate command:

.. code-block:: bash

   juju integrate pollen grafana-agent:cos-agent

``haproxy_route``
-----------------

* **Interface**: ``haproxy-route``
* **Supported charms**: `haproxy <https://charmhub.io/haproxy>`_

The ``haproxy_route`` relation requests a route from HAProxy to the Pollen
service on port ``8080``. HAProxy runs health checks against the ``/metrics``
path on port ``2112``. This relation is limited to a single integration.

Example ``haproxy_route`` integrate command:

.. code-block:: bash

   juju integrate pollen:haproxy_route haproxy:haproxy-route

``website``
-----------

* **Interface**: ``http``
* **Supported charms**: Any charm that requires the ``http`` interface, such as a
  reverse proxy or load balancer charm.

The ``website`` relation provides the hostname and port (``8080``) of each Pollen
unit to the related application, so that it can forward HTTP traffic to Pollen.

Example ``website`` integrate command:

.. code-block:: bash

   juju integrate pollen:website <charm>:<http-endpoint>
