# Musings for the Async Loader

## What we currently have (High Level)

The Async Loader in its current state allows to queue up and receive the loaded data when convenient.
This is done during runtime by a call to CAsyncLoader::LoadAsync(InPath). This will hand you back a ticket for the loading operation. This ticket will automatically update its state to either ELoadState::Fail or ELoadState::Done when the load attempt is finished. 

At this point you call CAsyncLoader::HandInTicket(InTicket, InMemoryBuffer) which will destroy and invalidate the ticket and fill the passed in memory buffer with the loaded data.

All of these calls are made through the **IAsyncLoader** interface which is provided by the **SGameContext** (passed in to update calls for States)

## What do we want?

From my current perspective it would be more desirable for the asset when loaded to automatically fill up a asset type specified when the load is called. This will require us to have different asset types such as SAudioAsset, STextureAsset and SWorldAsset. These could all be derived from a common IAsset interface. We then want these to be able to be passed in to a helper/wrapper to construct SFML types.