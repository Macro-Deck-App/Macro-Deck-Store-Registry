## Desktop Overlay 0.1.0-beta.4

- The desktop window now hosts WebView2 directly in a native Win32 window. It runs in its own process on the same .NET 10 host selected by Macro Deck.
- The package uses the shared .NET runtime and no longer carries the Windows Desktop runtime. WebView2 Core is a direct NuGet dependency of the plugin and is included in the Store dependency inventory.
- The preview build keeps the existing web profile, widget placement, click-through gaps, and the Retry/Close connection message.

Verified on Windows x64 with publication validation, seven .NET tests, five layout tests, and Macro Deck conformance including MDC0201. The native WebView2 test uses simulated touch to reveal the controls, activate a widget, drag and resize the group, and verify that Windows restores the input gaps after a gesture.
