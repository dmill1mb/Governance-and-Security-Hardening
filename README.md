# Governance and Security Hardening in Azure

A cloud account where everyone can do everything, deploy anything and spend without limit works fine until the first mistake. Someone deletes the wrong database, someone picks a server size that costs thousands a month, or a forgotten resource quietly runs up the bill. Governance is the set of rules that stops those mistakes before they happen, or tells you early when they do.

This lab puts three controls on one resource group: a Reader role that lets a junior developer look but not touch (RBAC, role-based access control), a policy that blocks expensive virtual machine sizes (Azure Policy), and a monthly budget that sends an email when spending gets close to a limit (Cost Management). It then maps each one to the NIST Cybersecurity Framework, so you can say which security function each control serves.

You do not need any Azure experience to follow this. Each step says what it does, what to do, and what you should see when it works. This lab uses the Azure portal and a private browser window. It does not build any servers, so the cost is close to nothing.

## What this lab is for

- **Control who can do what:** create a user and give them view-only access to one resource group.
- **Prove it:** sign in as that user and watch Azure refuse to create anything.
- **Control what can be deployed:** block every virtual machine size except two approved ones.
- **Prove it in both directions:** a blocked size fails, an allowed size passes.
- **Watch the spending:** set a monthly budget with an alert for actual spend and an alert for forecast spend.
- **Name the framework:** say which NIST Cybersecurity Framework function each control belongs to.


## Loom Video


https://github.com/user-attachments/assets/fe050693-f653-42a8-817f-25e1464e2b9e


## Words you will see

| Word | What it means here |
|---|---|
| Governance | The rules, roles and limits that decide who can do what, what can be deployed, and how much can be spent. |
| Microsoft Entra ID | Azure's identity system. Every person who signs in to Azure has an account here. |
| UPN (user principal name) | The sign-in name of an account. It looks like an email address, for example `junior-dev-name@tenant.onmicrosoft.com`. |
| RBAC (role-based access control) | Azure's permission system. You assign a role to a person on a scope. |
| Role | A named bundle of permissions. Owner can do everything and grant access. Contributor can build and change resources but cannot grant access. Reader can only view. |
| Scope | The boundary a role, policy or budget applies to: a subscription, a resource group, or a single resource. |
| Least privilege | Giving a person only the access they need to do their job and nothing more. |
| Azure Policy | A service that decides which configurations are allowed, no matter who is deploying them. |
| Policy definition | The rule itself, for example "only allow these virtual machine sizes". Microsoft provides hundreds of built-in definitions. |
| Policy assignment | Switching a definition on for a scope. A definition does nothing until it is assigned. |
| Effect | What happens when something breaks the rule. Deny blocks it. Audit allows it and logs a warning. |
| SKU (stock keeping unit) | Azure's word for a specific size or variant of a product. For virtual machines, a SKU is a size such as `Standard_D2s_v3`. |
| Budget | A spending limit for a scope over a period. It sends alerts. It does not stop anything. |
| Actual alert | Fires after the money has already been spent and the total crosses a threshold. |
| Forecasted alert | Fires when Azure projects, from your current spending rate, that you will cross the limit before the period ends. |
| Action group | An optional add-on that lets an alert do more than send an email, such as send a text message or start an automated response. This lab uses email only. |
| NIST CSF (National Institute of Standards and Technology Cybersecurity Framework) | A widely used framework that organises security into five functions: Identify, Protect, Detect, Respond and Recover. |

## How this lab maps to the NIST Cybersecurity Framework

| Function | What it means | Where it appears in this lab |
|---|---|---|
| Identify | Know what you have, who has access and what the risks are. | Creating the Junior Developer account and knowing who it is before giving it any access. |
| Protect | Put controls in place that limit what can go wrong. | The Reader role and the virtual machine size policy. |
| Detect | Notice when something abnormal is happening. | The budget alerts. A sudden jump in spending can mean a forgotten resource, a mistake, or a compromised account. |
| Respond | Have a plan for when something goes wrong. | Receiving a budget alert and investigating what caused it. |
| Recover | Return to a known good state after an incident. | The clean-up at the end, which removes the test user and the resource group. |

## Architecture

```
  Admin (you)
     |  creates the user, assigns the role, assigns the policy, sets the budget
     v
  Subscription
  +----------------------------------------------------------------+
  |  Budget: Monthly-Lab-Budget  ($50, alerts at 80% actual and    |
  |  100% forecast)                                                |
  |                                                                |
  |  Resource group: rg-lab05-gov-<yourname>   (Central US)        |
  |  +----------------------------------------------------------+  |
  |  |  Role assignment:   Junior Developer = Reader            |  |
  |  |  Policy assignment: Restrict-VM-Sizes (Deny)             |  |
  |  |                     allowed: Standard_D2s_v3, Standard_D2s_v5 |  |
  |  +----------------------------------------------------------+  |
  +----------------------------------------------------------------+

  Junior Developer tries to create a resource  ->  blocked by the Reader role
  Anyone tries to deploy Standard_D4s_v3       ->  blocked by the policy
```

## Lab variables

| Item | Value |
|---|---|
| Resource group | `rg-lab05-gov-<yourname>` |
| Test user sign-in name | `junior-dev-<yourname>@<yourtenant>.onmicrosoft.com` |
| Test user display name | `Junior Developer` |
| Role | Reader, scoped to the resource group |
| Policy assignment name | `Restrict-VM-Sizes` |
| Allowed virtual machine sizes | `Standard_D2s_v3` and `Standard_D2s_v5` |
| Size used to test the block | `Standard_D4s_v3`, which has twice the cores |
| Size used to test an allowed deployment | `Standard_D2s_v3` |
| Budget name | `Monthly-Lab-Budget` |
| Budget amount | $50 per billing month |
| Region | Central US. Any region works if you keep to one. |

## What's inside

```
Governance-and-Security-Hardening/
  README.md      this file
  images/        screenshots from the lab, with IDs and sign-in names blacked out
  .gitignore     keeps keys and secrets out of Git
```

## Before you start

- An Azure subscription and permission to create resources in it.
- Permission to create users in Microsoft Entra ID.
- Permission to create a budget, which needs the Owner role or the Cost Management Contributor role on the subscription.
- A private browser window (Incognito or InPrivate). You will use it to sign in as the test user without signing out of your own account.
- The Azure CLI, for the optional command-line checks. Sign in first, and do it again in any new terminal:

```powershell
az login
```

- About 15 to 30 minutes of waiting in total, because a new policy takes time to start working.

## Use your own name, not mine

Wherever you see `<yourname>`, replace it with your own name or a short handle, and leave out the angle brackets. If you type `<yourname>` into a terminal as it is, PowerShell reads the `<` as a file redirect and fails. Use lowercase letters, with no spaces. `<yourtenant>` is your own tenant's domain name, which you will see when you create the user.

The screenshots in this repository show my name in the resource group, `rg-lab05-gov-demarcus`. My tenant's domain name contains part of my email address, so it is blacked out wherever it appeared.

Choose a password for the Junior Developer account and keep it to yourself. Never put it in a file, a screenshot or this repository.

## Step 1: Create the lab resource group

**What this step does.** It makes the container that every control in this lab is attached to. Think of it as a folder. Because each control is scoped to this folder, nothing here touches the rest of your subscription.

**What to do.**

1. Sign in to the Azure portal at `portal.azure.com` with your own account.
2. In the search bar, type **Resource groups** and open it.
3. Click **+ Create**.
4. Subscription: your subscription.
5. Resource group name: `rg-lab05-gov-<yourname>`
6. Region: **Central US**
7. Click **Review + create**, then **Create**.

**What you should see.** A notification that the resource group was created, and `rg-lab05-gov-<yourname>` in your list of resource groups. The region you pick is where Azure keeps the group's own record. It does not force the resources inside the group to be in that region.

![The Create a resource group form with the name rg-lab05-gov-demarcus and the region Central US](images/01-resource-group-form.png)

![The Resource groups list showing rg-lab05-gov-demarcus in Central US](images/02-resource-group-list.png)

## Step 2: Create the test user

**What this step does.** It creates the Junior Developer, a pretend new hire. This is the Identify function: before you grant any access, you know who the person is. A new account starts with no access to anything.

**What to do.**

1. In the search bar, type **Microsoft Entra ID** and open it.
2. In the left menu, click **Users**.
3. Click **+ New user**, then **Create new user**.
4. User principal name: `junior-dev-<yourname>`. Azure adds your tenant's domain after it.
5. Display name: `Junior Developer`
6. Under **Password**, turn off **Auto-generate password** and type a password you will remember. You need it in Step 4.
7. Click **Review + create**, then **Create**.

**What you should see.** The new user appears in the Users list. This user exists only inside your tenant. It cannot sign in to anything outside it. A new account can do nothing in Azure until someone grants it access.

![The Create new user form with the user principal name junior-dev-demarcus, the display name Junior Developer, and the password and domain hidden](images/03-create-user.png)

![The Users list showing Demarcus Miller and Junior Developer, both type Member](images/04-users-list.png)

## Step 3: Give the user the Reader role on the resource group

**What this step does.** It gives the Junior Developer view-only access, and only inside this one resource group. This is a Protect control. Azure denies by default, so until you assign a role the user can see nothing at all.

**What to do.**

1. Open **Resource groups** and click `rg-lab05-gov-<yourname>`.
2. In the left menu, click **Access control (IAM)**.
3. Click **+ Add**, then **Add role assignment**.
4. On the **Role** tab, search for **Reader**, select it, and click **Next**.
5. On the **Members** tab, click **+ Select members**, search for `Junior Developer`, select the user, and click **Select**.
6. Click **Review + assign**, then **Review + assign** again.

Now check it from the command line:

```powershell
az role assignment list -g rg-lab05-gov-<yourname> -o table
```

**What you should see.** Under **Role assignments** in the portal, Junior Developer is listed under Reader, and the scope column says **This resource**, which means this resource group. Your own Owner role shows **Subscription (Inherited)**, because it comes from the subscription level and not from this group. The command prints one row: the Junior Developer, Reader, with the resource group as its scope. It does not list your own Owner role, because that is inherited from the subscription and the command shows only what is assigned directly on the group.

![The Role assignments tab with Junior Developer under Reader at the scope This resource, and the Owner assignments inherited from the subscription](images/05-role-assignments.png)

![az role assignment list printing one row, junior-dev-demarcus with the role Reader at the resource group scope, with the tenant domain and subscription ID hidden](images/10-cli-role-assignment.png)

## Step 4: Test the Reader role

**What this step does.** It proves the control works. A control you have not tested is a control you cannot trust.

**What to do.**

1. Open a new private browser window.
2. Go to `portal.azure.com` and sign in as `junior-dev-<yourname>@<yourtenant>.onmicrosoft.com`, using the password from Step 2.
3. Azure walks you through two extra screens on the first sign-in. Complete them.
4. Open **Resource groups**. You should see only `rg-lab05-gov-<yourname>`.
5. Open that resource group and click **+ Create**.
6. Search for **Storage account** and click **Create**.
7. Choose any storage account name (lowercase letters and numbers only, 3 to 24 characters, unique across Azure), make sure **Region** is set to Central US, and click **Review + create**. If you leave the name or the region empty, you get an ordinary form error about the missing field. That is not the permission test.

**What you should see.** The first sign-in has two extra screens. Azure makes you change the password you set, because it is only temporary, and then asks you to install Microsoft Authenticator on a phone. I set it up on my phone.

![The Update your password screen on the first sign-in, with the sign-in name hidden](images/06-first-signin-password-update.png)

![The Install Microsoft Authenticator screen, with the sign-in name hidden](images/07-authenticator-prompt.png)

The Resource groups list shows only `rg-lab05-gov-<yourname>`. The Reader role is scoped to that one group, so nothing else in the subscription is visible.

![The Resource groups list as the Junior Developer, showing only rg-lab05-gov-demarcus](images/08-reader-sees-one-group.png)

When you click **Review + create** with the form filled in, a red banner says **Validation failed. View error details.** Click it. The error code is `AuthorizationFailed`. The message says the Junior Developer does not have authorization to perform `Microsoft.Resources/deployments/validate/action` over the resource group. The Reader role could not even ask Azure to check the deployment. That is the correct result. Close the private window and go back to your own.

![The Error details panel with the error code AuthorizationFailed, with the sign-in name, object ID and subscription ID hidden](images/09-reader-authorization-failed.png)

## Step 5: Assign the virtual machine size policy

**What this step does.** It blocks every virtual machine size except two approved ones. RBAC controls who can act. Policy controls what can be deployed, and it applies to everyone. Even your own Owner account will be blocked.

**What to do.**

1. In the search bar, type **Policy** and open the Policy service.
2. Under **Authoring** in the left menu, click **Assignments**.
3. Click **Assign policy**.
4. On the **Basics** tab, next to **Scope**, click the **...** button. Select your subscription, then `rg-lab05-gov-<yourname>` as the resource group, and click **Select**.
5. Next to **Policy definition**, click the **...** button, search for `Allowed virtual machine size SKUs`, select it, and click **Add**.
6. Assignment name: `Restrict-VM-Sizes`

Check the **Scope** box before you go on. It must read the subscription name followed by the resource group, such as `Azure subscription 1/rg-lab05-gov-<yourname>`. If it shows only the subscription, the policy would cover every resource group in the subscription and not just this lab. The **Version** box shows `1.*.*`. Leave it as it is.

![The Basics tab with the scope Azure subscription 1/rg-lab05-gov-demarcus, the definition Allowed virtual machine size SKUs, and the assignment name Restrict-VM-Sizes](images/11-policy-basics.png)

7. Click **Next** to open the **Parameters** tab.
8. Turn off **Only show parameters that need input or review**.
9. Under **Azure VM SKU**, open the dropdown, type `D2s` in the **Filter** box, and select `Standard_D2s_v3` and `Standard_D2s_v5`. Check the spelling. `Standard_D2` and `Standard_D2_v3`, without the **s**, are different sizes. This is an allow-list. Only the sizes you pick are permitted, so any other size will be blocked.

![The Parameters tab with the Azure VM SKU box showing 2 selected](images/12-policy-parameters.png)

The size you can deploy depends on your subscription and region. Lab 02 and this lab both found that `Standard_B1s` was not available for me in Central US, so I allowed two D-series sizes that I know I can deploy. Choose sizes that work for you.

10. Click **Review + create**, then **Create**.

Check it from the command line:

```powershell
az policy assignment list -g rg-lab05-gov-<yourname> -o table
```

**What you should see.** `Restrict-VM-Sizes` listed under **Assignments**, with a scope that reads the subscription name followed by your resource group. You may also see an `ASC Default` assignment. It was already in the subscription, so ignore it.

![The Policy Assignments list showing Restrict-VM-Sizes at the resource group scope, as a Policy](images/14-policy-assignments-list.png)

The command prints one row: the display name `Restrict-VM-Sizes`, enforcement mode `Default`, definition version `1.*.*`, and a scope that ends in `resourcegroups/rg-lab05-gov-<yourname>`.

![az policy assignment list printing one row for Restrict-VM-Sizes with the subscription ID hidden](images/13-cli-policy-assignment.png)

A new policy assignment can take time to start working. I did not time it.

## Step 6: Test the policy

**What this step does.** It proves the policy catches a violation and also lets a permitted size through. Test both directions.

**What to do.**

1. Open `rg-lab05-gov-<yourname>`.
2. Click **+ Create**, search for **Virtual machine**, and click **Create**.
3. On the **Basics** tab, check that **Resource group** says `rg-lab05-gov-<yourname>`. If you start from the Marketplace or the Virtual machines page instead, the portal fills in its own default group, and the policy does not cover it. Then type any name, such as `vm-policy-test`, and choose any image.
4. For **Size**, click **See all sizes** and select `Standard_D4s_v3`, which is not on the allowed list.
5. Click **Review + create**. Do not click Create.

**What you should see.** A red **Validation failed** banner. Click **View error details**. The error code is `RequestDisallowedByPolicy`, and the message says the resource was disallowed by policy and names `Restrict-VM-Sizes`. If validation passes, check that the resource group on the Basics tab is the lab group. If it is, the policy may not have finished starting, so wait 15 minutes and try again.

![The Basics tab with the resource group rg-lab05-gov-demarcus, the name vm-policy-test and the region Central US](images/15-vm-basics-lab-group.png)

![The Size box showing Standard_D4s_v3 with 4 vcpus and an estimate of 308.06 dollars a month](images/16-vm-size-too-large.png)

![The Review + create page with a red Validation failed banner and the Error details panel showing RequestDisallowedByPolicy and Restrict-VM-Sizes](images/17-vm-blocked-by-policy.png)

The portal estimated that size at about $308 a month, which is the kind of cost the policy keeps out.

Now go back to **Basics**, change the size to `Standard_D2s_v3`, and click **Review + create** again. This time validation should pass. There is no red banner, and the **Create** button turns blue. Do not click it. You do not need to deploy anything. Close the page without creating the virtual machine.

![The Review + create page for Standard_D2s_v3 in rg-lab05-gov-demarcus with no error banner and the Create button enabled](images/18-vm-allowed-size-passes.png)

In my run, a size that was blocked before I changed the allow-list passed after I changed it, so the policy follows the list you give it. You can change the list later. Open **Policy**, then **Assignments**, then `Restrict-VM-Sizes`, then **Edit assignment**, and change the **Azure VM SKU** box on the **Parameters** tab.

## Step 7: Create a budget

**What this step does.** It sets a monthly spending limit with two alerts. This is a Detect control. A budget does not stop spending, delete anything, or turn anything off. It sends an email. What you do with the email is up to you.

**What to do.**

1. Open `rg-lab05-gov-<yourname>`.
2. In the left menu, find **Budgets** under **Cost Management**. If you do not see it, search for **Budgets** in the left menu search box.
3. Click **+ Add**.
4. Name: `Monthly-Lab-Budget`
5. Reset period: **Monthly**. The budget starts over on the first of each month.
6. Creation date: the portal locks this to the first day of the current month. Set the expiration date to one year after it.
7. Budget amount: `50`

![The Create budget form with the scope rg-lab05-gov-demarcus, the name Monthly-Lab-Budget, the reset period Monthly, an expiration one year after the creation date, and the amount 50](images/19-budget-details.png)

8. Click **Next**.
9. First alert: type **Actual**, **80** percent of the budget.
10. Click **+ Add alert condition**. Second alert: type **Forecasted**, **100** percent of the budget.
11. Under **Alert recipients**, enter your own email address.
12. Click **Create**.

**What you should see.** `Monthly-Lab-Budget` listed under **Budgets** with a $50 limit. The 80 percent Actual alert fires when you have really spent $40. The 100 percent Forecasted alert fires early, when Azure projects from your current spending rate that you will go over $50 before the month ends.

![The Budgets list showing Monthly-Lab-Budget at the resource group scope, reset monthly, with a $50 budget, $0.00 evaluated spend and 0.00 percent progress](images/20-budget-list.png)

My resource group had nothing in it, so the list shows $0.00 spent and 0.00 percent progress.

**A red message at the recipient field.** When I typed my email address in the **Alert recipients** box, a red message said `Unique email address is required.` I tried two different email addresses and the message stayed both times. **Create** still worked. I do not know why the message appears.

Because of that, open the budget after you create it and check that it saved. Click `Monthly-Lab-Budget` in the Budgets list and look at **Budget alerts** and **Alert recipients (email)**. Mine showed both alerts and my email address (covered in the screenshot).

![The opened budget showing Actual cost 80 percent at $40, Forecasted cost 100 percent at $50, action group None, and the alert recipient email covered](images/21-budget-alerts-saved.png)

The action group column says **None**. The alerts go out as email only. They do not start any automated action.

What the budget does and does not do:

| It does | It does not |
|---|---|
| Watch spending against $50 for this resource group | Stop, pause or delete any resource |
| Email you when actual spend reaches $40 | Shrink or reduce any resource |
| Email you when forecast spend goes over $50 | Block new resources from being created |
| Reset on the first of each month | Take any action without you |

The budget is a smoke detector. It tells you there is a fire, and you still have to act.

## How the three controls work together

| Situation | What catches it |
|---|---|
| A junior developer tries to delete a database. | RBAC. Delete is a write action, and Reader cannot write. |
| An engineer picks a 32-core virtual machine by mistake. | Azure Policy. The Deny effect blocks it at validation, before any cost. |
| Someone leaves a resource running over a long weekend. | The budget alert, when spend crosses 80 percent. |
| An attacker uses a stolen account to start virtual machines for crypto mining. | The policy blocks expensive sizes. If the attacker uses allowed sizes, the budget alert fires on the spending jump. |

## Step 8: Clean up

**What this step does.** It removes everything this lab created, so no unused identity or resource is left behind.

**What to do.**

1. Open `rg-lab05-gov-<yourname>`, click **Delete resource group**, type the name to confirm, and click **Delete**. This also removes the role assignment, the policy assignment and the budget, because they are attached to this resource group.
2. Open **Microsoft Entra ID**, then **Users**, search for `junior-dev-<yourname>`, open the user, and click **Delete**. An unused account is an unused way in.
3. Check it:

```powershell
az group exists -n rg-lab05-gov-<yourname>
```

**What you should see.** The command prints `false`, the resource group is gone from the portal list, and the Junior Developer is gone from the Users list.

![The Azure notifications panel showing Deleted resource group rg-lab05-gov-demarcus, above the earlier Budget was created and Updating policy assignment succeeded notifications](images/22-clean-up-resource-group-deleted.png)

The deleted resource group is the first notification. The budget and the policy assignment notifications below it belonged to that group.

![The Microsoft Entra ID Users list showing one user found after Junior Developer was deleted, with the user principal name covered](images/23-clean-up-user-deleted.png)

The Users list went from two users to one. The resource group and the user are separate deletions. The resource group lives in your subscription. The user lives in your Microsoft Entra ID directory, so deleting the group does not delete the user.

![PowerShell showing az group exists -n rg-lab05-gov-demarcus printing false](images/24-clean-up-group-exists-false.png)

## Troubleshooting

| Problem | What to check |
|---|---|
| Junior Developer can still create resources | The Reader role was probably assigned at the wrong scope. Open `rg-lab05-gov-<yourname>`, then **Access control (IAM)**, then **Role assignments**, and confirm the assignment is listed there. |
| Policy does not block `Standard_D4s_v3` | First check the resource group on the Basics tab of the virtual machine form. If you started from the Marketplace, the portal may have filled in a different group, which the policy does not cover. Then wait 15 minutes, since a new assignment takes time to start working, and try again. Finally check **Policy**, then **Assignments**, and confirm the scope is your resource group. |
| A size in the list is marked unavailable, or `Standard_B1s` is missing | Sizes depend on your subscription and region. Pick sizes you can deploy, and use those in the allow-list. |
| `Allowed virtual machine size SKUs` is not found | Search for `virtual machine size` without quotes. The name may differ slightly. |
| **Budgets** is missing from the resource group menu | Search for **Cost Management + Billing** and open **Budgets** from there. |
| A red message says `Unique email address is required.` at the alert recipient | I saw it with two different email addresses, and **Create** still worked. I do not know the cause. Open the budget afterward and confirm the alerts and the recipient are listed under **Budget alerts**. |
| Budget creation fails with a permissions error | Your account needs the Owner role or the Cost Management Contributor role on the subscription. |
| The storage account form says `Validation failed` and names the field Region | You left the name or the region empty. Fill them in and click **Review + create** again. That error is about the form, not about permissions. |
| The private window asks you to change the password or set up an authenticator app | On the first sign-in Azure forces a password change and then asks for multi-factor authentication. Complete both. |

## What this lab teaches

- **Deny by default.** A new user has no access until you give some. The Junior Developer could sign in and see one resource group, and nothing more, until the Reader role was assigned to that group.
- **Scope decides reach.** The Reader role at the resource group let the user see only that group. The policy assigned to the same group covered only that group. A virtual machine form pointed at a different group passed validation, so always check the resource group and the scope.
- **Reader can look, not change.** Even creating a storage account failed at **Review + create** with `AuthorizationFailed`, because Reader cannot run the validate action that comes before a deployment.
- **Policy is a guardrail, and it applies to Owners too.** `Standard_D4s_v3` was blocked with `RequestDisallowedByPolicy` while `Standard_D2s_v3` passed, for the same signed-in Owner. RBAC answers who may do something. Policy answers what is allowed at all.
- **Check the exact name.** `Standard_D2`, `Standard_D2_v3` and `Standard_D2s_v3` are three different sizes. Filter the list and read the box you ticked.
- **Available sizes depend on your subscription and region.** `Standard_B1s` was not available here, so the allow-list used sizes that could be deployed.
- **A policy change takes time, and Deny only acts when a resource is created or updated.** Wait before testing. It does not delete what already exists.
- **A budget is a smoke detector.** It emails you at $40 of actual spend and when the forecast goes over $50. It does not stop, shrink or delete anything. Open the budget afterward to confirm the alerts and the recipient saved.
- **The three controls cover different failures.** RBAC limits who can act, Policy limits what can be built, and the budget tells you when spending moves.
- **Clean up includes identities.** Deleting the resource group removed the role assignment, the policy assignment and the budget. The Junior Developer lives in Microsoft Entra ID and had to be deleted separately.
