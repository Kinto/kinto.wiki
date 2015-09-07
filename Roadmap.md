This is a rough roadmap for the future of Kinto. At the end of each item, you can fin which project it's attached to, and which use-case it's serving.

Ordered by importance:

## #1 **✓**
- ~~Rename cliquetis to kinto.js `kinto.js`~~
- ~~Implicit creation of collections in personal buckets `kinto`~~
- ~~fix compatibility with kinto `kinto.js` `kinto`~~
- ~~Add default user buckets `kinto`~~

## #2 **✓**
- ~~Add service to service authentication `kinto` `kinto.py` (basic auth works)~~
- ~~Have a python client `kinto.py` `payments`~~
- ~~create a cliquet backend for sync `cliquet` `sync`~~
- ~~handle conflict/validation errors (on uniqueness for batch) `kinto.js`~~
- ~~Add pagination + batch limit on the client + server~~ `kinto` `kinto.js`

## #3
- ~~write demonstration applications (kept for firefox os) `kinto` `community`~~
- ~~improve documentation and tutorials `kinto` `cliquet` `community`~~
- Add a crypto layer in `kinto.js`
- ~~Add schema validation ``kinto``~~
- ~~Permissions on records + GET collection `cliquet` `payments`~~
- ~~Allow storing data on collections `go faster` `kinto`~~
- Notifications ``kinto`` ``sync`` ``go faster`` `browser.html`

## #4

- Document how to map from an email to a FxA id `kinto`
- Support service discovery ``kinto``
- have a unique home for the ecosystem `kinto` `community`


## Not prioritized:

- Use OAuth2 scopes for permissions `kinto`
- handle concurrency locally ``kinto.js``
- handle permissions in kinto.js ``kinto.js``

- proxy search on indexed content ``cliquet`` ``plugin?``
- kinto web admin console ``kwac``
- kinto-cli `payments`