Bitcoin Core Contribution - Issue #31293
Overview
This repository contains a fix for a networking discovery issue in Bitcoin Core. When a user explicitly binds to a wildcard address (0.0.0.0 or [::]), the node was incorrectly disabling local address discovery.

The Fix
I modified src/init.cpp to ensure that wildcard bind addresses are correctly identified, setting bind_on_any to true so the node continues to discover its local IP addresses.

Technical Details
Commit Hash: 9a5d0082acadbc03cbe3fc03b437de2d502310c8

Environment: Compiled on WSL2 using CMake and Ninja.

Verification: Tested in regtest mode to confirm address discovery logs.

Files
fix-discovery-31293.patch: The full git patch for this contribution.
