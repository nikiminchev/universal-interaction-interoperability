# Acceptance test register

All tests are proposed. T001 is user-reported; independent reproduction and all other tests remain pending. Use synthetic data and authorized test environments.

| ID | Scenario | Acceptance criterion |
|---|---|---|
| UII-T001 | Ctrl+. opens emoji picker and Dot in Fedora/XFCE/Firefox/ChatGPT | Preserve emoji picker while disabling or reassigning Dot shortcut; verify no unintended action. |
| UII-T002 | Reduced visual ability | Scale text and interface, adjust contrast and spacing, use screen reader or alternative representation without loss of functionality. |
| UII-T003 | Reduced hearing ability | Provide equivalent captions, transcripts and visual or tactile notifications. |
| UII-T004 | Autocorrection interference | Configure or disable correction; preserve original nonsecret input and undo changes; protect technical and multilingual text. |
| UII-T005 | Accessible password management | Authenticate with accessible secure autofill or paste without mandatory visual transcription or secret disclosure. |
| UII-T006 | Unintended Space instead of Shift or Ctrl | Distinguish input sources where possible; provide alternative controls, recovery and protection from accidental irreversible actions. |
| UII-T007 | Two or three interacting errors in one word | Test substitutions, omissions, insertions, spaces, modifier/layout errors and autocorrection combinations; clarify ambiguity; never silently alter secrets or commands. |
| UII-T008 | Authenticate on another trusted device | Accessible explicit approval bound to the legitimate service and session; reject replay and unauthorized approval; support revocation and recovery. |

## Coverage matrix

Linux (XFCE, Fluxbox, LXDE, LXQt, GNOME, KDE, COSMIC, Openbox, i3, Sway), Windows, macOS, BSD, Android, iOS/iPadOS, ChromeOS, HarmonyOS, TV and embedded/real-time systems; X11 and Wayland; multiple browsers, layouts and assistive technologies. RDP, VNC/RFB, SPICE, SSH, NX/X2Go, X11 forwarding, WebRTC, KVM over IP and nested sessions. Include humans, AI systems and robots; keyboard, touch, mouse, voice, gestures and sensors. Test latency, disconnection, duplication, conflicting commands and unauthorized interception. This is illustrative, not exhaustive.

Record versions, configuration, expected and actual outcomes, evidence, limitations and retest results. Use pass/fail/blocked/not tested. Never record real credentials.
