#### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')

## PosSharp\.Abstractions Namespace

| Classes | |
| :--- | :--- |
| [OposCodes](PosSharp.Abstractions.OposCodes.md 'PosSharp\.Abstractions\.OposCodes') | Legacy OPOS/UPOS constants for specific device classes |
| [UposCapabilities](PosSharp.Abstractions.UposCapabilities.md 'PosSharp\.Abstractions\.UposCapabilities') | Represents a set of frozen device capabilities for high\-performance lookup\. Used to store static device information that does not change after initialization\. |
| [UposCommandResult](PosSharp.Abstractions.UposCommandResult.md 'PosSharp\.Abstractions\.UposCommandResult') | Represents the result of a UPOS command execution\. |
| [UposCommonCodes](PosSharp.Abstractions.UposCommonCodes.md 'PosSharp\.Abstractions\.UposCommonCodes') | Provides common status codes used across multiple UPOS device categories\. |
| [UposDataEventArgs](PosSharp.Abstractions.UposDataEventArgs.md 'PosSharp\.Abstractions\.UposDataEventArgs') | Represents arguments for a DataEvent\. |
| [UposDirectIoEventArgs](PosSharp.Abstractions.UposDirectIoEventArgs.md 'PosSharp\.Abstractions\.UposDirectIoEventArgs') | Represents arguments for a DirectIOEvent\. |
| [UposErrorEventArgs](PosSharp.Abstractions.UposErrorEventArgs.md 'PosSharp\.Abstractions\.UposErrorEventArgs') | Represents arguments for an ErrorEvent\. |
| [UposEventArgs](PosSharp.Abstractions.UposEventArgs.md 'PosSharp\.Abstractions\.UposEventArgs') | Represents the base record for all UPOS event arguments\. |
| [UposException](PosSharp.Abstractions.UposException.md 'PosSharp\.Abstractions\.UposException') | Exception thrown when a UPOS operation fails with a specific result code\. |
| [UposOutputCompleteEventArgs](PosSharp.Abstractions.UposOutputCompleteEventArgs.md 'PosSharp\.Abstractions\.UposOutputCompleteEventArgs') | Represents arguments for an OutputCompleteEvent\. |
| [UposStatusUpdateEventArgs](PosSharp.Abstractions.UposStatusUpdateEventArgs.md 'PosSharp\.Abstractions\.UposStatusUpdateEventArgs') | Represents arguments for a StatusUpdateEvent\. |

| Interfaces | |
| :--- | :--- |
| [IUposDevice](PosSharp.Abstractions.IUposDevice.md 'PosSharp\.Abstractions\.IUposDevice') | Basic interface for all UPOS devices, providing common lifecycle and state management\. |
| [IUposEventSink](PosSharp.Abstractions.IUposEventSink.md 'PosSharp\.Abstractions\.IUposEventSink') | Defines an interface for a component that produces UPOS events\. |
| [IUposMediator](PosSharp.Abstractions.IUposMediator.md 'PosSharp\.Abstractions\.IUposMediator') | Defines a mediator that coordinates state, busy status, and error reporting for a UPOS device\. |

| Enums | |
| :--- | :--- |
| [ControlState](PosSharp.Abstractions.ControlState.md 'PosSharp\.Abstractions\.ControlState') | Represents the logical state of a UPOS device\. |
| [HealthCheckLevel](PosSharp.Abstractions.HealthCheckLevel.md 'PosSharp\.Abstractions\.HealthCheckLevel') | Specifies the level of health check to perform\. |
| [PowerNotify](PosSharp.Abstractions.PowerNotify.md 'PosSharp\.Abstractions\.PowerNotify') | Specifies the power notification mode\. |
| [PowerReporting](PosSharp.Abstractions.PowerReporting.md 'PosSharp\.Abstractions\.PowerReporting') | Specifies the power reporting capabilities of the device\. |
| [PowerState](PosSharp.Abstractions.PowerState.md 'PosSharp\.Abstractions\.PowerState') | Specifies the current power state of the device\. |
| [UposErrorCode](PosSharp.Abstractions.UposErrorCode.md 'PosSharp\.Abstractions\.UposErrorCode') | Represents standard UPOS result codes\. |
| [UposErrorLocus](PosSharp.Abstractions.UposErrorLocus.md 'PosSharp\.Abstractions\.UposErrorLocus') | Specifies the locus of a device error\. |
| [UposErrorResponse](PosSharp.Abstractions.UposErrorResponse.md 'PosSharp\.Abstractions\.UposErrorResponse') | Specifies the response to a device error\. |
