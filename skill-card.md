## Description: <br>
Yzl Aiot South is a device-side C SDK (C89, no malloc, no OS dependency, no stdint.h) for connecting MCUs such as STM32/GD32 to the YZL-AIoT platform (aiot.yzlkj.com) over TCP 41032, UDP 40501 or MQTT 1883. It covers login, telemetry, heartbeat, downlink set/get commands and replies, history backfill and OTA, and ships a small Python debugging tool. <br>

This skill is ready for commercial/non-commercial use. <br>

## Publisher: <br>
[yzlkj](https://clawhub.ai/user/yzlkj) <br>

### License/Terms of Use: <br>
MIT-0 <br>

## Use Case: <br>
Firmware engineers use this skill to integrate a new device into the platform, port the SDK to a 4G module or lwIP stack, and diagnose login, reporting and downlink command issues. <br>

### Deployment Geography for Use: <br>
Global <br>

## Known Risks and Mitigations: <br>
Risk: The device-side ports are plaintext with no TLS. <br>
Mitigation: Use an APN, VPN or private line, or terminate TLS at a gateway; never send credentials over the open internet. <br>
Risk: Device passwords are long-lived credentials. <br>
Mitigation: Use one password per device, keep it out of public repositories, and store it in a secure region of the firmware. <br>
Risk: Sending business frames before login returns code 4. <br>
Mitigation: Always send lgn first and wait for code 0; the SDK already refuses to send in WAIT_LOGIN. <br>

## Reference(s): <br>
- [ClawHub release page](https://clawhub.ai/yzlkj/yzl-aiot-south) <br>
- [YZL AIoT platform](https://aiot.yzlkj.com) <br>
- Contact: 089836692518 / 18689850608 <br>

## Skill Output: <br>
**Output Type(s):** [Code, Text, Shell commands, Guidance] <br>
**Output Format:** [C source/headers and Markdown with shell commands] <br>
**Output Parameters:** [1D] <br>
**Other Properties Related to Output:** [Targets C89 toolchains (Keil MDK, IAR EWARM, GCC); the bundled Python tool needs Python 3.6+.] <br>

## Skill Version(s): <br>
1.3.1 (source: server release metadata and artifact _meta.json) <br>

## Ethical Considerations: <br>
Users should evaluate whether this skill is appropriate for their environment, review any generated or modified files before relying on them, and apply their organization's safety, security, and compliance requirements before deployment. <br>
