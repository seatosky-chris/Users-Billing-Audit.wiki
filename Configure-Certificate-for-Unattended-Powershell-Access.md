If you have MFA enabled you cannot use the normal email/password authentication for the O365 cmdlets. Regardless, storing those in plain text isn't a great idea. This generates a certificate so that unattended authentication can be securely setup for scripts. The permissions included here will give access to the "Connect-AzureAD" and "Connect-ExchangeOnline" cmdlet's. 

The values here have been set for creating an account for the User Audit Billing script, but you can tweak them as required for other services.

Note: Most of this follows this guide from Microsoft: https://docs.microsoft.com/en-us/powershell/exchange/app-only-auth-powershell-v2?view=exchange-ps
It differs primarily in the Certificate setup as their instructions did not seem to work properly.

**Prerequisites**
* Ensure the **ExchangeOnlineManagement** module is version 2.0.3 or above. (`Import-Module ExchangeOnlineManagement; Get-Module ExchangeOnlineManagement` to get the version, `Update-Module ExchangeOnlineManagement` to update it if necessary)

## Setup Instructions
1. Login to the customers Azure AD tenant (using their admin account, not delegated admin).
    https://portal.azure.com
2. Navigate to "Azure Active Directory" and then "App registrations" on the left-hand side.
    Or: https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps
3. Click "New Registration" at the top left.
    * Call it "UserAudit" .
    * Select the "Accounts in this organizational directory only (Org - Single Tenant)" option.
    * Click "Register".
    (This App is the entry point to the cmdlets because it creates a service account called a service principal to perform administrative actions. You will authenticate via this app.)

    ![Register an application](https://user-images.githubusercontent.com/22362786/128407967-cafbb580-8252-41eb-87f7-c2fbc5dd39ff.png)
4. Navigate to "Manifest" on the left-hand side (at the bottom).

    On the Manifest page that opens, find the requiredResourceAccessentry (on or around line 44).

    Modify the resourceAppId, resourceAccess, id, and type values as shown in the following code snippet (use these exact values):
    ```
    "requiredResourceAccess": [
       {
          "resourceAppId": "00000002-0000-0ff1-ce00-000000000000",
          "resourceAccess": [
             {
                "id": "dc50a0fb-09a3-484d-be87-e023b12c6440",
                "type": "Role"
             }
          ]
       }
    ],
    ```

    When you're finished, click **Save**.

5. On the left-hand side choose "API Permissions".

    On the API Permissions page that opens, do the following steps:
    1. **API / Permissions name**: Verify the value **Exchange.ManageAsApp** is shown.
    2. **Add additional permissions**: If this organization uses Azure, choose **Add a permission > Microsoft Graph > Application Permissions** then search for and add the following additional 2 permissions:
        1. User.Read.All
        2. AuditLog.Read.All
    3. **Status:** The current incorrect value is **Not granted for <Organization>**, and this value needs to be changed.
        ![APIPermissions-NotGranted](https://user-images.githubusercontent.com/22362786/128408031-6a751bdb-768b-4dfd-a888-ea153dec41b7.png)
        Select **Grant admin consent for <Organization>**, read the confirmation dialog that opens, and then click **Yes**.
        
        The **Status** value should now be **Granted for <Organization>**.
        ![APIPermissions-Granted](https://user-images.githubusercontent.com/22362786/128408069-5dfe1349-b1a1-41fb-84f0-03137e48d69e.png)

6. Navigate back to the tenant's "Azure Active Directory" page where you originally viewed the "App registrations". 

    On the left-hand side, choose "Roles and administrators". 

7. Search for **Exchange administrator** in the list. Click on it (the name, not the checkbox). 
    Choose "Add assignments" at the top then search for the "UserAudit" app and **Add** it.
    The account now has full access to the Exchange cmdlets.

    Now go back a page to the "Roles and administrators" page once more. Search for **Directory readers**. Add the "UserAudit" account here as well like you did above.
    The account will now have read access to the AzureAD cmdlets.

8. We will now generate a certificate and assign it to the app.

    Connect to the server or device you want to give unattended access to. Run the following cmd in an elevated powershell command prompt:
    `New-SelfSignedCertificate -Subject “User Audit” -CertStoreLocation “cert:\LocalMachine\My” -KeySpec KeyExchange -FriendlyName “For User Audit Exchange API”`

    If using an older server (2012 R2 and below) some of the above parameters won't work. You can use the following commands instead:`[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12`
    `Install-Module -Name PSPKI; Import-Module PSPKI`
    `New-SelfSignedCertificateEx -Subject "CN=User Audit" -FriendlyName "For User Audit Exchange API" -StoreLocation "LocalMachine" -Exportable`

    If you are setting the User Audit up for use with **Azure**, use the 2nd command to generate the cert. I have no been able to determine why, but the standard way of generating the cert won't work with it.

9. Open the "Manage Computer Certificates" tool on the device (search for **computer certificates**). Look for the newly created certificate under "Personal > Certificates". You should see the "User Audit" certificate you just created here.

    Click on the certificate then in the taskbar at the top choose "Action > All Tasks > Export...". Go through the wizard to export the key and choose to not export the private key. Save it in **DER encoded binary** format.

    Save the cer file wherever, I use the C:\seatosky\certs folder.

10. Now navigate back to the Azure portal > Azure Active Directory > App registrations and find the UserAudit app you created earlier. Select it to load its overview.

    On the left-hand nav bar, choose "Certificates & secrets". Click on "Upload certificate" then find your new ".cer" file and upload it.


## Setup Complete. Required Values
After you have uploaded the certificate you are done and everything should be setup for unattended access. You will need a few values though for the cmdlets:

* The AppID of the application you created. You can get this from the application's overview page under "Application (client) ID". This is needed for both the Exchange (AppID param) and Azure (ApplicationId param) cmdlets. 
    ![AppID](https://user-images.githubusercontent.com/22362786/128408088-2b28ebf3-e584-4f2f-b9cb-6580a9b8226c.png)
* The TenantID of the customer. You can get this from the application's overview page as well, under "Directory (tenant) ID" (found a couple lines below the Application ID). This is needed only for the Azure cmdlet (TenantId param).
* The service domain for your tenant. This looks something like "tenant.onmicrosoft.com". You can generally get this from the email address you logged in to the tenant with (everything after @). That said, be sure to use the "onmicrosoft.com" address. If the login email doesn't match this, you can also get it from the O365 Admin Domain Settings page. This is needed only for the Exchange cmdlet (Organization param).
* Lastly you will need the Certificate's thumbprint. On the server containing the new certificate, run the following command in an elevated powershell command prompt: `Get-ChildItem -path ‘Cert:\*’ -Recurse |where {$_.Subject -like ‘*User Audit*’}`
Copy the Thumbprint that is shown. This is required for both the Exchange and Azure cmdlets (CertificateThumbprint param).