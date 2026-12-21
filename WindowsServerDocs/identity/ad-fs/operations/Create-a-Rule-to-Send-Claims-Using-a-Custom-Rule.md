---
description: "Learn more about: Create a Rule to Send Claims Using a Custom Rule"
title: Create a Rule to Send Claims Using a Custom Rule
ms.date: 02/13/2024
ms.topic: how-to
ai-usage: ai-assisted
---

# Create a Rule to Send Claims Using a Custom Rule


By using the **Send Claims Using a Custom Rule** template in Active Directory Federation Services (AD FS), you can create custom claim rules for situation in which a standard rule template does not satisfy the requirements of your organization. Custom claim rules are written in the claim rule language and must then be copied into the **Custom rule** text box before they can be used in a rule set. For information about constructing the syntax for an advanced rule, see [The Role of the Claim Rule Language](../../ad-fs/technical-reference/The-Role-of-the-Claim-Rule-Language.md).

You can use the following procedure to create a claim rule by using the AD FS Management snap\-in.

Membership in **Administrators**, or equivalent, on the local computer is the minimum requirement to complete this procedure.  Review details about using the appropriate accounts and group memberships at [Local and Domain Default Groups](/previous-versions/orphan-topics/ws.10/dd728026(v=ws.10)).



## To create a rule to pass through or filter an incoming claim on a Relying Party Trust in Windows Server 2016

1.  In Server Manager, select **Tools**, and then select **AD FS Management**.

2.  In the console tree, under **AD FS**, select **Relying Party Trusts**.
:::image type="content" source="media/Create-a-Rule-to-Pass-Through-or-Filter-an-Incoming-Claim/claimrule9.PNG" alt-text="Screenshot of AD FS Management with Relying Party Trusts highlighted in the console tree.":::

3.  Open the shortcut menu for the selected trust, and then select **Edit Claim Issuance Policy**.
:::image type="content" source="media/Create-a-Rule-to-Pass-Through-or-Filter-an-Incoming-Claim/claimrule10.PNG" alt-text="Screenshot of AD FS Management with Edit Claim Issuance Policy highlighted for the selected relying party trust.":::

4.  In the **Edit Claim Issuance Policy** dialog box, under **Issuance Transform Rules** select **Add Rule** to start the rule wizard.
:::image type="content" source="media/Create-a-Rule-to-Pass-Through-or-Filter-an-Incoming-Claim/claimrule11.PNG" alt-text="Screenshot of the Edit Claim Issuance Policy dialog box with the Add Rule button available.":::

5.  On the **Select Rule Template** page, under **Claim rule template**, select **Send Claims Using a Custom Rule** from the list, and then select **Next**.
:::image type="content" source="media/Create-a-Rule-to-Send-Claims-Using-a-Custom-Rule/custom3.PNG" alt-text="Screenshot of the AD FS Select Rule Template page for a Windows Server 2016 relying party trust with Send Claims Using a Custom Rule selected.":::

6.  On the **Configure Rule** page, under **Claim rule name**, type the display name for this rule. Under **Custom rule**, type or paste the claim rule language syntax that you want for this rule.
:::image type="content" source="media/Create-a-Rule-to-Send-Claims-Using-a-Custom-Rule/custom4.PNG" alt-text="Screenshot of the AD FS Configure Rule page for a Windows Server 2016 relying party trust with empty Claim rule name and Custom rule fields.":::

7.  Select **Finish**.

8.  In the **Edit Claim Rules** dialog box, select **OK** to save the rule.

## To create a rule to pass through or filter an incoming claim on a Claims Provider Trust in Windows Server 2016

1.  In Server Manager, select **Tools**, and then select **AD FS Management**.

2.  In the console tree, under **AD FS**, select **Claims Provider Trusts**.
:::image type="content" source="media/Create-a-Rule-to-Pass-Through-or-Filter-an-Incoming-Claim/claimrule1.PNG" alt-text="Screenshot of AD FS Management with Claims Provider Trusts highlighted in the console tree.":::

3.  Open the shortcut menu for the selected trust, and then select **Edit Claim Rules**.
:::image type="content" source="media/Create-a-Rule-to-Pass-Through-or-Filter-an-Incoming-Claim/claimrule2.PNG" alt-text="Screenshot of AD FS Management with Edit Claim Rules highlighted for the selected claims provider trust.":::

4.  In the **Edit Claim Rules** dialog box, under **Acceptance Transform Rules** select **Add Rule** to start the rule wizard.
:::image type="content" source="media/Create-a-Rule-to-Pass-Through-or-Filter-an-Incoming-Claim/claimrule3.PNG" alt-text="Screenshot of the Edit Claim Rules dialog box with the Add Rule button highlighted on the Acceptance Transform Rules tab.":::

5.  On the **Select Rule Template** page, under **Claim rule template**, select **Send Claims Using a Custom Rule** from the list, and then select **Next**.
:::image type="content" source="media/Create-a-Rule-to-Send-Claims-Using-a-Custom-Rule/custom3.PNG" alt-text="Screenshot of the AD FS Select Rule Template page for a Windows Server 2016 claims provider trust with Send Claims Using a Custom Rule selected.":::

6.  On the **Configure Rule** page, under **Claim rule name**, type the display name for this rule. Under **Custom rule**, type or paste the claim rule language syntax that you want for this rule.
:::image type="content" source="media/Create-a-Rule-to-Send-Claims-Using-a-Custom-Rule/custom4.PNG" alt-text="Screenshot of the AD FS Configure Rule page for a Windows Server 2016 claims provider trust with empty Claim rule name and Custom rule fields.":::

7.  Select **Finish**.

8.  In the **Edit Claim Rules** dialog box, select **OK** to save the rule.



















## To create a rule to send claims by using a custom claim in Windows Server 2012 R2

1.  In Server Manager, select **Tools**, and then select **AD FS Management**.

2.  In the console tree, under **AD FS\Trust Relationships**, select either **Claims Provider Trusts** or **Relying Party Trusts**, and then, in the list, select the trust for which you want to create the rule.

3.  Open the shortcut menu for the selected trust, and then select **Edit Claim Rules**.
:::image type="content" source="media/Create-a-Rule-to-Pass-Through-or-Filter-an-Incoming-Claim/claimrule6.PNG" alt-text="Screenshot of AD FS Management in Windows Server 2012 R2 with Edit Claim Rules highlighted for the selected relying party trust.":::

4.  In the **Edit Claim Rules** dialog box, select one of the following tabs based on the trust you're editing and the rule set where you want to create the rule, and then select **Add Rule** to start the wizard for that rule set:

    -   **Acceptance Transform Rules**

    -   **Issuance Transform Rules**

    -   **Issuance Authorization Rules**

    -   **Delegation Authorization Rules**
:::image type="content" source="media/Create-a-Rule-to-Permit-All-Users/permitall5.PNG" alt-text="Screenshot of the Edit Claim Rules dialog box with the Issuance Authorization Rules tab selected and the Add Rule button available.":::

5.  On the **Select Rule Template** page, under **Claim rule template**, select **Send Claims Using a Custom Rule** from the list, and then select **Next**.
:::image type="content" source="media/Create-a-Rule-to-Send-Claims-Using-a-Custom-Rule/custom1.PNG" alt-text="Screenshot of the AD FS Select Rule Template page for a Windows Server 2012 R2 trust with Send Claims Using a Custom Rule selected.":::

6.  On the **Configure Rule** page, under **Claim rule name**, type the display name for this rule. Under **Custom rule**, type or paste the claim rule language syntax that you want for this rule.
:::image type="content" source="media/Create-a-Rule-to-Send-Claims-Using-a-Custom-Rule/custom2.PNG" alt-text="Screenshot of the AD FS Configure Rule page for a Windows Server 2012 R2 trust with empty Claim rule name and Custom rule fields.":::

7.  Select **Finish**.

8.  In the **Edit Claim Rules** dialog box, select **OK** to save the rule.

## Additional references
[Configure Claim Rules](Configure-Claim-Rules.md)

[Checklist: Creating Claim Rules for a Relying Party Trust](/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/ee913578(v=ws.11))

[Checklist: Creating Claim Rules for a Claims Provider Trust](/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/ee913564(v=ws.11))

[When to Use an Authorization Claim Rule](../../ad-fs/technical-reference/When-to-Use-an-Authorization-Claim-Rule.md)

[The Role of Claims](../../ad-fs/technical-reference/The-Role-of-Claims.md)

[The Role of Claim Rules](../../ad-fs/technical-reference/The-Role-of-Claim-Rules.md)
