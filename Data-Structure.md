# Introduction
Independent of the actual use case, there is one shared data structure called the DataEvent which is the basis for transmitting data to adsquare.

The data structure is based on [Apache Avro](https://avro.apache.org), a binary based data serialisation system providing a compact and fast data format. 

Avro relies on JSON schemas, which are shared within this open source library as well ([see avro schemas](https://github.com/adsquare/data-delivery/tree/master/lib-data-delivery/avro)). As you can generate mapping files within almost every programming language, you are not forced to use this java library for your onboarding work but can use other languages as well.

## Fields of the DataEvent data structure
As the data structure is being used for different use cases, there are most likely more properties and fields available then you are able to provide. No fields are actually mandatory but rather optional.
Please check the wiki page [DataEvent fields](https://github.com/adsquare/data-delivery/wiki/DataEvent-Fields) to dig into details and descriptions of the individual fields.

## Normalization and Validation
Of course, different combinations within this data structure do not make sense, e.g. defining an segment without specifying  any advertising ID (MAID). These events would be filtered out by the adsquare backend, anyway it does not make sense to transmit these fields to adsquare. 

In order to normalize and validate an given event, you can use the [EventUtils](https://github.com/adsquare/data-delivery/blob/master/lib-data-delivery/src/main/java/com/adsquare/delivery/io/EventUtils.java) class, which takes care of this check and returns an Optional with the normalised event (if valid) or nothing (if invalid).

```java
DataEvent event = DataEvent.newBuilder().build();
Optional<DataEvent> normalizedAndCheckedDataEvent = EventUtils.normalizeAndCheckDataEvent(event);
```

## Container Files
A DataEvent represents a singular event, such as one location occurrence. In order to transmit data to adsquare, you should not transmit single events but rather combine and pack multiple events into one [container file](http://avro.apache.org/docs/1.6.3/spec.html#Object+Container+Files). The data-delivery library provides support for writing this container file easily, see the following example.

```java
Stream<DataEvent> events = ...;
final Stream<DataEvent> normalizedStream = events
	.map(EventUtils::normalizeAndCheckDataEvent)
	.filter(Optional::isPresent)
	.map(Optional::get);
DataEventSerializer.writeToFile(normalizedStream, new File("export.avro"));
```