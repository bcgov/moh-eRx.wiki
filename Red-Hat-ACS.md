# Advanced Cluster Security

Once the application is deployed in OpenShift, the Red Hat Advanced Cluster Security tool analyzes the images and containers for security vulnerabilities and policy violations.

## Summary of ACS Scan

ACS has scanned the deployed images in the Silver, Gold, and Gold DR clusters. It raises two primary types of issues: security vulnerabilities and policy violations. Below is the ACS dashboard showing a summary of the scan. None of the security alerts indicate an issue in the source code of the PPM API project. All alerts point to configuration issues in OpenShift and the deployments of the project.

Note that ACS continually updates the dashboard and the scan results. In particular, the number of policy violations of the types described below changes almost every time ACS updates its information.

![ACS Dashboard of the PPM API project](images/ACS-dashboard.png)

### Security vulnerabilities

Among the security vulnerabilities raised are approximately 320 CVEs across 42 images and 72 deployments. All of these are generic issues in libraries or frameworks that are included in the app by default and do not pose a major security threat. For example, CVE-2022-1664 alerts about a bug in the Debian package management system that can lead to a directory traversal when a specially crafted tarball is extracted. This bug is not relevant to our app because we are not using the Debian package manager to extract files on the OpenShift system. Additionally, many of the CVEs are unfixable and cannot yet be resolved or will never be resolved, leaving approximately 170 CVEs fixable by upgrading to a newer version of the affected component.

If you have access to the PPM API project on ACS, you can view the list of CVEs [here](https://acs.developer.gov.bc.ca/main/vulnerability-management/images) and a list of images with counts of CVEs [here](https://acs.developer.gov.bc.ca/main/vulnerability-management/images). If you have access to multiple projects, you can filter the results by namespace to see only the CVEs present in the PPM API project.

### Policy violations

Violated security policies include:

- **Ubuntu Package Manager in Image - LOW severity** and **Red Hat Package Manager in Image - LOW severity**
  - Package managers can give attackers access to additional tools if they already have access to the system. As a best practice, disable packages managers on pods when they are not needed.
- **90-Day Image Age - LOW severity**
  - It is a best practice to replace images after 90 days to ensure that bugs and security vulnerabilities can be fixed.
- **Pod Service Account Token Automatically Mounted - MEDIUM severity**
  - By default, Kubernetes automatically provisions a service account for each pod and mounts the secret at runtime. This service account is not typically used. If this pod is compromised and the compromised user has access to the service account, the service account could be used to escalate privileges within the cluster. To reduce the likelihood of privilege escalation this service account should not be mounted by default unless the pod requires direct access to the Kubernetes API as part of the pods functionality.
- **No resource requests or limits specified - MEDIUM severity**
  - If a container does not have resource requests or limits specified then the host may become over-provisioned. Specify the requests and limits of CPU and Memory for your deployment to resolve the issue.
- **Images with no scans - MEDIUM severity**
  - Images that have not been scanned are at risk of containing known security vulnerabilities. Scan images to find security vulnerabilities and resolve them.
- **Kubernetes Actions: Exec into Pod - HIGH severity**
  - Access to 'pods/exec' should only be granted to trusted users and only for development/testing purposes.
- **Fixable Severity at least Important - HIGH severity**
  - Known vulnerabilities make it easier for adversaries to exploit your application. You can fix these high-severity vulnerabilities by updating to a newer version of the affected component(s).

Several deployments exist across the clusters for 'azure-agent' or 'workspace' containers. These are used only to help with deployment and are not apps that external users or other services will interact with regularly, thus certain types of security violations are less important to the operation of these deployments. All policy violations of 'Ubuntu Package Manager in Image', 'Red Hat Package Manager in Image', 'Kubernetes Actions: Exec into Pod', 'Fixable Severity at least Important', and '90-Day Image Age' exist only in these deployments. Upgrading them to newer versions will likely fix most of these issues.

All other policy violations for 'Pod Service Account Token Automatically Mounted', 'No resource requests or limits specified', and 'Images with no scans' occur only in the API deployments, with the single exception that an 'azure-agent' deployment in the Silver cluster dev environment violates the 'Images with no scans' policy.

No action is currently required on policy violation 'Kubernetes Actions: Exec into Pod' of HIGH severity. An automated process creates new 'workspace' deployments when a user gains new access to one of the namespaces for the project. When this happens, ACS detects that the policy was violated and throws an alert.

Alerted policy violations for 'Images with no scans' are false positives. The images have all been scanned and the CVEs have been reported. See [Security vulnerabilities](#security-vulnerabilities) for more information on the results of the scans.

The list of policy violations can be found at https://acs.developer.gov.bc.ca/main/violations.
