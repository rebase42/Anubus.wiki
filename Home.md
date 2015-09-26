Note: We elected to not take Anubus into production and will not invest any more into the project. Feel free to take it forward yourself.

# Anubus

Anubus is Nimbus, but just rolled forward to support the latest Azure Service Bus client.
Since the Windows Service Bus, and it's client API, is only released when Windows Server is released, it lags far behind the Azure Service Bus and client API that is released much more often.

Also see: [What does Anubis add to Nimbus](What-does-Anubis-add-to-Nimbus)

I completely understand why the Nimbus guys have chosen to support only the Azure Service Bus client that is compatible with the latest version of Windows Service Bus. They want a single developer story for developing against both Azure Service Bus and Windows Service bus (same code will run on both environments without modification).

However, this prevents Nimbus from using awesome new features that have been rolled out on Azure Service Bus.

Thus, Anubus is for those who are willing to sacrifice running on Windows Service Bus for getting at the latest features on Azure Service Bus.
For those still wanting the single development story on both environments, stick to Nimbus.

## Going forward.
The intention is to keep Anubus as closely aligned as possible to Nimbus, only bringing in changes to support new Azure Service Bus features as and when they are needed.

[Contributing and working with the Anubus repo](Contributing-and-working-with-the-Anubus-repo)

# Nimbus
Nimbus is a .NET client library to add an easy to develop against experience against the Azure Service Bus brought to you by Damian Maclennan and Andrew Harcourt.

For more information go to [The Nimbus website](http://nimbusapi.github.io/) or the [Documentation Wiki](https://github.com/NimbusAPI/Nimbus/wiki)
