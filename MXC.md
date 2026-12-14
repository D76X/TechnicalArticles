# MXC - Microsoft Execution Containers

[MXC - Containing agents on your local machine - John Savill's Technical Training](https://www.youtube.com/watch?v=oejDOONIfIs&t=11s)  

---

Microsoft Execution Containers (MXC) is an open-source, policy-driven sandboxing 
and containment framework for running untrusted code, scripts, and AI agents inside 
defined resource boundaries on Windows, Linux, and macOS. 

You define what a workload can access using a `JSON policy` — such as: 

- files, 
- network destinations, 
- and UI/clipboard access

and `MXC enforces those rules through OS-level isolation` rather than relying on prompt instructions. 

[1] (https://learn.microsoft.com/en-us/windows/apps/develop/mxc/?googsrc=ai-uk), 
[2] (https://github.com/microsoft/mxc?googsrc=ai-uk), 
[3] (https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/microsoft-execution-containers?googsrc=ai-uk), 
[4] (https://www.youtube.com/watch?v=XVFyY2mqIVg&googsrc=ai-uk), 
[5] (https://www.youtube.com/watch?v=LW32zPEh6iw&googsrc=ai-uk)

## Key Features & Containment Models

- Isolation levels: 
Runs workloads as a lightweight process sandbox, a separate user session, or 
a virtualized environment/microVM depending on the backend and OS. 

[1] (https://learn.microsoft.com/en-us/windows/apps/develop/mxc/?googsrc=ai-uk), 
[2] (https://learn.microsoft.com/en-us/windows/apps/develop/mxc/platform-support?googsrc=ai-uk), 
[3] (https://learn.microsoft.com/en-us/windows/apps/develop/mxc/architecture?googsrc=ai-uk)

- Platform backends: 

Uses 

1. `ProcessContainer`, `IsolationSession`, `WSLc (plus experimental Windows Sandbox, MicroVM, and Hyperlight)` on Windows; 
2. `Bubblewrap and LXC on Linux`; 
3. `Seatbelt on macOS`. 

[1] (https://learn.microsoft.com/en-us/windows/apps/develop/mxc/platform-support?googsrc=ai-uk)

- Policy controls: 
Enforces read-only, read-write, or denied filesystem paths; network egress/proxy/host rules; and UI/clipboard/display restrictions. [1] (https://github.com/microsoft/mxc?googsrc=ai-uk)

• Lifecycle & diagnostics: Supports both one-shot execution and persistent container lifecycles (provision, start, execute, stop, deprovision), along with diagnostics and learning/audit tools to build least-privilege policies. [1] (https://learn.microsoft.com/en-us/windows/apps/develop/mxc/?googsrc=ai-uk), [2] (https://github.com/microsoft/mxc?googsrc=ai-uk), [3] (https://learn.microsoft.com/en-us/windows/apps/develop/mxc/architecture?googsrc=ai-uk)

SDKs & Resources

• Rust: mxc-sdk on crates.io
• .NET: Microsoft.Mxc.Sdk on NuGet.org
• Node.js / TypeScript: @microsoft/mxc-sdk on npm [1] (https://learn.microsoft.com/en-us/windows/apps/develop/mxc/?googsrc=ai-uk), [2] (https://github.com/microsoft/mxc?googsrc=ai-uk)
You can explore the source code, schemas, and samples on the microsoft/mxc GitHub repository or read the Microsoft Execution Containers overview on Microsoft Learn. [1] (https://blogs.windows.com/windowsdeveloper/2026/10/07/microsoft-execution-containers-policy-driven-containment-for-ai-agents/?googsrc=ai-uk), [2] (https://learn.microsoft.com/en-us/windows/apps/develop/mxc/?googsrc=ai-uk), [3] (https://github.com/microsoft/mxc?googsrc=ai-uk)

---