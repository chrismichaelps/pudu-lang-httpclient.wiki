<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Reference Index

Every module in `@chrismichaelps/pudu-lang-httpclient@0.1.0`, with its chapter.

| Module | Purpose | Chapter |
| --- | --- | --- |
| `PuduLangHttpClient` | Failure, Outcome, invalid, isTransient, isTimeout, isCancellation, statusOf, describe | [Requests And Responses](Requests-And-Responses) |
| `PuduLangHttpClient.Request` | Requests, verbs, Shaping, header, option, receivers | [Requests And Responses](Requests-And-Responses) |
| `PuduLangHttpClient.Response` | Responses, ensureSuccess, readers, retryAfter, Answering | [Requests And Responses](Requests-And-Responses) |
| `PuduLangHttpClient.Content` | Text, bytes, JSON and derived values, forms, multipart, streamed bodies, readers | [Requests And Responses](Requests-And-Responses) |
| `PuduLangHttpClient.Options` | Typed request options and keys | [Requests And Responses](Requests-And-Responses) |
| `PuduLangHttpClient.Client` | Clients: create, over, pooled, Configuring, send, verbs, stream, cancelPending | [Clients](Clients) |
| `PuduLangHttpClient.Client.Json` | getJson, getFromJson, deleteFromJson, postAsJson, putAsJson, patchAsJson | [Endpoints And JSON](Endpoints-And-JSON) |
| `PuduLangHttpClient.Endpoint` | Declarative endpoints with `:name` templates | [Endpoints And JSON](Endpoints-And-JSON) |
| `PuduLangHttpClient.Factory` | build, buildWith, createClient, client, typed, createHandler, rotatingHandler, statistics, dispose | [Named And Typed Clients](Named-And-Typed-Clients) |
| `PuduLangHttpClient.Factory.Builder` | defaults, named, Configuring, observers, redaction | [Named And Typed Clients](Named-And-Typed-Clients) |
| `PuduLangHttpClient.Factory.Entry` | One built pipeline and its layer order | [Handlers And Pipelines](Handlers-And-Pipelines) |
| `PuduLangHttpClient.Handler` | Send, Handler, compose, around, before, after, passThrough | [Handlers And Pipelines](Handlers-And-Pipelines) |
| `PuduLangHttpClient.Transport` | The pooled primary handler, Options and Configuring, AddressPolicy, statistics, close | [The Transport](The-Transport) |
| `PuduLangHttpClient.Cookies` | Jars, store, header, save, restore, clear | [The Transport](The-Transport) |
| `PuduLangHttpClient.Proxy` | Proxies, credentials, bypass lists | [The Transport](The-Transport) |
| `PuduLangHttpClient.Events` | Listeners and the events they hear | [Lifetimes And Events](Lifetimes-And-Events) |
| `PuduLangHttpClient.Handlers.Resilience` | handler, selecting, fromRegistry, onTransient, standard, standardHedging, transient | [Resilience](Resilience) |
| `PuduLangHttpClient.Handlers.Logging` | The logging observer | [Logging, Propagation, And Metrics](Logging-Propagation-And-Metrics) |
| `PuduLangHttpClient.Handlers.Propagation` | Header propagation | [Logging, Propagation, And Metrics](Logging-Propagation-And-Metrics) |
| `PuduLangHttpClient.Handlers.Authorization` | Basic and refreshing bearer credentials | [Logging, Propagation, And Metrics](Logging-Propagation-And-Metrics) |
| `PuduLangHttpClient.Handlers.Metrics` | Request counts and durations | [Logging, Propagation, And Metrics](Logging-Propagation-And-Metrics) |
| `PuduLangHttpClient.Stub` | A primary handler answering from rules | [Testing With Stubs](Testing-With-Stubs) |
| `PuduLangHttpClient.Transport.*` | Wire, Writer, Exchange, Pool, Connect, Hop: the transport's parts | [The Transport](The-Transport) |
| `PuduLangHttpClient.Domain.*` | Addresses, headers, chunks, dates, cookies, redirects, persistence, expiry, versions | [The Transport](The-Transport) |

Each module's signatures, rules, and design decisions are in its page under the repository's
[`wiki/src/`](https://github.com/chrismichaelps/pudu-lang-httpclient/tree/main/wiki/src) directory.
