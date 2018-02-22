*Favorites module manages user favorite places.*

See [favorites module api-doc](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.favorites.facade/-favorites-facade/index.html).

Favorites module provides simple storage for favorite place ids. This module is intended to be used with [Places module](Places). You can combine `getFavoritesPlaceIds` with `getPlacesDetailed` to fetch all users favorite places.

```kotlin
sdk.favorites.addToFavorites(place.id)
sdk.favorites.removeFromFavorites(place.id)

sdk.favorites.getFavoritesPlaceIds() // returns List<String>
```
