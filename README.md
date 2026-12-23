**GhostWindow for macOS**


Save and restore your entire desktop workspace in one click. GhostWindow captures every open window's exact position, size, stacking order, minimized state, and full-screen space—and brings it all back cleanly whenever you need it.

• Compatibility: macOS 14.0 (Sonoma) or later (Apple Silicon & Intel)

• Built With: Native Swift & SwiftUI

• Privacy: 100% Local & Offline

**Download & Verification**


• Latest Installer: Download GhostWindow.dmg (4.14 MB) from the Releases page and drag GhostWindow into your Applications folder.

• Malware Scan: View clean VirusTotal report (0/61 security vendors flagged)

• SHA-256 Checksum: ec713a9ccc5e919d91f3a85ba8851efefce942d2d1be480356184d495ae0b6f8

**What GhostWindow Does**


• Complete Workspace Capture & Restore: Records exact window coordinates, dimensions, front-to-back stacking order (z-order), minimized states, and native full-screen spaces across all connected displays.

• Smart Launch & Popup Protection: Relaunches closed apps automatically, waits for Dock launch animations to finish before positioning windows, and ignores transient alerts, dialogs, and "What's New" popups so layouts never glitch or mismatch.

• Save & Pack Away: Enable Close saved apps after saving to gracefully quit captured apps in one step—apps with unsaved changes are safely skipped and flagged rather than force-quit.

• Custom Workspace Icons: Personalize each workspace with a curated picker of 50 SF Symbols or any custom SF Symbol name, complete with live previews across your sidebar and library cards.

• Multi-Display & Drift Recovery: Remaps and clamps windows onto active displays when external monitors are disconnected, and verifies window placement with automatic drift correction.

• Menu Bar & Shortcut Control: Capture layouts instantly with ⌘⌥S or restore any workspace from the top-right menu bar—even when the main window is closed.

• Local-First Reliability: Stores all workspace data locally in ~/Library/Application Support/GhostWindow/ with atomic writes and automatic backup recovery—no accounts, servers, or internet required.

**First-Time Setup**


1. Gatekeeper Approval: Because this independent release is not notarized with a paid Apple Developer certificate, choose either option after dragging GhostWindow to Applications:
   
	• Via System Settings: Double-click GhostWindow, click Done on the security prompt, then open *<mark>System Settings > Privacy & Security > Security<mark>* and click *<mark>Open Anyway<mark>*.

	• Via Terminal: Run the following command to clear the quarantine attribute, then launch the app normally:
*<mark>xattr -cr /Applications/GhostWindow.app<mark>*

3. Accessibility Access: When prompted on launch, enable GhostWindow under *<mark>System Settings > Privacy & Security > Accessibility<mark>* so it can read and position windows across apps.

**Notes & Current Scope**


• Stacking Order: Restores front-to-back order within standard macOS app behavior; apps that manage their own window hierarchy aggressively may adjust after launch, and minimized windows are raised last.

• Full-Screen & Split View: Standard full-screen windows (Safari, Terminal, Notes, etc.) restore automatically, while system-managed macOS Split View tiles stay excluded.

• Transient Panels: Helper dialogs, sheets, and notification popups are intentionally excluded during capture to keep restoration reliable.

**Feedback & Support**


Have a feature request or run into an issue? Open a report anytime on the Issues tab.

Copyright © 2026 CodeSpark Studios. All rights reserved. Binary free for personal use.

<img width="463" height="492" alt="Screenshot 2026-12-23 at 12 12 20 PM" src="https://github.com/user-attachments/assets/37e241c7-c4dc-421b-80cc-c64aabc5da6f" />
<img width="894" height="443" alt="Screenshot 2026-12-23 at 12 10 51 PM" src="https://github.com/user-attachments/assets/1b708b18-3034-4143-b59a-4f17644623f2" />



