**1. Set up your app in Google as a custom SAML application**
**Steps in Google Admin Console (IdP):**
1.  Go to - [Set up your own custom SAML app - Google Workspace Admin Help](https://support.google.com/a/answer/6087519?hl=en-GB&src=supportwidget0&authuser=0#spdetails&zippy=%2cstep-add-the-custom-saml-app%2cstep-verify-that-sso-is-working-with-your-custom-app%2cstep-turn-on-your-saml-app) 
    
2.  Go to Menu ![](https://storage.googleapis.com/support-kms-prod/JxKYG9DqcsormHflJJ8Z8bHuyVI5YheC0lAp)![and then](https://storage.googleapis.com/support-kms-prod/Th2Tx0uwPMOhsMPn7nRXMUo3vs6J0pto2DTn)![](https://storage.googleapis.com/support-kms-prod/ocGtUSENh4QebLpvZcmLcNRZyaTBcolMRSyl) [Apps > Web and mobile apps](https://admin.google.com/ac/apps/unified) .
    
3.  **App Details**:  
    Enter an app name (e.g., “**ITBWebsite**”) and optionally upload an icon.
    
4.  **Download IdP Metadata**:  
    Google will show you:
    
*   **SSO URL** (e.g., `https://accounts.google.com/o/saml2/idp`)
    
*   **Entity ID** ex- ProteanCMS
    
*   **Certificate** (download this as it will be used by the SP)
    
**Configure your SP (Service Provider)**
In the **Service Provider Details** window, enter:
1.  **ACS URL**—The service provider's Assertion Consumer Service URL receives the SAML response. It must start with **https://**. ([https://demo2019.intotheblue.co.uk/?ewcmd=admin](https://demo2019.intotheblue.co.uk/?ewcmd=admin) )
2.  **Entity ID**—The globally unique name.  ex- **ProteanCMS**
3.  **Start URL**—(Optional) This sets the **RelayState** parameter in a SAML Request, which can be a URL to redirect to after authentication.
(Optional) Set **Name ID** format and **Name ID** value for your custom SAML app. The default **Name ID** is the primary email.
Update your app’s `config` or equivalent with:
![image.png](https://eonicsource.visualstudio.com/f0dd9edb-b4d2-46db-90eb-d0f2d5254fef/_apis/git/repositories/2089ad2b-e41f-438d-ab41-e6ed215732e3/Items?path=/docs/.attachments/image-28822a4f-bc05-4518-84b6-53ec7ad1afba.png&download=false&resolveLfs=true&%24format=octetStream&api-version=5.0-preview.1&sanitize=true&versionDescriptor.version=master)
**Handle SAML Response in your app**
*   Parse the POSTed SAML response from Google
    
*   Validate the **signature** using the downloaded certificate
    
*   Read the **NameID** or **Email** and any attributes
    
*   Log in the user or create a new account
    

### **Testing**[](https://eonicsource.visualstudio.com/IntoTheBlue/_wiki/wikis/Docs/565/SAML-Sign-in-with-Google?anchor=**testing**)

*   Assign users/groups to this app in Google Admin Console
    
*   Try logging in via your SAML initiation URL (SP-initiated) or via Google (IdP-initiated)