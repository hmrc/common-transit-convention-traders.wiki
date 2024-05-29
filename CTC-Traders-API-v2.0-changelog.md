Learn about API features, enhancements, fixes, breaking changes, deprecations, and documentation changes.

## 29 May 2024
### Documentation
- Updated Time to Live (TTL) from 31 days to 60 days for all API's in [API Documentation] (https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page). 

## 11 October 2023
### Breaking change

- The priority of the 'Control Result' data group in message type 'Release for Transit' E_REL_TRA (IE029) has changed from 'D' (Dependent) to 'O' (Optional).

### Documentation
-  Added two scenarios when an LRN can be reused to section [Reuse of Local Reference Numbers](https://developer.service.hmrc.gov.uk/guides/ctc-traders-phase5-service-guide/documentation/developer-setup.html#reuse-of-local-reference-numbers) of CTC Traders API phase 5 service guide.

## 31 August 2023
### Features

- A successful response for [Send a declaration data message](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page#tag/Departures/operation/postDeclarationDataMessage) and [Send an arrival notification message](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page#tag/Arrivals/operation/postArrivalNotificationMessage) now includes a `messageId` and a URI of the response message.

## 17 August 2023
### Features

- Push notifications now include `enrollmentEORINumber` so that you can correlate them by customer. An NCTS5 `enrollmentEORINumber` is equivalent to an NCTS4 `customerId`. Push notifications for movements submitted before this change are not affected, but push notifications for any new movements submitted after this change will include `enrollmentEORINumber`.

## 8 August 2023
### Features

- When using any of the POST endpoints, if you set `Content-Type` to `application/json` and submit a JSON message with a size less than or equal to 5MB, your message will now be rejected if the size of the converted XML exceeds 5MB.

## 25 July 2023
### Features

- Push notification responses and all POST endpoint responses now separate `messageId` from `arrivalId` or `departureId` (whichever is applicable), which improves the accessibility of the responses.
- Message received push notifications now include the `messageType`.

## 28 June 2023
### Features

- You can now use CTC Traders API v2.0 to send large messages:

  - a large message is defined as up to 5MB in size - this limit will later increase to 8MB
  - the large messages capability applies only to POST endpoints
  - you can use the large messages functionality of the API to send both large and small messages, but you cannot use the small messages functionality of the API to send large messages
  - you should consider using the large messages functionality if the transit movements that you usually handle contain large consignments
  - note that rule [G0005](https://developer.service.hmrc.gov.uk/guides/ctc-traders-phase5-tis/documentation/rules-g.html#g0005) in the NCTS5 technical interface specification restricts the declaration goods item number (a master count of goods items lines) in a transit declaration to a maximum of 1,999
  - if quick response times from the NCTS matter to you or the traders you serve and if your message sizes never exceed 5MB, you should use only the small messages functionality of the API
  - if you decide to use the large messages functionality, consider making use of our [Push Pull Notifications API](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/push-pull-notifications-api/1.0) to have automatic notifications sent from the NCTS in near real time
  - to send a large message, you call the API with an empty payload - a successful response will include:
    - a URL and additional metadata that you must use when uploading your file
    - a message ID that allows you track the status of that specific message

- Push notifications now include a `notificationType` field, which is set to `SUBMISSION_NOTIFICATION` when the result of a trader submission is available, with details of the result provided in JSON.

- When using the optional query string parameters `count` and `page` with the [Get all cached arrivals](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page#tag/Arrivals/operation/getAllCachedArrivals), [Get all cached messages related to an arrival](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page#tag/Arrivals/operation/getAllCachedMessagesRelatedToArrival), [Get all cached departures](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page#tag/Departures/operation/getAllCachedDepartures), and [Get all cached messages related to a departure](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page#tag/Departures/operation/getAllCachedMessagesRelatedToDeparture) endpoints, an HTTP status code 404 (Not Found) is now returned if you specify a count or page greater than `1` that returns an empty list.

## 26 June 2023
### Features

- The [Get all cached arrivals](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page#tag/Arrivals/operation/getAllCachedArrivals), [Get all cached messages related to an arrival](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page#tag/Arrivals/operation/getAllCachedMessagesRelatedToArrival), [Get all cached departures](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page#tag/Departures/operation/getAllCachedDepartures), and [Get all cached messages related to a departure](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page#tag/Departures/operation/getAllCachedMessagesRelatedToDeparture) endpoints now includes a `totalCount` value when returning a list of filtered items, which lets you know how many pages of search results have been returned.

## 19 June 2023
### Features

- The [Get all cached arrivals](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page#tag/Arrivals/operation/getAllCachedArrivals) and [Get all cached departures](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page#tag/Departures/operation/getAllCachedDepartures) endpoints now have the optional query string parameter `localReferenceNumber`, which enables you to search for transit movements by Local Reference Number (LRN). You can also use the parameter to search for partial matches.
- The [Get all cached arrivals](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page#tag/Arrivals/operation/getAllCachedArrivals), [Get all cached messages related to an arrival](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page#tag/Arrivals/operation/getAllCachedMessagesRelatedToArrival), [Get all cached departures](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page#tag/Departures/operation/getAllCachedDepartures), and [Get all cached messages related to a departure](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page#tag/Departures/operation/getAllCachedMessagesRelatedToDeparture) endpoints now have the following optional query string parameters for filtering responses:

  - use `count` to specify the number of items per page in multi-page search results of transit movements or messages - default value is `25`
  - use `page` to specify a page number in multi-page search results of transit movements or messages
  - use `receivedUntil` to get transit movements updated before or at the specified date and time, or to get messages received before or at the specified date and time (whichever is applicable) - this is useful for preventing the addition of a new movement or message to multi-page search results while you are traversing them
- When using the optional query string parameter `updatedSince` with the [Get all cached arrivals](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page#tag/Arrivals/operation/getAllCachedArrivals) and [Get all cached departures](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page#tag/Departures/operation/getAllCachedDepartures) endpoints, an HTTP status code 200 (OK) is now returned if the specified date results in no messages being returned.
- When using the optional query string parameter `receivedSince` with the [Get all cached messages related to an arrival](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page#tag/Arrivals/operation/getAllCachedMessagesRelatedToArrival) and [Get all cached messages related to a departure](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page#tag/Departures/operation/getAllCachedMessagesRelatedToDeparture) endpoints, an HTTP status code 200 (OK) is now returned if the specified date results in an empty array of movements being returned.

## 5 June 2023
### Features

- If a ‘Declaration Data’ E_DEC_DAT (IE015) message has a previously used Local Reference Number (LRN), an HTTP status code 409 (Conflict) is now returned because an LRN must be a unique identifier for each transit declaration you send.
- The LRN of an IE015 message is now added to the metadata of [Get all cached departures](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page#tag/Departures/operation/getAllCachedDepartures) responses, which allows you to easily correlate your transit movements.
- The [Get all cached arrivals](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page#tag/Arrivals/operation/getAllCachedArrivals) and [Get all cached departures](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page#tag/Departures/operation/getAllCachedDepartures) endpoints now have the optional query string parameter `movementReferenceNumber`, which enables you to search for transit movements by Movement Reference Number (MRN). You can also use the parameter to search for partial matches.

## 26 May 2023
### Features

- Push notifications now include a `notificationType` field, which is set to `MESSAGE_RECEIVED` when a new message is received. The message body may be displayed as a string in XML format embedded in the JSON. For more information, see [CTC Traders API phase 5 service guide](https://developer.service.hmrc.gov.uk/guides/ctc-traders-phase5-service-guide/documentation/developer-setup.html#message-received-push-notifications).

## 2 May 2023
### Features

- HTTP status code 400 errors for `POST` endpoints now include a new error code called `BUSINESS_VALIDATION_ERROR` that helps you to determine why a message failed and whether you must correct it and resubmit it.

## 3 April 2023
### Features

- If the `Accept` header of a valid [Get the body of a cached message related to a departure and message ID](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page#tag/Departures/operation/getMessageBodyRelatedToDepartureAndMessageID) or [Get the body of a cached message related to an arrival and message ID](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0/oas/page#tag/Arrivals/operation/getMessageBodyRelatedToArrivalAndMessageID) message is `application/vnd.hmrc.2.0+xml`, the body field in a successful response that contains the message with the corresponding ID sent in the request will be returned in XML format.

## 16 March 2023
### Breaking change

- [XML schema files](https://github.com/hmrc/transit-movements-validator/tree/main/conf/xsd) used by the API to validate messages now include a `messageSender` parameter for the following message types:
  - IE007 Arrival Notification
  - IE013 Declaration Amendment
  - IE014 Declaration Invalidation Request
  - IE015 Declaration Data
  - IE044 Unloading Remarks
  - IE141 Information About Non-Arrived Movement
  - IE170 Presentation Notification For The Pre-Lodged Declaration

## 21 February 2023
### Features

- `GET` single message and `GET` all message endpoints now have a `status` parameter that you can use to check the status of a message.

## 13 February 2023
### Features

- [CTC Traders API v2.0](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0) now uses:

  - the [OpenAPI Specification](https://swagger.io/specification/v3/) (OAS), which is an industry standard for documenting REST APIs that provides a better developer experience
  - a three-panel, responsive layout for displaying API reference content that you can also use to download the API definition as a YAML file

## 26 January 2023
### Features

- [CTC Traders API v2.0](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0) now uses our [Push Pull Notifications API](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/push-pull-notifications-api/1.0) to ensure that you receive arrival and departure messages as soon as they are sent by the NCTS:

  - successful responses for the [Send a declaration data message](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0#Send%20a%20declaration%20data%20message) and [Send an arrival notification message](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0#Send%20an%20arrival%20notification%20message) endpoints now include an optional box identifier (`boxId`).
  - if a box identifier is returned in an API response, the API will deliver all notifications relating to the new movement to that box
  - multiple movements may use the same box
  - polling the Push Pull Notifications API with this box identifier will retrieve all of these notifications

## 5 January 2023
### Features

- The [Get all cached arrivals](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0#Get%20all%20cached%20arrivals) and [Get all cached departures](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0#Get%20all%20cached%20departures) endpoints now have the optional query string parameter `movementEORI`, which enables you to filter 'Arrival Notification' E_ARR_NOT (IE007) messages and 'Declaration Data' E_DEC_DAT (IE015) messages (as applicable) by the movement EORI number:

  - if a request includes a valid `movementEORI` number and uses the optional query string parameter `updatedSince`, the relevant endpoint will return only movements for your enrolment EORI number and the specified movement EORI number updated after the specified date and time
  - if a request includes a valid `movementEORI` number but does not use the optional query string parameter `updatedSince`, the relevant endpoint will return only movements for your enrolment EORI number and the specified movement EORI number
  - if a request does not include a valid `movementEORI` number but uses the optional query string parameter `updatedSince`, the relevant endpoint will return all movements for your enrolment EORI number and the relevant movement type (arrival or departure) updated after the specified date and time
  - if a request does not include a valid `movementEORI` number and does not use the optional query string parameter `updatedSince`, the relevant endpoint will return all movements for your enrolment EORI number and the relevant movement type (arrival or departure)
  - if no matching arrivals/departures are found, an HTTP status code 404 is returned

- You can now use the [Send a message related to an arrival](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0#Send%20a%20message%20related%20to%20an%20arrival) endpoint to send an ‘Unloading Remarks’ E_ULD_REM (IE044) JSON message to a customs office of destination - any messages sent are validated, stored, and attached to your movement, so you can update the status of the movement:

  - a successful response is an HTTP status code 202
  - if a JSON message is invalid, an HTTP status code 400 is returned
  - if the supplied arrival ID (in the URI) is invalid, an HTTP status code 404 is returned

## 13 December 2022
### Features

- You can now use the [Send a message related to an arrival](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0#Send%20a%20message%20related%20to%20an%20arrival) endpoint to send an ‘Unloading Remarks’ E_ULD_REM (IE044) XML message to a customs office of destination - any messages sent are validated, stored, and attached to your movement, so you can update the status of the movement:

  - a successful response is an HTTP status code 202
  - if an XML message is invalid, an HTTP status code 400 is returned
  - if the supplied arrival ID (in the URI) is invalid, an HTTP status code 404 is returned

## 28 November 2022
### Features

- The [Get a cached message related to an arrival and message ID](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0#Get%20a%20cached%20message%20related%20to%20an%20arrival%20and%20message%20ID) endpoint can now format bodies of successful responses as follows:

  - if the `Accept` header of a valid request message is `application/vnd.hmrc.2.0+json`, the body field that contains the message with the corresponding ID sent in the request will be returned in JSON format
  - if the `Accept` header of a valid request message is `application/vnd.hmrc.2.0+json-xml`, the body field that contains the message with the corresponding ID sent in the request will be returned in XML format
  - if the `Accept` header of a request message is set to any other value, an HTTP status code 406 (Not Acceptable) is returned
  - the JSON schema used to validate messages are available on [GitHub](https://github.com/hmrc/transit-movements-validator/tree/main/conf/json)

- The [Get all cached arrivals](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0#Get%20all%20cached%20arrivals) and [Get all cached departures](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0#Get%20all%20cached%20departures) endpoints now have the optional query string parameter `updatedSince`, which enables you to filter for arrivals/departures (as applicable) updated after a specific date and time.

## 15 November 2022
### Features

- New endpoints for getting arrival metadata and messages:
  - [Get all cached arrivals](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0#Get%20all%20cached%20arrivals) endpoint:
    - returns arrivals by EORI number
    - lists arrival IDs by creation date
    - a successful response is an HTTP status code 200
  - [Get a cached arrival for an arrival ID](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0#Get%20a%20cached%20arrival%20for%20an%20arrival%20ID) endpoint:
    - a successful response is an HTTP status code 200
    - if the supplied arrival ID has been deleted, an HTTP status code 404 is returned
  - [Get all cached messages related to an arrival](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0#Get%20all%20cached%20messages%20related%20to%20an%20arrival) endpoint:
    - lists message metadata for the requested arrival in reverse chronological order (latest message first)
    - a successful response is an HTTP status code 200
    - if the supplied arrival ID has been deleted or does not exist, an HTTP status code 404 is returned
  - [Get a cached message related to an arrival and message ID](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0#Get%20a%20cached%20message%20related%20to%20an%20arrival%20and%20message%20ID) endpoint:
    - a successful response is an HTTP status code 200
    - if the supplied arrival ID has been deleted or if the supplied message ID does not exist, an HTTP status code 404 is returned

## 7 November 2022
### Features

- The [Get a cached message related to a departure and message ID](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0#Get%20a%20cached%20message%20related%20to%20a%20departure%20and%20message%20ID) endpoint can now format bodies of successful responses as follows:
  - if the `Accept` header of a valid request message is `application/vnd.hmrc.2.0+json`, the body field that contains the message with the corresponding ID sent in the request will be returned in JSON format
  - if the `Accept` header of a valid request message is `application/vnd.hmrc.2.0+json-xml`, the body field that contains the message with the corresponding ID sent in the request will be returned in XML format
  - if the `Accept` header of a request message is set to any other value, an HTTP status code 406 (Not Acceptable) is returned
  - the JSON schema used to validate messages are available on [GitHub](https://github.com/hmrc/transit-movements-validator/tree/main/conf/json)

## 26 October 2022
### Features

- You can now use the [Send an arrival notification message](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0#Send%20an%20arrival%20notification%20message) endpoint to send an ‘Arrival Notification’ E_ARR_NOT (IE007) JSON message to notify a customs office of destination that a movement has arrived:
  - a successful response is an HTTP status code 202
  - if a JSON message is invalid, an HTTP status code 400 is returned

## 24 October 2022
### Features

- You can now use the [Send an arrival notification message](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0#Send%20an%20arrival%20notification%20message) endpoint to send an 'Arrival Notification' E_ARR_NOT (IE007) XML message to notify a customs office of destination that a movement has arrived:
  - a successful response is an HTTP status code 202
  - if an XML message is invalid, an HTTP status code 400 is returned
- Any JSON messages that you send to the API are now validated, stored, converted to XML, and attached to your movement, so you can update the status of the movement:
  - a successful response is an HTTP status code 202
  - if a JSON message is invalid, an HTTP status code 400 is returned
  - if the supplied departure ID (in the URI) is invalid, an HTTP status code 404 is returned

## 5 October 2022
### Features

- Any XML messages that you send to the API are now validated, stored, and attached to your movement, so you can update the status of the movement:
  - a successful response is an HTTP status code 202
  - if an XML message is invalid, an HTTP status code 400 is returned
  - if the supplied departure ID (in the URI) is invalid, an HTTP status code 404 is returned

## 29 September 2022
### Features

- The existing `GET` endpoints now return more data. Depending on the context, the information returned includes the following:
  - departure ID
  - updated date
  - created timestamp
  - latest message type and description
  - enrolment EORI
  - movement EORI
  - Movement Reference Number (MRN)

## 25 August 2022
### Features

- New endpoints for getting departure metadata and messages:
  - [Get a cached message related to a departure and message ID](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0#Get%20a%20cached%20message%20related%20to%20a%20departure%20and%20message%20ID)
  - [Get all cached messages related to a departure](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0#Get%20all%20cached%20messages%20related%20to%20a%20departure)
  - [Get a cached departure for a departure ID](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0#Get%20a%20cached%20departure%20for%20a%20departure%20ID)
- The [Get all cached departures](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0#Get%20all%20cached%20departures) endpoint now returns departure movements by EORI number.
- The format of the response JSON for the [Send a declaration data message](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0#Send%20a%20declaration%20data%20message) endpoint has been updated.

## 20 July 2022
### Features

- The [Send a declaration data message](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0#Send%20a%20declaration%20data%20message) endpoint now accepts messages in JSON format as well as XML format.
- The JSON schema used by the API to validate messages are available on [GitHub](https://github.com/hmrc/transit-movements-validator/tree/main/conf/json).
- The XML schema used by the API to validate messages are now available on [GitHub](https://github.com/hmrc/transit-movements-validator/tree/main/conf/xsd):
  - links to individual XSD files are available from the [NCTS phase 5 Technical Interface Specification](https://developer.service.hmrc.gov.uk/guides/ctc-traders-phase5-tis)
  - currently, the IE015 message is the only one that can be tested by using the [Send a declaration data message](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0#Send%20a%20declaration%20data%20message) endpoint
  - other messages will be supported later as the service develops, so these XSDs may be subject to change and iterated in the future

## 16 May 2022
### Features

- [CTC Traders API v2.0](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0) (Beta) is now available for testing:
  - it will replace v1.0 of the API and supports only NCTS phase 5
- You can use the [Send a declaration data message](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders/2.0#Send%20a%20declaration%20data%20message) endpoint to create a phase 5 movement:
  - use of this endpoint is limited to users with CTC EORI enrolment
  - declaration data payloads are validated:
    - this validation is structural in that it validates injected XML against the XSD schema - business rules are not checked at this point
- Code to build an example application is available on [GitHub](https://github.com/hmrc/ctc-traders-example-java-client):
  - it demonstrates how to generate authentication access tokens and submit a simple declaration

