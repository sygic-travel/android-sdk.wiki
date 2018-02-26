*Events module provides central place for SDK's internal events handling.*

See [events module api-doc](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.events.facades/-events-facade/index.html).

There are 4 events you may subscribe to:

- [sessionUpdateHandler](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.events.facades/-events-facade/session-update-handler.html): callback is triggered when session is created (signed in), destroyed (signed out) and refreshed (new access token);
- [tripIdUpdateHandler](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.events.facades/-events-facade/trip-id-update-handler.html): callback is triggered when trip is synchronized to server and its temporary ID is replaced by the server's one;
- [tripUpdateConflictHandler](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.events.facades/-events-facade/trip-update-conflict-handler.html): callback is triggered when there is a conflict during trip synchronization with server and server is unable to create a merge; callback has to return a [resolution](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.synchronization.model/-trip-conflict-resolution/index.html); if there is no callback defined, server's version is preferred;
- [synchronizationCompletionHandler](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.events.facades/-events-facade/synchronization-completion-handler.html): callback is called when synchronization is finished, callback will receive a synchronization result;
