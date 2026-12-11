# OpenDCKit

**An open, vendor-neutral SDK for the IMS data channel**

[![LFN Project in Formation](https://img.shields.io/badge/LF_Networking-Project_in_Formation-blue)](https://lfnetworking.org)
[![License](https://img.shields.io/badge/License-Apache_2.0-green.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Website](https://img.shields.io/badge/Website-opendckit.org-orange)](https://opendckit.org)
[![Zulip](https://img.shields.io/badge/Chat-Zulip-blueviolet)](https://linuxfoundation.zulipchat.com)

OpenDCKit gives 5G New Calling applications one standard runtime on the device. It wraps the chip-level data channel and exposes it through APIs that follow GSMA TS.66 (IMS Data Channel API) and TS.71 (IMS Data Channel IDL), so an application behaves the same way on any device and any network. It also exposes open APIs for on-device AI capabilities used during a call.

OpenDCKit is a project in formation under [LF Networking](https://lfnetworking.org), a directed fund of The Linux Foundation, and is organized as OpenDCKit a Series of LF Projects, LLC.

## Mission

The mission of the project, as set out in its [Technical Charter](https://github.com/opendckit/governance/blob/main/charter/technical-charter.md), is to develop an open, vendor-neutral IMS Data Channel SDK that provides a standardized runtime environment for 5G New Calling applications, enabling end-to-end interoperability across devices and networks to accelerate the global commercial deployment of interactive calling services.

## Repositories

| Repository | Description |
|---|---|
| [`ims-dc-sdk`](https://github.com/opendckit/ims-dc-sdk) | The IMS Data Channel SDK for Android, the project's primary source repository. Originally developed and open sourced by China Telecom in collaboration with GSMA. |
| [`governance`](https://github.com/opendckit/governance) | The adopted Technical Charter, the TSC roster, TSC policies and election results. |
| [`.github`](https://github.com/opendckit/.github) | CONTRIBUTING, the code of conduct and organization-wide defaults. |
| [`opendckit.github.io`](https://github.com/opendckit/opendckit.github.io) | The source of the project website at [opendckit.org](https://opendckit.org). |

## Standards

OpenDCKit implements existing 3GPP and GSMA specifications rather than inventing new ones:

- **GSMA TS.66** : the IMS Data Channel API, the JavaScript APIs that in-call applications are written against
- **GSMA TS.71** : the IMS Data Channel IDL, the chipset interfaces the SDK integrates with
- **3GPP IMS data channel** : the underlying call and channel behaviour
- **Extended capability interfaces** : room for operators and device makers to ship their own features as separate packages, without forking the runtime

## Community

- **Website**: [opendckit.org](https://opendckit.org)
- **Zulip**: Real-time discussion on the [LF Zulip](https://linuxfoundation.zulipchat.com) in `#lfn-opendckit-discussion`, `#lfn-opendckit-support` and `#lfn-opendckit-tsc`. Sign in with your LF ID through single sign-on.
- **Mailing list**: TBA
- **Wiki**: [OpenDCKit Confluence space](https://lf-networking.atlassian.net/wiki/spaces/OpenDCKit/overview), which carries meeting agendas and minutes
- **Meetings**: The TSC meets weekly on Mondays at 15:00 UTC (07:00 PT, 23:00 Beijing) and the meeting is open to the public. Join from the [Community Meeting Calendar](https://zoom-lfx.platform.linuxfoundation.org/meetings/opendckit?view=week), which also carries recordings and transcripts. To request a new meeting, email [support@lfnetworking.org](mailto:support@lfnetworking.org) with the meeting name, its committee, working group or SIG (if any), the cadence, and the time, including the time zone (UTC, PT, etc.)
- **Support**: For questions about governance, community operations, mailing lists or wiki access, contact LF Networking staff at [support@lfnetworking.org](mailto:support@lfnetworking.org)

## Governance

OpenDCKit is governed by its community under the [OpenDCKit Technical Charter](https://github.com/opendckit/governance/blob/main/charter/technical-charter.md), adopted on December 10, 2026. The **Technical Steering Committee (TSC)** is the technical governing body and is responsible for all technical oversight of the project.

The current roster and chair are in [TSC.md](https://github.com/opendckit/governance/blob/main/TSC.md) in the governance repository, and [CONTRIBUTING](https://github.com/opendckit/.github/blob/main/CONTRIBUTING) explains how TSC and Maintainer membership is determined. Seats are filled by a vote of the Maintainers at election time. Each repository lists its maintainers in its MAINTAINERS.md file.

Linux Foundation staff administer elections as a neutral party and hold no seat on the TSC. The TSC is separate from the LF Networking Governing Board, which handles budget, marketing and other non-technical matters.

## Contributing

Contributions are welcome under the Apache 2.0 license, and you do not need to be a member of anything to take part. See [CONTRIBUTING](https://github.com/opendckit/.github/blob/main/CONTRIBUTING) for the roles in the project, the contribution process, and the Developer Certificate of Origin sign-off required on every commit. The best way to get started is to join the Zulip channels, then pick up an open issue in [ims-dc-sdk](https://github.com/opendckit/ims-dc-sdk).

## Code of Conduct

OpenDCKit is a project of LF Projects, LLC. Everyone taking part is expected to follow the [LF Projects Code of Conduct](https://lfprojects.org/policies/code-of-conduct/), which applies in every OpenDCKit repository, meeting, mailing list and chat channel. Raise a concern with the TSC chair, or with [conduct@lfprojects.org](mailto:conduct@lfprojects.org) if you would rather take it outside the project.

## Reporting a Security Issue

Do not open a public issue for a suspected vulnerability. See the reporting section of [CONTRIBUTING](https://github.com/opendckit/.github/blob/main/CONTRIBUTING) for where to send it and what to expect.

## License

Code is licensed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0) and documentation under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Links

- [OpenDCKit Website](https://opendckit.org)
- [LF Networking](https://lfnetworking.org)
- [LFN Technical Advisory Council](https://lf-networking.atlassian.net/wiki/spaces/LN/pages/15633036/TAC+Technical+Advisory+Council)
- [LFN Charter](https://lfnetworking.org/wp-content/uploads/sites/7/2022/04/LF-Networking-Fund-Charter-updated-2020-04-29.pdf)
- [Contact](mailto:support@lfnetworking.org)
