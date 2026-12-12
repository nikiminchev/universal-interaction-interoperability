# Acceptance test register

All tests are proposed. T001, T009 and T010 originate from user-reported observations. Independent reproduction and formal acceptance testing remain pending. Use synthetic data and authorized test environments.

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
| UII-T009 | Unintended input into independent interaction components | Input intended for one component must not activate or modify another independent component without explicit authorization. Test delayed responses, focus changes, concurrent selectors and input routing. Preserve intended input and provide recovery. |
| UII-T010 | Inaccessible error reporting during communication failures | Provide accessible textual status and error information, identify affected items and known causes, explain blocked actions, preserve drafts and successful uploads, and support targeted retry or resume where technically possible. |

## Observational evidence

### UII-T009

During a Zenodo submission, the Keywords and subjects and Languages selectors responded to the same keyword input.

The technical cause remains unknown. Network latency was reported but has not been established as the cause.

### UII-T010

During a Zenodo submission, the Publish button was disabled. A screenshot showed one red upload progress bar among green bars.

An incomplete or failed upload is suspected. The affected filename and the causal relationship with the disabled Publish button have not been independently verified.


## Coverage matrix

Linux (XFCE, Fluxbox, LXDE, LXQt, GNOME, KDE, COSMIC, Openbox, i3, Sway), Windows, macOS, BSD, Android, iOS/iPadOS, ChromeOS, HarmonyOS, TV and embedded/real-time systems; X11 and Wayland; multiple browsers, layouts and assistive technologies. RDP, VNC/RFB, SPICE, SSH, NX/X2Go, X11 forwarding, WebRTC, KVM over IP and nested sessions. Include humans, AI systems and robots; keyboard, touch, mouse, voice, gestures and sensors. Test latency, disconnection, duplication, conflicting commands and unauthorized interception. This is illustrative, not exhaustive.

Record versions, configuration, expected and actual outcomes, evidence, limitations and retest results. Use pass/fail/blocked/not tested. Never record real credentials.
