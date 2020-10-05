**Table of Contents**
<details>
<summary>Click here to expand...</summary>
<pre>
<code>
<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Google Places Detail](#google-places-detail)
	- [User Scenario](#user-scenario)
	- [Display Contents](#display-contents)
	- [API Call](#api-call)
		- [Endpoint](#endpoint)
		- [Query Parameter](#query-parameter)
		- [Fetch Trigger](#fetch-trigger)
	- [Display Restriction](#display-restriction)
	- [Interaction](#interaction)
	- [Screen Transition](#screen-transition)
	- [Reference](#reference)

<!-- /TOC -->
</code>
</pre>
</details>

# Google Places Detail
Based on this [document](https://developers.google.com/places/web-service/details?hl=ja#PlaceDetails), let me try to create a product specification about part of Google Map.

## User Scenario
* Why: xxx user
* Who: To let user to do ~
* What: As a user I can do ~

## Display Contents
|Category|Element|Status|API|Module|Sample|Strings|Description|
| --- | --- | --- | --- | --- | --- | --- | --- |
|location|location name|:o:|name|string|東京駅|-||
|location|location address|:o:|formatted_address|string|〒100-0005 東京都千代田区丸の内１丁目|-||
|geometry|longitude|:o:|location.lat|double|35.6809591|-|it should be pin by degree format based on WGS84.|
|geometry|latitude|:o:|location.lng|double|139.7673068|-|it should be pin by degree format based on WGS84.|
|reviews|user name|:o:|author_name|string|Robert Ardill|-|   |
|reviews|user thumbnail|:o:|profile_photo_url|image|https://www.google.com/maps/~ |-|When this element doesn't fit into displaying area to display,<br>[Case#1:size over] automatically shrink it until the same as displaying area after keeping aspect ratio of this element<br>[Case#2:size lack] automatically expand it until the same as displaying area after keeping aspect ratio of this element<br>[Case#3:aspect ratio diff] keep aspect ratio of this element<br>When this element doesn't have response from API, Display substituted element like no contents after keeping displaying area|
|reviews|review score|:o:|rating|integer|4|-|
|reviews|review post timing|:o:|relative_time_description|string|1ヶ月前|-|   
|reviews|review description|:o:|text|string|だいたいの電車旅の出発地点！なんでもあるな笑っ駅弁がうまい！|-|

(:o: : Display, :x: : Don't display, :large_blue_circle: :Depend on API)

## API Call
### Endpoint
|Environment|Link|
| --- | --- |
|Staging|   |
|Test-Production|   |
|Production|https://developers.google.com/places/web-service/details?hl=ja#PlaceDetailsResponses|

### Query Parameter
|Parameter||R/O|Default|Sample|
| --- | --- | --- | --- | --- |
|key|Your application's API key. This key identifies your application for purposes of quota management.|:o:|   ||
|place_id|A textual identifier that uniquely identifies a place, returned from a Place Search. For more information about place IDs.|:o:|   ||
|language|The language code, indicating in which language the results should be returned, if possible.|-|-|ja|
|region|The region code, specified as a ccTLD (country code top-level domain) two-character value.|-|-|ja|
|sessiontoken|A random string which identifies an autocomplete session for billing purposes.|   |   |
|fields|One or more fields, specifying the types of place data to return, separated by a comma.|-|-|address_component, adr_address, geometry, photo, place_id|

### Fetch Trigger
- User change the input/delete a text string.
- User pull-down in a list.
- User go back from other bottom navigation over (?) minutes.
- The application go back from background over (?) minutes.

## Display Restriction
|Element|Description|
| --- | --- |
|No contents|Display a message within a screen when there is no content which is matched to several conditions.|
|User optimization|No dependency with membership info.|

## Interaction
|#|Element|Description|
| --- | --- | --- |
|1|Scroll in a list|User can slide surfaces vertically or horizontally to move continuously though content. But header navigation need to be kept displaying.|
|2|Scrim|Tapping the scrim, then close the sheet.|

## Screen Transition
|From What Screen|What User Action|To What Screen|
| --- | --- | --- |
|[Map]|tap the pin|[Google Places Detail]|
|[Google Places Detail]|tap the scrim|[Map]|

## Reference
- API Specification:
- UI Specification:
- SDK Specification:
- Deeplink Specification:
