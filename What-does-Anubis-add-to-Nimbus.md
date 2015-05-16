### What does Anubus currently add on top of Nimbus?
#### as on 15 May 2015
* Uses the Azure Service Bus Client 2.6.6
* By default all queues and topics will be created as partitioned.

### Future
The following are not promises. They are some raw intentions based on my current, possibly incorrect, knowledge of Anubus/Nimbus and Azure Service Bus.

* Add support for Express queues and topics. (especially for request response scenarios)
* Replace Anubus message pumps with event based receiving now supported by the ASB client.
* Falling back on to the Azure Service Bus client retry logic that was added where appropriate in stead of doing it purely in Anubus.
* Add support for paired namespaces.
* Add support for "delete after idle time" feature.
