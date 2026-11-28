Guzzle 8 Adapter
================

An HTTPlug adapter for the `Guzzle 8 HTTP client`_. Guzzle 8 supports PSR-18
out of the box. This adapter makes sense if you want to use the HTTPlug async
interface or to use Guzzle 8 with a library that did not upgrade to PSR-18 yet
and depends on ``php-http/client-implementation``.

Installation
------------

To install the Guzzle adapter, which will also install Guzzle itself (if it was
not yet included in your project), run:

.. code-block:: bash

    $ composer require php-http/guzzle8-adapter

Usage
-----

To create a Guzzle 8 adapter, use the ``createWithConfig()`` method. It lets you pass Guzzle configuration
to the client::

    use Http\Adapter\Guzzle8\Client as GuzzleAdapter;

    $config = [
        'timeout' => 2,
        'handler' => //...
        // ...
    ];
    $adapter = GuzzleAdapter::createWithConfig($config);

.. note::

    If you want even more control over your Guzzle object, you may give a Guzzle client as first argument to the adapter's
    constructor::

        use GuzzleHttp\Client as GuzzleClient;
        use Http\Adapter\Guzzle8\Client as GuzzleAdapter;

        $config = ['timeout' => 5];
        // ...
        $guzzle = new GuzzleClient($config);
        // ...
        $adapter = new GuzzleAdapter($guzzle);

    If you pass a Guzzle instance to the adapter, make sure to set the Guzzle option ``http_errors`` to ``false``, so
    that Guzzle does not throw exceptions on HTTP error status codes. Otherwise, this adapter will violate PSR-18.

And use it to send synchronous requests::

    use GuzzleHttp\Psr7\Request;

    $request = new Request('GET', 'http://httpbin.org');

    // Returns a Psr\Http\Message\ResponseInterface
    $response = $adapter->sendRequest($request);

Or send asynchronous ones::

    use GuzzleHttp\Psr7\Request;

    $request = new Request('GET', 'http://httpbin.org');

    // Returns a Http\Promise\Promise
    $promise = $adapter->sendAsyncRequest($request);

Exceptions
----------

The adapter converts the exceptions thrown by Guzzle into HTTPlug exceptions:

* ``GuzzleHttp\Exception\NetworkException`` (including ``ConnectException``, ``ConnectTimeoutException`` and
  ``NetworkTimeoutException``) is converted to ``Http\Client\Exception\NetworkException``.
* ``GuzzleHttp\Exception\ResponseException`` (including ``ClientException``, ``ServerException``,
  ``TooManyRedirectsException``, ``ResponseTransferException`` and ``ResponseTimeoutException``) is converted to
  ``Http\Client\Exception\HttpException``, which gives access to the response.
* Any other ``GuzzleHttp\Exception\TransferException`` (including ``RequestException`` and
  ``HandlerClosedException``) is converted to ``Http\Client\Exception\RequestException``.

.. include:: includes/further-reading-async.inc

.. _Guzzle 8 HTTP client: https://github.com/guzzle/guzzle
.. _Guzzle 8 upgrade guide: https://github.com/guzzle/guzzle/blob/8.5/UPGRADING.md
