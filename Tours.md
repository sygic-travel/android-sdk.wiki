*Tours module provides an interface for searching tours, fetching lists of tours.*

See [tours module api-doc](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.tours.facade/-tours-facade/index.html).

SDK provides access to GetYourGuide tours and Viator tours. Both providers allow different filtering, so does the SDK. However, we unified the return type to [Tour](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.tours.model/-tour/index.html).

GetYourGuide tours may be retrieved by [getToursGetYourGuide()](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.tours.facade/-tours-facade/get-tours-get-your-guide.html) and filtered by [ToursGetYourGuideQuery](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.tours.facade/-tours-get-your-guide-query/index.html).

Viator torus may be retrieved by [getToursViator()](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.tours.facade/-tours-facade/get-tours-viator.html) and filtered by [ToursViatorQuery](http://docs.sygictravelapi.com/android-sdk/master/com.sygic.travel.sdk.tours.facade/-tours-viator-query/index.html).
