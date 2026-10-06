<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Worked Programs

The repository's [`examples/`](https://github.com/chrismichaelps/pudu-lang-httpclient/tree/main/examples)
directory holds complete programs, each answering 0 when it behaves as documented. Each starts its
own local server, and CI runs every one of them.

| Program | Shows |
| --- | --- |
| [`QuickStart`](https://github.com/chrismichaelps/pudu-lang-httpclient/blob/main/examples/QuickStart.pudu) | a factory, a named client, and one request |
| [`SharedClient`](https://github.com/chrismichaelps/pudu-lang-httpclient/blob/main/examples/SharedClient.pudu) | one client configured once and handed to two parts of a program |
| [`TypedClients`](https://github.com/chrismichaelps/pudu-lang-httpclient/blob/main/examples/TypedClients.pudu) | a typed client reading and writing derived JSON values |
| [`Endpoints`](https://github.com/chrismichaelps/pudu-lang-httpclient/blob/main/examples/Endpoints.pudu) | a declared endpoint filled from arguments |
| [`Handlers`](https://github.com/chrismichaelps/pudu-lang-httpclient/blob/main/examples/Handlers.pudu) | a custom handler, logging, metrics, propagation, and a request listener |
| [`Resilience`](https://github.com/chrismichaelps/pudu-lang-httpclient/blob/main/examples/Resilience.pudu) | the standard pipeline retrying a busy server |
| [`Pooling`](https://github.com/chrismichaelps/pudu-lang-httpclient/blob/main/examples/Pooling.pudu) | one kept-alive connection, a cookie jar, gzip, and pipeline events |
| [`Testing`](https://github.com/chrismichaelps/pudu-lang-httpclient/blob/main/examples/Testing.pudu) | code under test against a stub primary handler |

Run one from a checkout:

```sh
pudu install --locked
pudu run examples/QuickStart.pudu
```

The chapters' programs (`Ex01First` through `Ex11Testing`) are complete too: save one under
`src/` of a project that installed the package and run it as shown.
