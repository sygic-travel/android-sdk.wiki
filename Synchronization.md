*Synchronization module allows server synchronization of user data.*

See [synchroniation module api-doc](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.synchronization.facades/-synchronization-facade/index.html).

Working with synchronization module requires [enabled user-data](Home).

Synchronization module fully synchronizes all user data with the server. As "user-data" we mean [trips](Trips) & [favorites](Favorites). However, you may use trips & favorites without session and synchronization.

To trigger synchronization, call `synchronize()` method. This method doesn't return any value. If there is an already-running synchronization loop, no new synchronization is triggered. Synchronization result may be obtained through events in [Events module](Events).

Optionally, you may check if there are any local unsynchronized changes by calling `hasChangesToSynchronize()`.
