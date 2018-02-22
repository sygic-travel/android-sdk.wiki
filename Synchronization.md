*Synchronization module allows server synchronization of user data.*

See [synchroniation module api-doc](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.synchronization.facades/-synchronization-facade/index.html).

Working with synchronization module requires [enabled user-data](Home).

Synchronization module fully synchronize all user data with server. As "user-data" we count [trips](Trips) & [favorites](Favorites). Though, you may use trips & favorites without session and synchronization.

To trigger synchronization, call `synchronize()` method. This method doesn't return any value. If there is already running synchronization loop, no new synchronization is triggered. Synchronizaiton result may be obtained through events in [Events module](Events).

Optionaly, you may check if there are any local unsynchronized changes by calling `hasChangesToSynchronize()`.
