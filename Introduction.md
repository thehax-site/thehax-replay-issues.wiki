## Introduction

The REST API allows you to add new replays. Authentication to the API is achieved through the use of two distinct keys:
1. Tenant Key
* The Tenant Key is assigned directly to the user and remains constant, unable to be modified.
* This key serves as a unique identifier for the user account.
2. API Key
* The API Key can be generated through the following process: [[here]](http://localhost:8011/apiKeys)
* It is primarily used for the purpose of signing and grouping replays.
* The name provided during the creation of this key will be associated with each replay submitted using it.

## Rules

1. The maximum size of a single replay is 5 MB.
2. One active API allows 100 replays to be uploaded in 24 hours.
3. Replays sent via API will not be displayed in the "Last replays" tab and in the user's replays. They will have a special link that is visible when editing the keys.

**Note:** Replays marked as private will not be visible to other users even with a special link!

**Note:** This means that if we send one replay every 15 minutes, we can record the room all the time.

**Warning!** If you do not enter the API-Key in the header you will be treated as a "guest". The limit of replays entered per day will be much smaller.