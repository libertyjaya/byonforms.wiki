## Form Setting

For setting the form can be done with several conditions : 
1. When the form hasn't been published.
   > When the form has not been published, to set the form, click the **"Publish"** button in the form design, then select **"Settings"** and you will enter the settings page.
2. If form has been published.
   > If the form has been published, you can click the **“Settings”** button to set the form, then you will enter the settings page.

***

Here's what we can set in the form design :
1. **Form Name**
    > - Form Name : The form name will be automatically formed by the application.
    > - Form Description : Form Description is a text box that we can add as a description of the form created.
    > - Categories : Form categories in the form of token boxes, it is used to group forms based on their categories. The list of category names that appear is based on the categories that have been inputted in the **Manage Category**.
2. **Data Control**
   * Radio Button Data Source 
     > - Form : The form created is a form that can receive data.
     > - View Only : The form is read onlyand all the controls that will appear on the form design are based on the form we select in the "Linked Form" combo box.
   * Switch box Start Receiving Data
   * Switch box Archieve this form
   * Switch box Allow chat inside form
   * Document print
     > - No document print
     > - Current layout
     > - Other layout
3. **Document Flow**
   * Submisson
     > Who can submit the form :
     > - Public : Everyone can submit the form.
     > - All User : Only registered users in the account can submit.
     > - Selected groups or users : You can input username or user group for this authority.
   * Approval 
     > - Require hierarchical approval : Hierarchy based on N+1 settings in manage user.
     > - Require approval by level : Maximum approval settings of 5 levels and each level can be set for its editable control.
   * Release
     > Who can see the list form :
     > - Public : Everyone can see.
     > - All User : Only registered users in the account.
     > - Selected groups or users : You can input username or user group for this authority.
   * Process Validation :
     > - Can be edited for validation process in the status "On Process" (checking whether they are appropriate or not).
     > - Maximum process validation settings of 5 levels and each be set for its editable control.
   * Archive
     > - Token box Archiver List : Input username which will have archive form authority
     > - Switch button Auto Archive : The form automatically enters archive status after submission if the form does not have approval.
     > - Switch button Allow to reopen (reopen the archived form).
4. **Dashboard Charts**
5. **Form Dependencies**
6. **Events Handling**