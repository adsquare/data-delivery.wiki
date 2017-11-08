# Use Case 4 – Providing bid-stream data (SSP) #

As a SSP, you typically want to share data with adsquare for the following reasons:

1. Build location based profiles, which could be sold via the adsquare Audience Management Platform (AMP)
2. Enable adsquare to create a realistic reach forecast for Live! and 360° on top of your supply

## Technical Integration ##
As a SSP you deal with bid requests which contain a lot of information adsquare can not make use of it. Therefore the lib-data-delivery library contains an optimised data structure which ensures a reliable and compact way of transmitting relevant data to adsquare.

Please refer to the "example-ssp" sub project, which provides a sample implementation on how to make use of the library. The typical data-flow looks like that:

1. Filter worldwide mobile traffic to relevant countries (to be discussed with adsquare) on a daily basis
2. Split the events by country
3. Conversion of bid requests into the optimised data-structure (DataEvent)
4. Pack all events into one file (e.g. "2017-09-01_bidrequests_us.avro") by using the library
5. Make that file available via AWS S3 and share it with adsquare