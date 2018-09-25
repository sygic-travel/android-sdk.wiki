*Favorites module manages user's favorite places.*

See [favorites module api-doc](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.favorites.facade/-favorites-facade/index.html).

Working with favorites module requires [enabled user-data](Home).

Favorites module provides simple storage for favorite place IDs. This module is intended to be used with [Places module](Places). You can combine `getFavoritesPlaceIds` with `getPlacesDetailed` to fetch all user's favorite places.

```kotlin
sdk.favorites.addToFavorites(place.id)
sdk.favorites.removeFromFavorites(place.id)

sdk.favorites.getFavoritesPlaceIds() // returns List<String>
sdk.favorites.isPlaceFavorite(place.id) // returns Boolean
```
