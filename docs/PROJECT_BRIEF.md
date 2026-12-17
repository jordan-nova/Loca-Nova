LOCA NOVA – PROJECT BRIEF

Architectural Philosophy: Universal Device Compatibility

Loca Nova is designed as a universal, modular device-control platform intended to support a wide range of compatible devices, network environments, and communication protocols.
It is designed with elderly users in mind, focusing on clarity, comfort, and effortless everyday control. 

Platform Independence: The application must not depend on a specific router, network configuration, device brand, or communication protocol. It should support different connection methods through independent, replaceable drivers and clearly defined interfaces.

Protocol-Agnostic Core: The Core must remain lightweight and protocol-agnostic. New compatible devices and communication methods should be integrated through independent drivers without requiring changes to the existing Core wherever possible. The Core may be improved when technically necessary.

* **Asynchronous Telemetry & Event Streams:** Beyond simple request-response commands (e.g., turning a lamp on/off), the Core and Communication Manager must support asynchronous, real-time event streams (Pub/Sub) so future complex devices (e.g., drones, sensors, robotics) can push continuous telemetry updates to the UI without blocking execution.
* **Per-Device Timeouts & Priority Interrupts:** Command timeouts must be configurable per device inside its declarative JSON profile rather than hardcoded globally. Additionally, the Core must support high-priority interrupt/abort commands capable of bypassing standard command queues for safety-critical stops.
* **Versioned Local Storage & Migration:** Persisted user preferences, device registries, and state files must include storage schema versioning with graceful fallback/migration to prevent crashes or data loss when upgrading to newer versions.


Functional Expectations: The application should support device discovery, connection, control, and status reporting wherever the device and its communication method permit these functions.

Architectural Scope: Universal compatibility is an architectural goal, not a claim that every device can be controlled automatically. Each device must have a compatible communication method, a suitable driver, and any required authorization.
Future-Proofing: The architecture should support future device categories and other compatible equipment by adding suitable drivers and adapters without redesigning the entire system.

Long-Term Core Stability 

The initial version of Loca Nova must establish a stable, modular, and extensible architectural foundation for future expansion.
Loca Nova must be designed as a universal device-control platform, not as an application limited to lamps, smart home devices, or home automation. Its architecture must support devices from different categories, manufacturers, and environments through one unified Core, modular device drivers, and multiple communication technologies, allowing maximum practical compatibility and future expansion.

Core Architecture: The Core must be designed from the beginning to support the addition of new compatible devices, drivers, communication protocols, and features without requiring the Core or the entire application to be rewritten.

Decoupled Functionality: Future functionality should be introduced primarily through independent drivers, extensions, and modules that use clearly defined interfaces.

Seamless Integration: Adding a new compatible device should normally require only the installation or integration of its appropriate driver, device registration, and any necessary device-specific user interface components.

Core Modifications: The Core may be modified when technically necessary for architectural improvements, security, compatibility, or critical bug fixes. However, rewriting the Core or the main application must not be the normal method of adding new devices or features.
All initial architectural decisions must take this long-term expansion goal into account.

1. Project Goal...
