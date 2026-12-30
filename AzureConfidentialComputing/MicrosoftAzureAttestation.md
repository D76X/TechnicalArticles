# Microsoft Azure Attestation

[Microsoft Azure Attestation](https://learn.microsoft.com/en-us/azure/attestation/overview)

[Episode How to use Azure confidential VM guest attestation - Video](https://learn.microsoft.com/en-us/shows/inside-azure-for-it/how-to-use-azure-confidential-vm-guest-attestation)  

[confidential-computing-cvm-guest-attestation - GitHub](https://github.com/Azure/confidential-computing-cvm-guest-attestation)

[Attestation Claim sets](https://learn.microsoft.com/en-us/azure/attestation/claim-sets)  

---

# Guest Attestation

[Guest attestation for confidential VMs on Azure Local](https://learn.microsoft.com/en-us/azure/azure-local/manage/guest-attestation-confidential-vm?view=azloc-2609&tabs=attestation-client)  

Guest attestation feature helps to confirm that a confidential VM runs on 
a hardware-based trusted execution environment (TEE) with security features 
such as isolation and integrity enabled. 

Currently, AMD SEV-SNP is the only hardware supported.

---

# The Attestation Client Executable

An attestation client executable is a specialized software binary or command-line tool 
that collects cryptographic evidence from a device or virtual machine such as `Trusted Platform Module (TPM)`
or hardware enclave measurements and sends it to a remote attestation service to verify the system's integrity. 

[1] (https://github.com/microsoft/Attestation-Client-Samples?googsrc=ai-uk), 
[2] (https://arxiv.org/html/2610.06061v1?googsrc=ai-uk), 
[3] (https://learn.microsoft.com/en-us/azure/confidential-computing/guest-attestation-example?googsrc=ai-uk)

Because `attestation client` is a general term used across several cloud, security, and hardware ecosystems, 
the specific executable you need depends on your platform:

## Common Attestation Client Executables

1. `Microsoft Azure Guest Attestation (AttestationClientApp.exe)`

	- Purpose. 
    Verifies that an Azure Confidential VM or Trusted Launch VM is running on a genuine hardware-based Trusted Execution Environment (TEE).
	
    - Usage. 
    Built from the official C++ sample applications via the Microsoft Azure Confidential Computing documentation 
    or installed via the `azguestattestation1` package on Ubuntu Linux. 
    
    [1] (https://learn.microsoft.com/en-us/azure/confidential-computing/guest-attestation-example?googsrc=ai-uk)

2. `Windows VBS & TPM Attestation (sample_enclave_att.exe)`

	• Purpose. Tests Virtualization-Based Security (VBS) enclaves and TPM-backed attestation against Microsoft Azure Attestation.
	• Usage. Available as a C++ reference implementation in the Microsoft Attestation-Client-Samples repository, paired with EnrollAik.ps1 to generate an Attestation Identity Key (AIK). [1] (https://github.com/microsoft/Attestation-Client-Samples?googsrc=ai-uk)
• Confidential Containers / NVIDIA (kbs-client)
	• Purpose. Communicates with a Key Broker Service (KBS) and Trustee instance to verify confidential container environments and request secrets.
	• Usage. Distributed as a container artifact and run directly from the CLI (./kbs-client), as detailed in the NVIDIA Confidential Computing guide. [1] (https://docs.nvidia.com/confidential-computing/containers/attestation?googsrc=ai-uk)
• Fortanix Confidential Computing Manager (ccm-attestation-client-azurecvm)
	• Purpose. Registers an Azure Confidential VM as an approved compute instance by verifying Platform Configuration Register (PCR) values.
	• Usage. Downloaded as a Linux binary that interacts with /dev/tpmrm0 as root or via the tss user group, covered in the Fortanix CCM documentation. [1] (https://support.fortanix.com/docs/fortanix-ccm-azure-cvm-attestation-linux?googsrc=ai-uk)
• Windows Device Health Attestation (HealthAttestationClientAgent)
	• Purpose. A built-in Windows background component used by Mobile Device Management (MDM) platforms like Microsoft Intune to verify Secure Boot, BitLocker, and Early Launch Anti-Malware (ELAM) states.

How to narrow this down

If you are looking for setup instructions, troubleshooting, or a specific download, let me know which platform you are working with:
1. Cloud & Confidential VMs (e.g., Azure AMD SEV-SNP, Intel TDX, Intel SGX, or AWS Nitro)
2. Endpoint / MDM Compliance (e.g., Windows Intune Device Health Attestation)
3. Custom Development (e.g., building a client with the .NET or C++ Azure Attestation SDK) [1] (https://learn.microsoft.com/en-us/dotnet/api/azure.security.attestation.attestationclient?view=azure-dotnet&googsrc=ai-uk), [2] (https://learn.microsoft.com/en-us/dotnet/api/overview/azure/security.attestation-readme?view=azure-dotnet&googsrc=ai-uk), [3] (https://learn.microsoft.com/en-us/azure/confidential-computing/guest-attestation-example?googsrc=ai-uk)

---

