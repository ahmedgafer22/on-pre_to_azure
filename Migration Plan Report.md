**Migration Plan Report**

**1\. Identity & Admin Access**

- **Synchronization Method**: Microsoft Entra Connect will be used to perform a one-time sync of users and groups from the on-premises environment to the cloud.
- **Security & Best Practices**: Permissions and access will be managed and secured through Microsoft Entra ID, ensuring that existing on-premises group structures and user identities are accurately mapped and maintained in the cloud environment.

**2\. Email Move**

- **Migration Method**: A hybrid migration method will be used to minimize risks and ensure a smooth transition.
- **Pre-Migration Steps**:
  - The local Exchange server will be fully backed up using Microsoft Backup Server.
  - The backup will be verified by performing a test restore on a single mailbox and a single server VM before any actual migration begins.
- **Migration Steps**:
  - The source MX records will remain unchanged until the mailbox migration is completely finished to ensure no email loss.
  - Access will be configured to allow connections from anywhere to facilitate seamless user transition.
- **Risks & Rollback Plan**: The hybrid approach mitigates risk by keeping the on-premises environment active. If issues arise, the verified backups allow for a straightforward rollback to the local Exchange server.

**3\. Files Move**

- **Migration Method**: Microsoft Migration Manager will be used to sync data to SharePoint and OneDrive.
- **Steps & Best Practices**:
  - All data will be securely backed up prior to initiating the sync.
  - File permissions will be preserved by mapping them directly through Microsoft Entra ID, ensuring that users retain their exact access levels in the new SharePoint/OneDrive environment without manual reconfiguration.

**4\. Azure / Cloud Environment & Retirement Plan**

- **What Moves / What is Retired**: Core services (Email, SharePoint, Identity) will move to Microsoft 365 and Microsoft Entra ID. The on-premises workloads (Local Exchange, Mailbox Store) will be kept running until the first month of the migration is successfully completed to guarantee stability before being fully retired.
- **Monthly Cost Estimate** (Based on 75 users):
  - Mail & SharePoint (Microsoft 365 Business Basic): \$8.40 + 14% VAT per user.
  - Microsoft Entra ID: \$8.40 + 14% VAT per user.
  - **Total Cost Per User**: \$16.80 + 14% VAT = **\$19.16**.
  - **Total Monthly Cost for 75 Users**: **\$1,437**.

**5\. Operations**

- **Backup and Restore**: A cloud backup service will be utilized at a rate of \$0.15 per 1GB + 14% VAT (totaling ~\$0.18 per 1GB). A custom script will be used exclusively to download and manage these backups.
- **Patching**: No manual patching is required, as the environment will be managed by Microsoft (SaaS/PaaS).
- **Monitoring**: The built-in Microsoft monitoring interface will be used to monitor service health and performance. This incurs no additional cost.

**After 6<sup>th</sup> Months:**

We can after 6<sup>th</sup> months configure the Microsoft Entra ID to MFA and enable specific devices to each employee.

**To write Report I using qwen.ai**

**Eng. Ahmed Assem Gafer**

**IT Administrator | Infrastructure & DevOps**