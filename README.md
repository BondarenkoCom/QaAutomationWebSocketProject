# WebSocket and API integration testing

Historical C#/.NET integration testing sample for real-time communication and REST interfaces.

## What to inspect

- `ByWebSocket/` and `WebSocketPincodeTests/`: WebSocket test projects.
- `WsAdapter/` and `RestAdapter/`: communication adapters.
- `TestRestApi/`: REST API test project.
- `TestBase/`, `MessageGenerator/` and `LogSupport/`: supporting test infrastructure.
- `WindowsUi/`: Windows UI test component.

The solution illustrates how integration checks, transport adapters and supporting test logic can be organized across multiple projects.

## Status and limitations

This is a historical example, not a standalone test framework. The solution references external projects that are not included here. Building or executing it requires the original dependencies, configuration and an authorized test environment. No current passing test run is claimed.

Inspect the structure for reference; do not run the suite against live systems without permission.
