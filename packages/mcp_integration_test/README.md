![MCP integration test — Integration tests, with an agent.](https://raw.githubusercontent.com/lucasnsa/mcp-integration-test/master/docs/assets/banner.png)

# mcp_integration_test

**Automate Flutter integration tests with natural language.** Describe a user flow in your own language and let any LLM that can call tools through an MCP client run it, verify the result, and export a reusable Dart integration test.

> Open the login screen, enter an invalid email, and tap “Sign in”. Verify that an email error appears and take a screenshot.

**Ideal for regression testing.** Record a flow you usually check by hand, such as signing in or completing checkout. Export it as a Dart test, commit it to your project, and rerun it locally or in CI without an LLM or MCP server.

The companion [MCP server](https://pub.dev/packages/mcp_integration_test_server) runs locally. It sends commands to Flutter's `WidgetTester` in a dedicated test build. Your production entry point stays unchanged.

## See it in action

[![Watch the 40-second demo of an agent driving a Flutter app](https://raw.githubusercontent.com/lucasnsa/mcp-integration-test/master/docs/assets/demo-preview.png)](https://github.com/user-attachments/assets/f8779147-220f-46e6-86ea-dfb46be69d0d)

[**Watch the demo (40 seconds)**](https://github.com/user-attachments/assets/f8779147-220f-46e6-86ea-dfb46be69d0d) · [Download WebM](https://raw.githubusercontent.com/lucasnsa/mcp-integration-test/master/docs/assets/demo.webm)

## What you can ask the model to do

| Task | Example prompt |
| --- | --- |
| Inspect the UI | “Which buttons are visible? Show me their widget keys.” |
| Exercise a flow | “Scroll to Settings, open it, and turn on dark mode.” |
| Check a result | “Go back to Settings and verify that dark mode is still on.” |
| Save a regression test | “Start recording, repeat the flow with the assertion, then export it as a Dart integration test.” |

## Quick start

Requires **Flutter 3.35+** and **Dart 3.9+**. Supports mobile and desktop, not Flutter web.

### 1. Add the test dependencies

In your app's `pubspec.yaml`:

```yaml
dev_dependencies:
  integration_test:
    sdk: flutter
  mcp_integration_test: ^0.3.0
```

Run `flutter pub get`, then create `integration_test/mcp_test.dart`. Replace `my_app` with the package name from your `pubspec.yaml`.

```dart
import 'package:my_app/main.dart' as app;
import 'package:mcp_integration_test/mcp_integration_test.dart';

void main() => mcpIntegrationTest(app.main);
```

Keep this code in the test entry point. The test build opens an HTTP endpoint on loopback only.

### 2. Connect your MCP client

Install the server once using the Dart SDK bundled with Flutter:

```bash
dart pub global activate mcp_integration_test_server
```

Register it with your client. For **Claude Code** or **Codex**, run the matching command:

```bash
# Claude Code
claude mcp add flutter-it -- dart pub global run mcp_integration_test_server

# Codex
codex mcp add flutter-it -- dart pub global run mcp_integration_test_server
```

For other MCP clients, choose **stdio**, set the command to `dart`, and pass `pub`, `global`, `run`, `mcp_integration_test_server` as separate arguments. Make sure the client can find `dart`, `flutter`, and, for Android, `adb` on `PATH`.

### 3. Launch your app

Run `flutter devices` to find a device ID. Open your project in the MCP client and try this prompt, replacing the placeholders:

> Launch the Flutter app in `<project-directory>` on `<device-id>` using `app_launch`. Take a screenshot, list the visible buttons, and report any Flutter errors.

Once the app is running, continue in natural language. You don't need to name individual tools for each tap or assertion.

[Client configuration](https://github.com/lucasnsa/mcp-integration-test#2-register-the-mcp-server) · [Tools and recording](https://github.com/lucasnsa/mcp-integration-test#3-use-it) · [Example app](https://github.com/lucasnsa/mcp-integration-test/tree/master/example)
