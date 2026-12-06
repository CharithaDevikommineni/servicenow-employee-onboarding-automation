# Employee Onboarding Automation: ServiceNow PDI

An automated employee onboarding process built on a ServiceNow Personal Developer Instance (PDI) using Service Catalog, Flow Designer and JavaScript.

## What it does
A manager or HR user submits the **Employee Onboarding** catalog item. The request goes to the manager for approval. Once approved, the flow creates three tasks, one each for IT, HR and Facilities. The request cannot be closed until every task is completed.

## Features
- **Catalog item** with 9 variables: employee, job title, department, manager, manager email, start date, laptop required, laptop type and access level.
- **Catalog UI Policy:** Laptop Type appears and becomes mandatory only when Laptop Required is ticked.
- **Catalog Client Scripts:**
  - *Validate Start Date* rejects past dates.
  - *Auto-fill Manager Email* fills in the manager's email once a manager is selected.
- **Flow Designer flow:** Service Catalog trigger, Get Catalog Variables, Ask for Approval (manager), then:
  - if approved, create IT, HR and Facilities catalog tasks;
  - if rejected, close the requested item as Closed Incomplete.
- **Business Rule:** blocks closing a request while any onboarding task is still open.
- **Report:** onboarding tasks by team and status.

## Tech used
ServiceNow Service Catalog, Flow Designer (Workflow Studio), Catalog Client Scripts, Catalog UI Policies, Business Rules (GlideRecord), Reports, Update Sets.

## How to import
1. **Create three assignment groups first**: `Onboarding_IT`, `Onboarding_HR`, `Onboarding_Facilities`. The Update Set does not include groups.
2. In your instance, go to **System Update Sets → Retrieve Update Set → Import Update Set from XML** and upload `Employee_Onboarding_Automation.xml`.
3. Open the loaded update set, click **Preview Update Set**, then **Commit Update Set**.
4. Open the Employee Onboarding catalog item and check that the flow is attached on the **Process Engine** tab. Activate the flow in Workflow Studio if needed.
5. Submit a request from the Service Portal (`/sp`).

## Screenshots

**1. Service Portal form**
![Portal form](screenshots/01-portal-form.png)

**2. Dynamic form behaviour: Laptop Type UI Policy and past-date validation**
![UI policy and date validation](screenshots/02-laptop-type-and-past-date-validation.png)

**3. Manager email auto-filled by Client Script**
![Manager email](screenshots/04-manager-email-autofill.png)

**4. Flow Designer flow**
![Flow](screenshots/05-flow-designer.png)

**5. Manager approval**
![Approval](screenshots/06-manager-approval.png)

**6. IT, HR and Facilities tasks generated**
![Tasks](screenshots/07-generated-onboarding-tasks.png)

**7. Business Rule blocking closure while tasks are open**
![Business rule](screenshots/08-business-rule-blocks-closure.png)

**8. Report: onboarding tasks by team and status**
![Report](screenshots/09-onboarding-tasks-report.png)
