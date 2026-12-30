# AI Workspace HP — Privacy notice

**Effective December 29, 2026.** This notice applies to the AI Workspace HP 0.3.3 private Windows pilot, published by Dominic Smyrnios. It does not describe other Workspace components or future versions.

## Local information

AI Workspace HP reads this computer's name, processor and thread count, graphics adapter, memory and system drive capacity to display local hardware. These local readings are not sent in inventory requests. You can use local features without connecting to a workspace.

If you choose to create a device identity, Windows OpenSSH generates a key in your Windows user context. The private key stays on your computer and has no separate passphrase. Keep your device and Windows account secure. The app does not send the private key to a workspace owner or copy it to the clipboard. Copying an access request places your public key and device fingerprint on the clipboard; your clipboard service and any messaging service you choose may retain that information.

The app stores appearance, setup progress and an optional public connection profile locally. The profile may describe your network, remote host and device identifiers. Keep profiles private; never submit passwords or private keys through the app.

## When you connect

Only after you choose to connect, reconnect or refresh does the app send a read-only inventory request over Windows OpenSSH to the reviewed destination. The connection checks the host identity and authenticates this computer. The destination can see network and login information, including your network address and public identity. The request identifies the allowed inventory operation, protocol version, controller and target computer, device fingerprint and a unique request value.

The workspace operator controls enrollment, access records and any retention or disclosure on that workspace. Ask that operator about its specific privacy practices, retention periods, jurisdiction and how to obtain or delete records before connecting. The app displays returned device and model inventory in memory. Disconnecting or closing clears the active view; an inventory report is not a continuous connection. AI Workspace HP does not run tasks or benchmarks.

## Your controls

Review the profile before connecting. Disconnect when you finish. Forget saved profile removes the local saved profile but does not remove the device key or revoke remote permissions. Ask the workspace owner to revoke access or address requests about server-side records. Windows may remove package-local settings and identity files when you reset or uninstall an app. Separate copies, previous installations and files outside the package may remain.

This pilot has no publisher advertising or analytics feature. Microsoft Store, Windows and WebView2 may process account, updates or diagnostic information under [Microsoft's Privacy Statement](https://privacy.microsoft.com/privacystatement). This notice does not override their policies.

## Contact and requests

For questions about the app, access, correction or deletion of information, contact the publisher through the support details provided with the private Microsoft Store listing, or ask for private follow-up through the [AI Workspace HP support tracker](https://github.com/DominicSmyrnios/AI-Workspace-Privacy/issues). The tracker is public: do not include personal information, connection profiles, hostnames, private keys, logs or other confidential material. For remote workspace information, contact the workspace operator directly.

This notice is limited to the private pilot. It may be updated when the app's features or data practices change.
