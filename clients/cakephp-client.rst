CakePHP HTTP Client
===================

CakePHP 4 and later provide a native PSR-18 client, ``Cake\Http\Client``.
The full CakePHP framework (``cakephp/cakephp``) already includes the client.
For standalone use, install the HTTP component.

.. code-block:: bash

    $ composer require cakephp/http

Usage
-----

Create a client directly or pass it to a library that accepts a PSR-18 client.

.. code-block:: php

    use Cake\Http\Client;

    $client = new Client();

For configuration and request examples, see the `CakePHP HTTP client guide`_.

Discovery
---------

.. versionadded:: 1.22.0
   PHP-HTTP Discovery can find the native CakePHP client.

Projects using ``php-http/discovery`` can find the installed PSR-18 client with
``Psr18ClientDiscovery::find()``.

.. code-block:: php

    use Http\Discovery\Psr18ClientDiscovery;

    $client = Psr18ClientDiscovery::find();

If several PSR-18 clients are installed, use implementation pinning to select
the CakePHP client. See the :doc:`discovery documentation </discovery>`.

.. _CakePHP HTTP client guide: https://book.cakephp.org/5.x/core-libraries/httpclient.html
