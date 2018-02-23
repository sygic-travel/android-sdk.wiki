*Trips module provides interface for creating & managing user trips.*

See [trips module api-doc](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.trips.facades/-trips-facade/index.html).

Working with trips module requires [enabled user-data](Home).

### Architecture

Trips module comes with two basic DTOs: [TripInfo](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.trips.model/-trip-info/index.html) and [Trip](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.trips.model/-trip/index.html). The `Trip` is a subtype of `TripInfo` and contains a `days` property of [`List<TripDay>`](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.trips.model/-trip-day/index.html) type. TripInfo entity representens partially loaded trip and Trip entity represents fully laoded trip. A trip day is represented by a `TripDay` entity, particular places in the day itinerary are represented by a `TripDayItem` entity.

You may directly manipulate with a trip entity and its related entities. To persist the changes to the local stage call trip's facade `save()` method.

*Adding a item to the trip's first day:*

```kotlin
val trip = sdk.trips.getTrip(tripId) ?: return

trip.days[0].itinerary.add(TripDayItem(placeId))

sdk.trips.saveTrip(trip)
```

`TripDayItem` instance itself does not load place entities, only contains their IDs.

Trip entities itself do not contain Place entities, only place ids. You may easily fetch related places:

```kotlin
val trip = sdk.trips.getTrip(tripId) ?: return
val placeIds = trip.getPlaceIds()
val places = sdk.places.getPlacesDetailed(placesIds.toList())
```

## Trips' State

Trip may be soft-deleted by setting `isDeleted` property. Hard-deleting trips is done through emptying trash - calling `emptyTripTrash()` will remove all soft-deleted trips on the server and consequently in the Sdk.d
