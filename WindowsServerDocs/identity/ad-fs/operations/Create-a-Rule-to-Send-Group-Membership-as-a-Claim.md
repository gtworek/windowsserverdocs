---
description: "Learn more about: Create a Rule to Send Group Membership as a Claim"
title: Create a Rule to Send Group Membership as a Claim
ms.date: 02/13/2024
ms.topic: how-to
ai-usage: ai-assisted
---
# Create a Rule to Send Group Membership as a Claim

Using the Send Group Membership as a Claim rule template in Active Directory Federation Services \(AD FS\), you can create a rule that will make it possible for you to select an Active Directory security group to send as a claim. Only a single claim will be emitted from this rule, based on the group that you select. For example, you can use this rule template to create a rule that will send a group claim with a value of Admin if the user is a member of the Domain Admins security group. This rule should be used only for users in the local Active Directory domain.

You can use the following procedure to create a claim rule with the AD FS Management snap\-in.

Membership in **Administrators**, or equivalent, on the local computer is the minimum required to complete this procedure.  Review details about using the appropriate accounts and group memberships at [Local and Domain Default Groups](/previous-versions/orphan-topics/ws.10/dd728026(v=ws.10)).

## To create a rule to send group membership as a claim on a Relying Party Trust in Windows Server 2016

1.  In Server Manager, select **Tools**, and then select **AD FS Management**.

2.  In the console tree, under **AD FS**, select **Relying Party Trusts**.
:::image type="content" source="media/Create-a-Rule-to-Pass-Through-or-Filter-an-Incoming-Claim/claimrule9.PNG" alt-text="Screenshot of AD FS Management with Relying Party Trusts highlighted in the console tree.":::

3.  Open the shortcut menu for the selected trust, and then select **Edit Claim Issuance Policy**.
:::image type="content" source="media/Create-a-Rule-to-Pass-Through-or-Filter-an-Incoming-Claim/claimrule10.PNG" alt-text="Screenshot of AD FS Management with Edit Claim Issuance Policy highlighted for the selected relying party trust.":::

4.  In the **Edit Claim Issuance Policy** dialog box, under **Issuance Transform Rules** select **Add Rule** to start the rule wizard.
:::image type="content" source="media/Create-a-Rule-to-Pass-Through-or-Filter-an-Incoming-Claim/claimrule11.PNG" alt-text="Screenshot of the Edit Claim Issuance Policy dialog with Add Rule available under Issuance Transform Rules.":::

5.  On the **Select Rule Template** page, under **Claim rule template**, select **Send Group Membership as Claim** from the list, and then select **Next**.
:::image type="content" source="media/Create-a-Rule-to-Send-Group-Membership-as-a-Claim/group3.PNG" alt-text="Screenshot of the AD FS Add Transform Claim Rule Wizard for a relying party trust with Send Group Membership as a Claim selected.":::

6.   On the **Configure Rule** page under **Claim rule name** type the display name for this rule, in **User's group** select **Browse** and select a group, under **Outgoing claim type** select the desired claim type, and then under **Outgoing Claim Type** type a value.
:::image type="content" source="media/Create-a-Rule-to-Send-Group-Membership-as-a-Claim/group4.PNG" alt-text="Screenshot of the AD FS Configure Rule page for a relying party trust with fields for the rule name, user's group, claim type, and claim value.":::

7.  Select the **Finish** button.

8.  In the **Edit Claim Rules** dialog box, select **OK** to save the rule.

## To create a rule to send group membership as a claim on a Claims Provider Trust in Windows Server 2016

1.  In Server Manager, select **Tools**, and then select **AD FS Management**.

2.  In the console tree, under **AD FS**, select **Claims Provider Trusts**.
:::image type="content" source="media/Create-a-Rule-to-Pass-Through-or-Filter-an-Incoming-Claim/claimrule1.PNG" alt-text="Screenshot of AD FS Management with Claims Provider Trusts highlighted in the console tree.":::

3.  Open the shortcut menu for the selected trust, and then select **Edit Claim Rules**.
:::image type="content" source="media/Create-a-Rule-to-Pass-Through-or-Filter-an-Incoming-Claim/claimrule2.PNG" alt-text="Screenshot of AD FS Management with Edit Claim Rules highlighted for the selected claims provider trust.":::

4.  In the **Edit Claim Rules** dialog box, under **Acceptance Transform Rules** select **Add Rule** to start the rule wizard.
:::image type="content" source="media/Create-a-Rule-to-Pass-Through-or-Filter-an-Incoming-Claim/claimrule3.PNG" alt-text="Screenshot of the Edit Claim Rules dialog with Add Rule highlighted under Acceptance Transform Rules.":::

5.  On the **Select Rule Template** page, under **Claim rule template**, select **Send Group Membership as Claim** from the list, and then select **Next**.
:::image type="content" source="media/Create-a-Rule-to-Send-Group-Membership-as-a-Claim/group3.PNG" alt-text="Screenshot of the AD FS Add Transform Claim Rule Wizard for a claims provider trust with Send Group Membership as a Claim selected.":::

6.   On the **Configure Rule** page under **Claim rule name** type the display name for this rule, in **User's group** select **Browse** and select a group, under **Outgoing claim type** select the desired claim type, and then under **Outgoing Claim Type** type a value.
:::image type="content" source="media/Create-a-Rule-to-Send-Group-Membership-as-a-Claim/group4.PNG" alt-text="Screenshot of the AD FS Configure Rule page for a claims provider trust with fields for the rule name, user's group, claim type, and claim value.":::

7.  Select the **Finish** button.

8.  In the **Edit Claim Rules** dialog box, select **OK** to save the rule.





## To create a rule to send group membership as a claim in Windows Server 2012 R2

1.  In Server Manager, select **Tools**, and then select **AD FS Management**.

2.  In the console tree, under **AD FS\Trust Relationships**, select either **Claims Provider Trusts** or **Relying Party Trusts**, and then select the trust where you want to create the rule.

3.  Open the shortcut menu for the selected trust, and then select **Edit Claim Rules**.
:::image type="content" source="media/Create-a-Rule-to-Pass-Through-or-Filter-an-Incoming-Claim/claimrule6.PNG" alt-text="Screenshot of AD FS Management with Edit Claim Rules highlighted for the selected relying party trust.":::

4.  In the **Edit Claim Rules** dialog box, select the tab for the trust you're editing and the rule set where you want to create the rule, and then select **Add Rule** to start the rule wizard for that rule set:

    -   **Acceptance Transform Rules**

    -   **Issuance Transform Rules**

    -   **Issuance Authorization Rules**

    -   **Delegation Authorization Rules**
:::image type="content" source="media/Create-a-Rule-to-Permit-All-Users/permitall5.PNG" alt-text="Screenshot of the Edit Claim Rules dialog with the Issuance Authorization Rules tab selected and Add Rule available.":::

5.  On the **Select Rule Template** page, under **Claim rule template**, select **Send Group Membership as a Claim** from the list, and then select **Next**.
:::image type="content" source="media/Create-a-Rule-to-Send-Group-Membership-as-a-Claim/group1.PNG" alt-text="Screenshot of the AD FS Add Transform Claim Rule Wizard for a Windows Server 2012 R2 trust with Send Group Membership as a Claim selected.":::

6.  On the **Configure Rule** page under **Claim rule name** type the display name for this rule, in **User's group** select **Browse** and select a group, under **Outgoing claim type** select the desired claim type, and then under **Outgoing Claim Type** type a value.
:::image type="content" source="media/Create-a-Rule-to-Send-Group-Membership-as-a-Claim/group2.PNG" alt-text="Screenshot of the AD FS Configure Rule page for Windows Server 2012 R2 with the rule name, user's group, claim type, and claim value fields.":::

7.  Select **Finish**.

8.  In the **Edit Claim Rules** dialog box, select **OK** to save the rule.



## Additional references
[Configure Claim Rules](Configure-Claim-Rules.md)

[Checklist: Creating Claim Rules for a Relying Party Trust](/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/ee913578(v=ws.11))

[Checklist: Creating Claim Rules for a Claims Provider Trust](/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/ee913564(v=ws.11))

[When to Use an Authorization Claim Rule](../../ad-fs/technical-reference/When-to-Use-an-Authorization-Claim-Rule.md)

[The Role of Claims](../../ad-fs/technical-reference/The-Role-of-Claims.md)

[The Role of Claim Rules](../../ad-fs/technical-reference/The-Role-of-Claim-Rules.md)
