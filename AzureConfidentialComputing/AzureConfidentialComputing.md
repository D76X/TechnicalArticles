# Microsoft Azure Confidential Computing

[Confidential Computing in Microsoft Azure - Who do you trust? John Savill's Technical Training](https://www.youtube.com/watch?v=ZnoFOTbRvRg)

[Episode How to use Azure confidential VM guest attestation - Video](https://learn.microsoft.com/en-us/shows/inside-azure-for-it/how-to-use-azure-confidential-vm-guest-attestation)  

[Generation 2 VM and Trusted Launch John Savill's Technical Training](https://www.youtube.com/watch?v=SnfBV-YjDWw)  

---

# What is are SEV and SNP in the context of confidential virtual machines?

In confidential virtual machines, `SEV (Secure Encrypted Virtualization)` is an `AMD hardware feature` 
that `encrypts VM memory to isolate guests from the hypervisor`, and `SNP (Secure Nested Paging)` is 
`an evolution of SEV that adds hardware-enforced memory integrity, stronger hypervisor isolation, and remote attestation`. 

[1] (https://docs.cloud.google.com/confidential-computing/confidential-vm/docs/confidential-vm-overview?googsrc=ai-uk), 
[2] (https://arxiv.org/html/2608.04039v1?googsrc=ai-uk), 
[3] (https://www.amd.com/en/developer/sev.html?googsrc=ai-uk), 
[4] (https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-vm-faq?googsrc=ai-uk)

## How SEV and SNP relate

- `SEV creates a Trusted Execution Environment (TEE) around a VM` by assigning per-VM encryption keys 
managed by the AMD Secure Processor, keeping data-in-use encrypted away from the host.

- `SEV-ES (Encrypted State)` (an intermediate step across EPYC generations) added encryption for CPU register state on context switches.

- `SEV-SNP builds on SEV and SEV-ES` — typically used together as `AMD SEV-SNP` — to stop a malicious 
hypervisor from tampering with memory mappings. 

[1] (https://arxiv.org/html/2608.04039v1?googsrc=ai-uk), 
[2] (https://docs.cloud.google.com/confidential-computing/confidential-vm/docs/confidential-vm-overview?googsrc=ai-uk), 
[3] (https://www.amd.com/en/developer/sev.html?googsrc=ai-uk), 
[4] (https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-vm-faq?googsrc=ai-uk)

## What SNP (Secure Nested Paging) adds beyond basic SEV (Secure Encrypted Virtualization)

- `Memory integrity (Reverse Map Table / RMP)`: 
Enforces guest-to-physical page ownership and permissions in hardware to block attacks like data replay, 
aliasing, and memory remapping.

- Stronger isolation: Hardens the VM against the hypervisor, BIOS, other VMs, and certain I/O/state-manipulation threats.

- Remote attestation: 
`Lets the VM or an external party request signed reports from the AMD Secure Processor` 
`to verify launch measurements and environment state before releasing secrets`.

[1] (https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-vm-faq?googsrc=ai-uk), 
[2] (https://docs.cloud.google.com/confidential-computing/confidential-vm/docs/confidential-vm-overview?googsrc=ai-uk), 
[3] (https://arxiv.org/html/2608.04039v1?googsrc=ai-uk), 
[4] (https://queue.acm.org/doi/10.1145/3623392?googsrc=ai-uk), 
[5] (https://blogs.oracle.com/cloud-infrastructure/amd-sev-snp-performance-on-oci-confidential-vms?googsrc=ai-uk), 
[6] (https://lenovopress.lenovo.com/lp2349-configuring-confidential-computing-with-amd-sev-snp-and-vmware-esxi-90?googsrc=ai-uk), 
[7] (https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/9-0/vsphere-security/securing-virtual-machines-in-the-vsphere-client/securing-virtual-machines-with-amd-secure-encrypted-virtualization-secure-nested-paging.html?googsrc=ai-uk)

## Where they show up and common alternatives

- Cloud & virtualization: 
Supported across major providers and hypervisors—for example, `Microsoft Azure confidential VMs FAQ` covers SEV-SNP integration, 
`Amazon EC2 SEV-SNP` documentation details instance support and tenancy rules, and `VMware ESXi 9.0 SEV-SNP` guide outlines on-prem requirements and caveats (like restrictions on certain live-migration or snapshot workflows). 

[1] (https://lenovopress.lenovo.com/lp2349-configuring-confidential-computing-with-amd-sev-snp-and-vmware-esxi-90?googsrc=ai-uk), 
[2] (https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-vm-faq?googsrc=ai-uk), 
[3] (https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/sev-snp.html?googsrc=ai-uk)

- Peers / related terms: 
`Intel's closest counterpart in confidential VMs is Intel TDX (Trust Domain Extensions), and 
`GPU workloads often pair CPU TEEs with NVIDIA Confidential Computing`. 

[1] (https://docs.cloud.google.com/confidential-computing/confidential-vm/docs/confidential-vm-overview?googsrc=ai-uk)

---

# What is a Root Kit in the context of trusted launch?

In the context of Trusted Launch (such as Microsoft Azure Trusted Launch for virtual machines), 
a rootkit is stealthy, low-level malware designed to gain unauthorized administrative ("root") 
control over a system and hide its presence from the operating system and security tools. 

[1] (https://learn.microsoft.com/en-us/azure/virtual-machines/trusted-launch?googsrc=ai-uk), 
[2] (https://www.sentinelone.com/cybersecurity-101/cybersecurity/rootkits/?googsrc=ai-uk)

Trusted Launch is specifically built to defend virtual machines against these persistent, deep-level threats. 

[1] (https://techcommunity.microsoft.com/discussions/windows365discussions/understanding-secure-boot-and-trusted-launch/3966606?googsrc=ai-uk), [2] (https://www.m365.fm/entity/trusted-launch/?googsrc=ai-uk)

## How Rootkits Threaten Virtual Machines

Rootkits are uniquely dangerous because they operate at or below the core of the operating system, 
making them nearly invisible to standard antivirus software: 

[1] (https://www.avast.com/c-rootkit?googsrc=ai-uk)

- Kernel-mode rootkits. 
These inject malicious code directly into the OS kernel (the core of the operating system) or disguise themselves as legitimate device drivers. Once active, they can intercept system calls and falsify scan results to hide themselves. 

[1] (https://www.techtarget.com/news/What-is-a-rootkit/836655/?googsrc=ai-uk), 
[2] (https://www.paloaltonetworks.com/cyberpedia/rootkit?googsrc=ai-uk), [3] (https://www.avast.com/c-rootkit?googsrc=ai-uk)

- Bootkits (Bootloader rootkits). 
Often mentioned alongside rootkits in Trusted Launch documentation, bootkits infect the Master Boot Record (MBR) or UEFI firmware. 
They load before the operating system even starts, allowing them to survive OS reinstallation and compromise the boot sequence. 

[1] (https://learn.microsoft.com/en-us/azure/virtual-machines/trusted-launch?googsrc=ai-uk), 
[2] (https://www.crowdstrike.com/en-au/cybersecurity-101/malware/rootkits/?googsrc=ai-uk), 
[3] (https://www.techtarget.com/news/What-is-a-rootkit/836655/?googsrc=ai-uk), 
[4] (https://www.paloaltonetworks.com/cyberpedia/rootkit?googsrc=ai-uk)

## How Trusted Launch Stops Rootkits

Because traditional security tools running inside an infected OS cannot reliably detect 
a rootkit that controls that OS, Trusted Launch secures the foundational layers beneath 
the operating system using three main mechanisms: 

[1] (https://learn.microsoft.com/en-us/azure/virtual-machines/trusted-launch?googsrc=ai-uk), 
[2] (https://en.wikipedia.org/wiki/Rootkit?googsrc=ai-uk), 
[3] (https://www.avast.com/c-rootkit?googsrc=ai-uk)


| Trusted Launch Component | How It Defends Against Rootkits |
| :--- | :--- |
| **Secure Boot** | Verifies the digital signatures of the firmware, bootloader, OS kernel, and drivers. If a rootkit or bootkit alters any of these files with unsigned malicious code, the VM refuses to boot. |
| **vTPM (Virtual Trusted Platform Module)** | Acts as a secure vault that cryptographically measures every step of the boot chain. If a rootkit tampers with early boot components, the measurements change and expose the modification. |
| **Boot Integrity Monitoring** | Uses remote attestation (often paired with Microsoft Defender for Cloud) to verify the vTPM measurements against a known-good baseline and alert you if the boot chain was compromised. |


> Note: 

On Windows VMs, Trusted Launch also supports `Virtualization-Based Security (VBS)` features like 
`Hypervisor-Enforced Code Integrity (HVCI)`, which actively prevents kernel-mode rootkits from 
injecting unsigned code into memory even after the system has booted. 

[1] (https://www.m365.fm/entity/trusted-launch/?googsrc=ai-uk),  
[2] (https://learn.microsoft.com/en-us/azure/virtual-machines/trusted-launch?googsrc=ai-uk)

---