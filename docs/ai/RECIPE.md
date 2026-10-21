# Unreal RTC Sample

## Overview

Use Agora RTC inside an Unreal Engine sample for real-time audio/video communication.

Repository: [AgoraIO-Community/AgoraUnrealSample](https://github.com/AgoraIO-Community/AgoraUnrealSample)

## Prerequisites and Setup

1. Use Unreal Engine 5.1 and the compatible Agora Unreal SDK version referenced by the README.
2. Install the downloaded `AgoraPlugin` under the project's `Plugins/` directory and rebuild.
3. Select the right starting point: `main` contains UI only; the README identifies `AgoraBlog` as the completed tutorial branch. Inspect that branch when you need the implemented call logic.
4. For work on main, implement/configure RTC in the Introduction and VideoCall widgets using the compatible plugin, then configure your own App ID, channel and authentication before packaging.

## What To Check

- Check plugin loading and Blueprint compilation before a device run.
- Once call logic is present, run two clients in the same channel and verify the video call.
- Test leaving/rejoining and application close for proper teardown.

## Integration Notes

The catalog's source repository main branch is a UI starting point, not an already functioning call app. Do not report a successful RTC test until the tutorial logic and authentication have been configured.

Keep App Certificates, customer secrets and privileged token generation on a trusted backend for production. Use only your own test credentials while configuring historical demos; do not commit them. Preserve the sample's existing dependency versions and lifecycle until a separate migration is tested.

## Source References

- [README.md](../../README.md)
- [AgoraUnrealSample.uproject](../../AgoraUnrealSample.uproject)

## Validation Status

This recipe was checked against the repository's source and setup documents. The platform build and live service/device flow have not been run as part of this documentation change. Complete the checks above in an environment with the required SDKs, hardware and service access before treating it as a validated deployment.

## Implementation Prompt

```text
You are working in AgoraIO-Community/AgoraUnrealSample. Use docs/ai/RECIPE.md and its linked source files to adapt the Unreal RTC Sample reference to this project.

Start by inspecting the actual sample directory and configuration described above. Resolve its listed missing prerequisites before claiming it is runnable. Preserve the existing architecture and compatible dependency versions. Implement the recipe's feature-specific flow, permissions and resource cleanup. Use a trusted backend for privileged credentials and tokens in production.

Run the repository-specific build or launch flow, then perform each What To Check item. Report the commands run, the observed results and anything blocked by service access, hardware or incomplete sample code. Do not claim live validation from a documentation or catalog build alone.
```
