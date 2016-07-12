# Quotas

Goal: Have a way to impose quotas for users. This is linked to https://github.com/Kinto/kinto/issues/173.

A use case is to have quotas for webextensions, the same way [Chrome has](https://developer.chrome.com/extensions/storage#property-sync).

1. **QUOTA_BYTES**: The maximum total amount (in bytes) of data that can be stored in sync storage, as measured by the JSON stringification of every value plus every key's length.
2. **QUOTA_BYTES_PER_ITEM**: The maximum size (in bytes) of each individual item in sync storage, as measured by the JSON stringification of its value plus its key length.
3. **MAX_ITEMS**: The maximum number of items that can be stored in sync storage.


## Proposition

This is taken from [@leplatrem's proposition](https://github.com/Kinto/kinto/issues/173#issuecomment-222102623)

- Add a new built-in plugin (kinto.plugins.quotas)
- Introduce a new capability with exposed quotas values
- Register a OnResourceChanged subscriber that listens to every action on the record resource
- Use an internal storage dataset to track stats ([see example](https://github.com/Kinto/kinto-attachment/blob/0.6.0/kinto_attachment/utils.py#L146-L152))
- On create, sum the bytes, on delete subtracts, on update sum the difference between old/new. (note: postgresql internal JSONB is going to be smaller but what counts is API input/output)
- On create/update, check if the body size exceeds setting size_per_item
- On every new response provide the current stats in headers (?)
- On create/update, when one condition fails, raise the appropriate http exception

A first iteration could have the quotas defined per bucket/collection in the ini file. Then in a second iteration we can imagine defining the settings in the parent collection or bucket.