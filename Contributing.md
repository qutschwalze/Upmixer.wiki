# Contributing Guide

Thank you for your interest in contributing to Upmixer! We welcome contributions from developers of all skill levels.

## How to Contribute

### 1. Reporting Bugs
If you find a bug, please open an [Issue](../../issues) and include:
*   Your OS version (e.g., macOS Sonoma 14.2).
*   Your DAW and version (e.g., Logic Pro 10.8).
*   Steps to reproduce the bug.

### 2. Submitting Code (Pull Requests)
We follow the standard GitHub "Fork & Pull" workflow:

1.  **Fork** the repository to your own GitHub account.
2.  **Clone** your fork locally:
    `git clone https://github.com/YOUR_USERNAME/Upmixer.git`
3.  **Create a Branch** for your feature or fix:
    `git checkout -b feature/improved-lfe-filter`
    *(Please use descriptive branch names like `feature/...` or `fix/...`)*
4.  **Code & Commit**:
    *   Follow the JUCE coding standards (mostly).
    *   Keep commits small and focused.
    *   Write clear commit messages (e.g., "Fix LFE gain scaling bug", not "fixed stuff").
5.  **Push** to your fork:
    `git push origin feature/improved-lfe-filter`
6.  Open a **Pull Request (PR)** on the main repository.

## Coding Standards
*   **C++ Version:** C++17.
*   **Formatting:** We use the standard JUCE indentation (4 spaces).
*   **Comments:** Please comment complex DSP math. If you change a formula, explain why.

## License
By contributing code, you agree that your contributions will be licensed under the same **GPLv3 License** as the project.