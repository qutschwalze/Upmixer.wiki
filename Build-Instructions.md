## Prerequisites
*   **macOS** 10.15 or newer
*   **Xcode** 12+ (Download from App Store)
*   **CMake** (Optional, but recommended)

## Quick Start (Projucer)
1.  Clone the repository:
    `git clone https://github.com/qutschwalze/Upmixer.git`
2.  Open `CoherentUpmix.jucer` in the **Projucer**.
3.  Go to "Exporters" -> **Xcode (macOS)**.
4.  Click the Xcode icon (Save and Open in IDE).
5.  In Xcode, select the `Upmixer - All` scheme.
6.  Hit **Build (Cmd+B)**.

## Troubleshooting Builds
*   **"JUCE Module not found":** Make sure you cloned the repo correctly. If using global JUCE path, update it in Projucer settings.
*   **Signing Issues:** The project is set to "Sign to Run Locally". If Xcode complains, select your "Personal Team" in the Target settings under "Signing & Capabilities".