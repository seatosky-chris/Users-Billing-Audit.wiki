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

    ![Register an application](https://itg-prod-paperclip.s3-us-west-2.amazonaws.com/document/images/images/010/529/140/slim/RegisterApp.PNG?AWSAccessKeyId=ASIAU6BD4K4PRV4PN3NA&Expires=1627414387&Signature=SxLxuc0OleDbuKnRgHI7lZt8ofM%3D&x-amz-security-token=IQoJb3JpZ2luX2VjEFkaCXVzLXdlc3QtMiJHMEUCIQCq%2FZN9UlURKEkoFabQ6zMk%2FDE8XClqsQCZ7De%2BhwS0%2FgIgNVz%2BMyd2kwk8%2BuXGrDFSJ%2FKxy1T4PLqhOO%2BJHG9IezMq%2BgMIYhAAGgwzMzkzNzc2NzQwMTUiDKBZrrqTkPJ4fHFhzSrXA2tTAU4dF92Cyxb%2FBnsDn1%2Fk0%2BvfzZ2AJRO010VQCq90Yp%2Bjnf8KQibm1GpOX3u6BphNuKkC6hTQjKGdCoyJ3hnJ7NHTaKziUAyw0obb8nn5vLqDkNlqohixiikaVdxZvpP0bHZHbcn8arrHKjGoWUtODSuJ%2F34wfDMndX%2BiQ2nYYwtArrckpohhn1Wu5bbn2GVzIQwHyYLt81fpQ8Yi8HfdUhk%2FUCjY5CWzgWJ6hXYdiwdzSsC6ped98K6jsnZ8fH6mACDxNCwc3voJcnGTtm144i5PUimpk6IDv9nkcqd2%2BS%2F18ECqXwLanuGTtb2LStV%2BKjlEx%2B2pS3y%2B4qxCCqNW%2F6VY%2F865n0JfoUhPPeYGIpXGM4TM0TemCibVn11%2FzEgr3Cx2jRtXdPLlHSK0TJ6huLPGwTkSoH6iRXcNbZggvPUSevWMYNxFa%2FQMUTHqt66rbZsyDnBX2iPwQ7vjknVdNHQmPAyD8d1%2BL4hW8X2sKow8MMkL5k93XLc0c2X24VPTM9FJPOY0n8FWtUZGNIGM9EPX%2FKM0ibh5loXoqnE6uFS%2FITHE5eqpqJRqtda1GRf8V4V%2F4F7b56A91fPfxMQd7mJ7Qzz8T35L3F7WtU1ar3rbGY2iqzD%2B%2FICIBjqlAUyPh5gmwV8ZJ6tOekK1AZylesFG9W9GPWbQrbvnmIhVgLtxO59SUqvCoNRdSxiEV6MmCCEVFod1i8KzgBwn3gP%2BleDU2eWrznl2tPr7HVIoWqXkQM%2FOGuxKf4wZ4sunUStaLF1isacTRy8REHfQtCY5aUeDTy6vN3Zce0o6HWvKHasPcFy1FHSutUtaOMf7%2FIicVDeFTVtR%2B8qorUyjA986ZsIWPw%3D%3D)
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
    2. **Status:** The current incorrect value is **Not granted for <Organization>**, and this value needs to be changed.
        ![](https://itg-prod-paperclip.s3-us-west-2.amazonaws.com/document/images/images/010/529/316/slim/base64.txt?AWSAccessKeyId=ASIAU6BD4K4PZTEUS6H2&Expires=1627417534&Signature=ZOJWxuqiRyCNrskhoRnfbXHAP4g%3D&x-amz-security-token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJGMEQCIDQ6PiBNGBdPj8VigOZfJG9ZblxwOQ%2B5xak%2F9uVGnMceAiBLQECloQMfpu31yuT7Cm9nnp9FOcjD8JIqmJq0N%2BzYwCr6AwhkEAAaDDMzOTM3NzY3NDAxNSIMrg5wh5278%2F9mU2QxKtcDLOQ%2BrtGoKUavY9ofMF7fPlJ3xgZFXiat1DCIcgj6RBzOBx1%2Fl20oMQ3gTTPgFDi5tnJkyl4MDYf1NdwFapEhnaTgfn7BKfxPgrsyOygm2gQ6njMstdjYprkOFmBg46Z1yiePw66Y27JtLTWbVXv7ne5DTJ1coFjZ6rH1wJPULH8J4G%2F4T4cZLaLNqIjPvloJYew7kBolyZwK4zlhvr9p%2FyTEHaXFQS%2Fbqy9ktkdN5LjelFyWKsDyZiiRhygSJ%2FqKb7Sf0D5w93LAkBaBHs3A6uy2eKCjK6qRH58F0AKUoYMlBsbIQUoDkBwLTRqWUupnTDNfcAHqebB3z8zRCtYZPBYIWuswNa9FVxM5ehCINOf9KYPDwVs86HEHK7M5FJWgX7TpO3hQIE4zGly6X%2FaqDmFhgBAxtXmkwJUEySYd1sTmre8Svfl9Z1t%2B5ubWQDRLB3bbXV1KQGQWfc5NE0jT%2B4ICfwtdhmCElleprtYQ2bgYMgdE0gweNt7ft%2Bk6ydob%2FKNM5yydY8DBUvFRb3ZFSkX4JZ%2Bd1aAp3RNrxdZLt1fV9MXnQx7sdU%2FiJUzPDn8SunyNjozD9cpnUDiVQmGcZWNjSAs7iq5yiZFu%2BB8G4D9Hvsx1qnLxMKqvgYgGOqYB6UkhCQNEiCIbBwsu40kMLTeEqQhA%2BBBZKmVBOZKMvMCVSxGtS9L8rTAyn6GWwV0sOPiVHYIvAYY6i8%2BfS8nLzoM9hDxwl%2BHZCym28sTiDKcAQOKJ%2Fcb2s%2BUIX7snB9wKjhgh7AEr8EgU%2BkcDsBh2FBoQ9V3ulv%2BmqG5v5GGPYd1tIBjiZdAeSw0YcLYFO%2BKNcnpI2zP3fnQ1Pbd1QqwuPry5YwqifQ%3D%3D)
        Select **Grant admin consent for <Organization>**, read the confirmation dialog that opens, and then click **Yes**.
        
        The **Status** value should now be **Granted for <Organization>**.
        ![](https://itg-prod-paperclip.s3-us-west-2.amazonaws.com/document/images/images/010/529/322/slim/base64.txt?AWSAccessKeyId=ASIAU6BD4K4PZTEUS6H2&Expires=1627417583&Signature=aSEy6l4CYlBu6bwaE4NrV1%2BdPtI%3D&x-amz-security-token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJGMEQCIDQ6PiBNGBdPj8VigOZfJG9ZblxwOQ%2B5xak%2F9uVGnMceAiBLQECloQMfpu31yuT7Cm9nnp9FOcjD8JIqmJq0N%2BzYwCr6AwhkEAAaDDMzOTM3NzY3NDAxNSIMrg5wh5278%2F9mU2QxKtcDLOQ%2BrtGoKUavY9ofMF7fPlJ3xgZFXiat1DCIcgj6RBzOBx1%2Fl20oMQ3gTTPgFDi5tnJkyl4MDYf1NdwFapEhnaTgfn7BKfxPgrsyOygm2gQ6njMstdjYprkOFmBg46Z1yiePw66Y27JtLTWbVXv7ne5DTJ1coFjZ6rH1wJPULH8J4G%2F4T4cZLaLNqIjPvloJYew7kBolyZwK4zlhvr9p%2FyTEHaXFQS%2Fbqy9ktkdN5LjelFyWKsDyZiiRhygSJ%2FqKb7Sf0D5w93LAkBaBHs3A6uy2eKCjK6qRH58F0AKUoYMlBsbIQUoDkBwLTRqWUupnTDNfcAHqebB3z8zRCtYZPBYIWuswNa9FVxM5ehCINOf9KYPDwVs86HEHK7M5FJWgX7TpO3hQIE4zGly6X%2FaqDmFhgBAxtXmkwJUEySYd1sTmre8Svfl9Z1t%2B5ubWQDRLB3bbXV1KQGQWfc5NE0jT%2B4ICfwtdhmCElleprtYQ2bgYMgdE0gweNt7ft%2Bk6ydob%2FKNM5yydY8DBUvFRb3ZFSkX4JZ%2Bd1aAp3RNrxdZLt1fV9MXnQx7sdU%2FiJUzPDn8SunyNjozD9cpnUDiVQmGcZWNjSAs7iq5yiZFu%2BB8G4D9Hvsx1qnLxMKqvgYgGOqYB6UkhCQNEiCIbBwsu40kMLTeEqQhA%2BBBZKmVBOZKMvMCVSxGtS9L8rTAyn6GWwV0sOPiVHYIvAYY6i8%2BfS8nLzoM9hDxwl%2BHZCym28sTiDKcAQOKJ%2Fcb2s%2BUIX7snB9wKjhgh7AEr8EgU%2BkcDsBh2FBoQ9V3ulv%2BmqG5v5GGPYd1tIBjiZdAeSw0YcLYFO%2BKNcnpI2zP3fnQ1Pbd1QqwuPry5YwqifQ%3D%3D)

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

9. Open the "Manage Computer Certificates" tool on the device (search for **computer certificates**). Look for the newly created certificate under "Personal > Certificates". You should see the "User Audit" certificate you just created here.

    Click on the certificate then in the taskbar at the top choose "Action > All Tasks > Export...". Go through the wizard to export the key and choose to not export the private key. Save it in **DER encoded binary** format.

    Save the cer file wherever, I use the C:\seatosky\certs folder.

10. Now navigate back to the Azure portal > Azure Active Directory > App registrations and find the UserAudit app you created earlier. Select it to load its overview.

    On the left-hand nav bar, choose "Certificates & secrets". Click on "Upload certificate" then find your new ".cer" file and upload it.


## Setup Complete. Required Values
After you have uploaded the certificate you are done and everything should be setup for unattended access. You will need a few values though for the cmdlets:

* The AppID of the application you created. You can get this from the application's overview page under "Application (client) ID". This is needed for both the Exchange (AppID param) and Azure (ApplicationId param) cmdlets. 
    ![](https://itg-prod-paperclip.s3-us-west-2.amazonaws.com/document/images/images/010/529/853/slim/base64.txt?AWSAccessKeyId=ASIAU6BD4K4PZTEUS6H2&Expires=1627417813&Signature=2Yr4nZDNSdlbNn3xAKCBKE%2BeFQA%3D&x-amz-security-token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJGMEQCIDQ6PiBNGBdPj8VigOZfJG9ZblxwOQ%2B5xak%2F9uVGnMceAiBLQECloQMfpu31yuT7Cm9nnp9FOcjD8JIqmJq0N%2BzYwCr6AwhkEAAaDDMzOTM3NzY3NDAxNSIMrg5wh5278%2F9mU2QxKtcDLOQ%2BrtGoKUavY9ofMF7fPlJ3xgZFXiat1DCIcgj6RBzOBx1%2Fl20oMQ3gTTPgFDi5tnJkyl4MDYf1NdwFapEhnaTgfn7BKfxPgrsyOygm2gQ6njMstdjYprkOFmBg46Z1yiePw66Y27JtLTWbVXv7ne5DTJ1coFjZ6rH1wJPULH8J4G%2F4T4cZLaLNqIjPvloJYew7kBolyZwK4zlhvr9p%2FyTEHaXFQS%2Fbqy9ktkdN5LjelFyWKsDyZiiRhygSJ%2FqKb7Sf0D5w93LAkBaBHs3A6uy2eKCjK6qRH58F0AKUoYMlBsbIQUoDkBwLTRqWUupnTDNfcAHqebB3z8zRCtYZPBYIWuswNa9FVxM5ehCINOf9KYPDwVs86HEHK7M5FJWgX7TpO3hQIE4zGly6X%2FaqDmFhgBAxtXmkwJUEySYd1sTmre8Svfl9Z1t%2B5ubWQDRLB3bbXV1KQGQWfc5NE0jT%2B4ICfwtdhmCElleprtYQ2bgYMgdE0gweNt7ft%2Bk6ydob%2FKNM5yydY8DBUvFRb3ZFSkX4JZ%2Bd1aAp3RNrxdZLt1fV9MXnQx7sdU%2FiJUzPDn8SunyNjozD9cpnUDiVQmGcZWNjSAs7iq5yiZFu%2BB8G4D9Hvsx1qnLxMKqvgYgGOqYB6UkhCQNEiCIbBwsu40kMLTeEqQhA%2BBBZKmVBOZKMvMCVSxGtS9L8rTAyn6GWwV0sOPiVHYIvAYY6i8%2BfS8nLzoM9hDxwl%2BHZCym28sTiDKcAQOKJ%2Fcb2s%2BUIX7snB9wKjhgh7AEr8EgU%2BkcDsBh2FBoQ9V3ulv%2BmqG5v5GGPYd1tIBjiZdAeSw0YcLYFO%2BKNcnpI2zP3fnQ1Pbd1QqwuPry5YwqifQ%3D%3D)
* The TenantID of the customer. You can get this from the application's overview page as well, under "Directory (tenant) ID" (found a couple lines below the Application ID). This is needed only for the Azure cmdlet (TenantId param).
* The service domain for your tenant. This looks something like "tenant.onmicrosoft.com". You can generally get this from the email address you logged in to the tenant with (everything after @). This is needed only for the Exchange cmdlet (Organization param).
* Lastly you will need the Certificate's thumbprint. On the server containing the new certificate, run the following command in an elevated powershell command prompt: `Get-ChildItem -path ‘Cert:\*’ -Recurse |where {$_.Subject -like ‘*User Audit*’}`
Copy the Thumbprint that is shown. This is required for both the Exchange and Azure cmdlets (CertificateThumbprint param).