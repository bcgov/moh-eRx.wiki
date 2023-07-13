# Advanced Cluster Security

Once the application is deployed in OpenShift, the Red Hat Advanced Cluster Security tool analyzes the images and containers for security vulnerabilities and policy violations.

## Summary of ACS Scan

ACS has scanned the deployed images in the Silver, Gold, and Gold DR clusters. It raises two primary types of issues: security vulnerabilities and policy violations. Below is the ACS dashboard showing a summary of the scan.

![ACS Dashboard of the PPM API project](images/ACS-dashboard.png)

### Security vulnerabilities

Among the security vulnerabilities raised are approximately 320 CVEs across 42 images and 72 deployments. All of these are generic issues in libraries or frameworks that are included in the app by default and do not pose a major security threat. For example, one of the CVEs raises an alert about a bug in the Debian package management system that can lead to a directory traversal when a specially crafted tarball is extracted. This bug is not relevant to our app because we are not using the Debian package manager to extract files on the OpenShift system. Additionally, many of the CVEs have been disputed or declared non-issues by their software maintainers and will never be fixed or are otherwise unfixable.

If you have access to the PPM API project on ACS, you can view the list of CVEs [here](https://acs.developer.gov.bc.ca/main/vulnerability-management/images) and a list of images with counts of CVEs [here](https://acs.developer.gov.bc.ca/main/vulnerability-management/images). If you have access to multiple projects, you caa filter the results by namespace to see only the CVEs present in the PPM API project.

### Policy violations

Violated security policies include:

- Ubuntu Package Manager in Image - LOW severity
  - Package managers can give attackers access to additional tools if they already have access to the system. As a best practice, disable packages managers on pods when they are not needed.
- Red Hat Package Manager in Image - LOW severity
  - Same as above.
- Docker CIS 4.1: Ensure That a User for the Container Has Been Created - LOW severity
  - As a best practice, containers should not be run as a root user and should instead be run with least privileges.
- 90-Day Image Age - LOW severity
  - It is a best practice to replace images after 90 days to ensure that bugs and security vulnerabilities can be fixed.
- Pod Service Account Token Automatically Mounted - MEDIUM severity
  - By default, Kubernetes automatically provisions a service account for each pod and mounts the secret at runtime. This service account is not typically used. If this pod is compromised and the compromised user has access to the service account, the service account could be used to escalate privileges within the cluster. To reduce the likelihood of privilege escalation this service account should not be mounted by default unless the pod requires direct access to the Kubernetes API as part of the pods functionality.
- No resource requests or limits specified - MEDIUM severity
  - If a container does not have resource requests or limits specified then the host may become over-provisioned. Specify the requests and limits of CPU and Memory for your deployment to resolve the issue.
- Images with no scans - MEDIUM severity
  - Images that have not been scanned are at risk of containing known security vulnerabilities. Scan images to find security vulnerabilities and resolve them.
- Kubernetes Actions: Exec into Pod - HIGH severity
  - Access to 'pods/exec' should only be granted to trusted users and only for development/testing purposes.
- Fixable Severity at least Important - HIGH severity
  - Known vulnerabilities make it easier for adversaries to exploit your application. You can fix these high-severity vulnerabilities by updating to a newer version of the affected component(s).

Policy violation 'Images with no scans' of MEDIUM severity is not an accurate report. All images have been scanned and their vulnerabilities have been reported.

No action is required on policy violation 'Kubernetes Actions: Exec into Pod' of HIGH severity. Only trusted users on the development team currently have access to 'pods/exec'.

Several deployments exist across the clusters for 'azure-agent' or a name beginning with 'workspace' and followed by a hexadecimal number. These are used only to help with deployment and are not apps that external users or other services will interact with regularly. Thus certain types of security violations are not important to the operation of these deployments.

Fortunately, none of the above security alerts indicate an issue in the source code of the PPM API project. All alerts point to configuration issues within the OpenShift setup itself.

The list of policy violations can be found at https://acs.developer.gov.bc.ca/main/violations.
