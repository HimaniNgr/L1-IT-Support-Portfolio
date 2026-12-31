# Ticket 05: Finance Shared Folder Access Denied

## 1. Ticket Details

| Field | Details |
|---|---|
| Ticket Type | Service Request (access request) |
| Caller | Karan Mehta, Finance (simulated) |
| Category / Subcategory | Service Request / Access (if available) |
| Impact / Urgency / Priority | Single user / Normal / Normal (proposed) |
| Assignment Group | IAM / Access Management |
| Description | Karan receives an "Access Denied" message when trying to open the Finance shared folder. Other employees in his department can access it. |

## 2. What I Did (Simulation)

- Verified the employee's identity.
- Confirmed that other Finance employees could access the folder.
- Checked that Karan could access other shared folders.
- Confirmed that he was using the correct folder path.
- Identified that Karan was not a member of the "Finance_Users" security group.
- Confirmed the access requirement with the Finance manager and obtained approval.
- Forwarded the request to IAM.

## 3. Work Notes

Verified the employee's identity and confirmed with the Finance manager that access to the shared folder was required. After receiving approval, escalated the request to the IAM Team to arrange the necessary security group membership. IAM added Karan to the "Finance_Users" group. Karan signed back in and confirmed access.

## 4. Additional Comments

Your request to access the Finance shared folder has been approved and completed. You have been added to the required security group. Please try accessing the folder again and contact IT Support if you experience any further issues.

## 5. Resolution

IAM added Karan to the "Finance_Users" security group. Karan signed out and signed back in, then successfully accessed the Finance shared folder. Request completed.
