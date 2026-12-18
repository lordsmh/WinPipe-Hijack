⚓️ WinPipe Hijack PoC: COM Object Control Flow Attack

Author: Lordsmh Vulnerability: Named Pipe $\rightarrow$ COM Object Marshaling Flaw Attack Vector: Attacker-controlled data stream guiding victim process execution.

🚀 Purpose

This repository contains a Proof-of-Concept demonstrating how a vulnerable Windows service accepting input via a Named Pipe can be tricked into executing attacker-controlled code by leveraging a breakdown in COM object marshaling security.

This exploit achieves Arbitrary Code Execution (ACE) by injecting and controlling a ProbeStream object across the pipe boundary.

🚨 🛡️ SECURITY WARNING (CRITICAL)

🛑 USE ONLY IN LAB/TEST NETWORKS. This code is a weaponized proof. Unauthorized execution against live targets is illegal.

🛠️ Technical Breakdown

The attack chain operates in two distinct phases:

1. Establishment: The Victim service listens on a specific Named Pipe (\\.\pipe\adprinterpipe).
2. Exploitation: The Attacker connects, sends a serialized command payload, forcing the victim to accept an attacker-controlled object (ProbeStream) and passing it through the COM marshaling mechanism (CoUnmarshalInterface).

By controlling the sequence of operations, the attacker forces the victim process to execute attacker-defined logic within the victim's address space.

Components:
• Victim Mode: The target process, initializing COM and listening on the pipe.
• Attacker Mode: The attacking process, constructing the ProbeStream object and injecting it into the pipe stream.
• ProbeStream: The attacker's customized object used to control the flow (Read, Write, etc.) of the marshaling operation.

🧪 How to Test / Reproduce

The selftest mode automates the entire sequence, allowing quick verification of the exploit path.

Execution Modes:
Mode Role Action
selftest Tester Runs both processes concurrently to verify the successful hijack.
victim Target Runs the service process waiting for the Attacker connection.
attacker Attacker Drives the attack by sending the payload to the pipe.
analyze Scanner Tests a binary against known signatures in the payload.

Prerequisites:
• Python 3 environment.
• pywin32 library installed.
• Both processes must be running on a Windows machine.

Go into the code to see the specific bindings and timing windows required to transition from passive listening to active code execution.
