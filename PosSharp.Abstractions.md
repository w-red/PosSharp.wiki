<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')

## PosSharp\.Abstractions Namespace

| Classes | |
| :--- | :--- |
| [OposCodes](PosSharp.Abstractions.OposCodes 'PosSharp\.Abstractions\.OposCodes') | Legacy OPOS/UPOS constants for specific device classes |
| [UposCapabilities](PosSharp.Abstractions.UposCapabilities 'PosSharp\.Abstractions\.UposCapabilities') | Represents a set of frozen device capabilities for high\-performance lookup\. Used to store static device information that does not change after initialization\. |
| [UposCommandResult](PosSharp.Abstractions.UposCommandResult 'PosSharp\.Abstractions\.UposCommandResult') | Represents the result of a UPOS command execution\. |
| [UposCommonCodes](PosSharp.Abstractions.UposCommonCodes 'PosSharp\.Abstractions\.UposCommonCodes') | Provides common status codes used across multiple UPOS device categories\. |
| [UposDataEventArgs](PosSharp.Abstractions.UposDataEventArgs 'PosSharp\.Abstractions\.UposDataEventArgs') | Represents arguments for a DataEvent\. |
| [UposDirectIoEventArgs](PosSharp.Abstractions.UposDirectIoEventArgs 'PosSharp\.Abstractions\.UposDirectIoEventArgs') | Represents arguments for a DirectIOEvent\. |
| [UposErrorEventArgs](PosSharp.Abstractions.UposErrorEventArgs 'PosSharp\.Abstractions\.UposErrorEventArgs') | Represents arguments for an ErrorEvent\. |
| [UposEventArgs](PosSharp.Abstractions.UposEventArgs 'PosSharp\.Abstractions\.UposEventArgs') | Represents the base record for all UPOS event arguments\. |
| [UposException](PosSharp.Abstractions.UposException 'PosSharp\.Abstractions\.UposException') | Exception thrown when a UPOS operation fails with a specific result code\. |
| [UposOutputCompleteEventArgs](PosSharp.Abstractions.UposOutputCompleteEventArgs 'PosSharp\.Abstractions\.UposOutputCompleteEventArgs') | Represents arguments for an OutputCompleteEvent\. |
| [UposStatusUpdateEventArgs](PosSharp.Abstractions.UposStatusUpdateEventArgs 'PosSharp\.Abstractions\.UposStatusUpdateEventArgs') | Represents arguments for a StatusUpdateEvent\. |

| Interfaces | |
| :--- | :--- |
| [IUposDevice](PosSharp.Abstractions.IUposDevice 'PosSharp\.Abstractions\.IUposDevice') | Basic interface for all UPOS devices, providing common lifecycle and state management\. |
| [IUposEventSink](PosSharp.Abstractions.IUposEventSink 'PosSharp\.Abstractions\.IUposEventSink') | Defines an interface for a component that produces UPOS events\. |
| [IUposMediator](PosSharp.Abstractions.IUposMediator 'PosSharp\.Abstractions\.IUposMediator') | Defines a mediator that coordinates state, busy status, and error reporting for a UPOS device\. |

| Enums | |
| :--- | :--- |
| [ControlState](PosSharp.Abstractions.ControlState 'PosSharp\.Abstractions\.ControlState') | Represents the logical state of a UPOS device\. |
| [HealthCheckLevel](PosSharp.Abstractions.HealthCheckLevel 'PosSharp\.Abstractions\.HealthCheckLevel') | Specifies the level of health check to perform\. |
| [PowerNotify](PosSharp.Abstractions.PowerNotify 'PosSharp\.Abstractions\.PowerNotify') | Specifies the power notification mode\. |
| [PowerReporting](PosSharp.Abstractions.PowerReporting 'PosSharp\.Abstractions\.PowerReporting') | Specifies the power reporting capabilities of the device\. |
| [PowerState](PosSharp.Abstractions.PowerState 'PosSharp\.Abstractions\.PowerState') | Specifies the current power state of the device\. |
| [UposErrorCode](PosSharp.Abstractions.UposErrorCode 'PosSharp\.Abstractions\.UposErrorCode') | Represents standard UPOS result codes\. |
| [UposErrorLocus](PosSharp.Abstractions.UposErrorLocus 'PosSharp\.Abstractions\.UposErrorLocus') | Specifies the locus of a device error\. |
| [UposErrorResponse](PosSharp.Abstractions.UposErrorResponse 'PosSharp\.Abstractions\.UposErrorResponse') | Specifies the response to a device error\. |
