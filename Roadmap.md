This is a rough roadmap for the future of Kinto. At the end of each item, you can find which project it is attached to, and which use-case it is serving.

Ordered by importance:

# 2015 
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

## #3 **✓**
- ~~write demonstration applications (kept for firefox os) `kinto` `community`~~
- ~~improve documentation and tutorials `kinto` `cliquet` `community`~~
- ~~Add schema validation ``kinto``~~
- ~~Permissions on records + GET collection `cliquet` `payments`~~
- ~~Allow storing data on collections `go faster` `kinto`~~
- ~~Modify collection attributes `kinto.js` `AMO`~~

## #4 **✓**

- ~~Notifications ``kinto`` ``sync`` ``go faster`` `browser.html`~~
- ~~kinto web admin console `kwac`~~
- ~~file attachments~~
- ~~formbuilder (lib)~~


# 2016

## #P1

- Transaction for incoming data `kinto.js`
- Cursor based query for IndexDB `kinto.js`
- Add a crypto layer in `kinto.js`
- Documentation / Onboarding / Persona Rails
- Have a unique home for the ecosystem `kinto` `community`
- Create collections and buckets in kinto admin
- Edit collection schema in kinto admin
- Support service discovery ``kinto`` `internship`
- Notifications documentation
- Kinto logo
- Notifications by email
- Authorship on records

## #P2

- Signing collections and integrity ``kinto.js`` ``go faster``
- Find potential hosting services
- Get in touch with communities
- Built-in main OAuth providers
- User token management for permissions delegation.
- fetchLimit for sync

## #P3

- Bridge between offline-first protocols on client side.
- API to obtain history of changes
- Synchronise existing IndexDB
- Server to server replication


## Not prioritised:

- Plug notifications on transactions
- Document how to map from an email to a FxA id `kinto` (required for perms in kinto.js)
- Handle permissions in kinto.js ``kinto.js``
- proxy search on indexed content ``cliquet`` ``plugin?``
- size quotas
- Sync over WebRTC
- File attachment in kinto admin
- Expose Kinto server capabilities (installed plugins)
- Track author of record