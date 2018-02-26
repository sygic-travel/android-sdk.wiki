*Places module provides an interface for searching places, fetching lists & details of places, fetching places' media.*

See [places module api-doc](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.places.facade/-places-facade/index.html).

### Architecture

Places module comes with two basic DTOs: [Place](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.places.model/-place/index.html) and [DetailedPlace](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.places.model/-detailed-place/index.html). The `DetailedPlace` is a subtype of `Place` and contains a `detail` property of [Detail](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.places.model/-detail/index.html) type.

Most of APIs return the `Place` instance, which holds only place's basics. More detailed information is returned when detailed place is fetched with `getPlaceDetailed()` or `getPlacesDetailed()` methods.

## Searching and Querying

[PlacesQuery](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.places.facade/-places-query/index.html) is a query object defining filtering parameters for listing places from API.

The major filters are:

- parentIds: filter places that are children of other places (destinations); use parents' ids;
- levels: filter places of certain "size", see [available levels](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.places.model/-level/index.html);
- categories: filter places of certain purpose, see [available categories](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.places.model/-category/index.html);
- bounds / mapTiles: filter places in a specific area defined by bounding box or map tiles;
- query: filter places by full-text search;

You may also modify the result by:

- limit: limits the number of returned places; default is 10;
- mapSpread: distributes places to cover a returned area; possible value is from `0..3`; see detailed description in [API docs](http://docs.sygictravelapi.com/1.0/#endpoint-get-places-list).


```kotlin
// select top 10 sightseeing pois in London
val placesQuery = PlacesQuery()
placesQuery.levels = listOf(Level.POI)
placesQuery.categories = listOf(Category.SIGHTSEEING)
placesQuery.parentIds = listof("city:1")
placesQuery.limit = 10

sdk.placesFacade.getPlaces(placeQuery)
```

## Place Media

Detailed place contains main medium, but we also provide additional media. They may be retrieved by [getPlaceMedia()](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.places.facade/-places-facade/get-place-media.html) call.

Please note that you have to properly attribute each medium - the needed data are returned in the `Medium` entity.
