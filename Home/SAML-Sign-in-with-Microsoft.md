**1. Register the Enterprise Application in Azure**
1.  Go to [Azure Portal](https://portal.azure.com/) 
    
2.  Navigate to:  
    `Azure Active Directory → Enterprise applications → New application`
    
3.  Click **"Create your own application"**
    *   Name it (e.g., **`ITBWebsite`**)
        
    *   Choose **Integrate any other application you don’t find in the gallery (Non-gallery)**
        
4.  After creating, go to the app → **Single sign-on → SAML**
    

**2. Configure Basic SAML Settings**[](https://eonicsource.visualstudio.com/IntoTheBlue/_wiki/wikis/Docs/567/SAML-Sign-in-with-Microsoft?anchor=**2.-configure-basic-saml-settings**)
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

In the **SAML-based Sign-on** section:

**Identifier (Entity ID)** : `ProteanCMS` (your SP entity ID)

**Reply URL (ACS URL)** : `https://demo2019.intotheblue.co.uk/?ewCmd=admin` (where SAML response is posted)

**Sign-on URL** (optional) : `https://demo2019.intotheblue.co.uk/?ewCmd=admin` (used for IdP-initiated login)

**Relay State** (optional), **Logout URL** (optional)

**3. Download Microsoft IdP Info**[](https://eonicsource.visualstudio.com/IntoTheBlue/_wiki/wikis/Docs/567/SAML-Sign-in-with-Microsoft?anchor=**3.-download-microsoft-idp-info**)
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

After setting the above:
1.  Scroll down to **SAML Signing Certificate**
    
2.  Download:
    *   **Certificate (Base64)**
        
    *   **Login URL** (IdP SSO URL)
        
    *   **Azure AD Identifier** (Issuer)
        
You’ll use this in your SP to validate SAML responses.

**4. Add Users/Groups**[](https://eonicsource.visualstudio.com/IntoTheBlue/_wiki/wikis/Docs/567/SAML-Sign-in-with-Microsoft?anchor=**4.-add-users/groups**)
-----------------------------------------------------------------------------------------------------------------------------------------------------------

*   Go to:  
    **Users and groups → Add user/group**
    
*   Assign who is allowed to access this app
    
**Configure SP in your config file**
![image.png](https://eonicsource.visualstudio.com/f0dd9edb-b4d2-46db-90eb-d0f2d5254fef/_apis/git/repositories/2089ad2b-e41f-438d-ab41-e6ed215732e3/Items?path=/docs/.attachments/image-f5e392af-a661-4827-8198-7fa4be5589d5.png&download=false&resolveLfs=true&%24format=octetStream&api-version=5.0-preview.1&sanitize=true&versionDescriptor.version=master)

**6. Testing SAML Login**[](https://eonicsource.visualstudio.com/IntoTheBlue/_wiki/wikis/Docs/567/SAML-Sign-in-with-Microsoft?anchor=**6.-testing-saml-login**)
---------------------------------------------------------------------------------------------------------------------------------------------------------------

### For SP-Initiated Login:[](https://eonicsource.visualstudio.com/IntoTheBlue/_wiki/wikis/Docs/567/SAML-Sign-in-with-Microsoft?anchor=for-sp-initiated-login%3A)

*   User clicks **“Login with Microsoft”**
    
*   Your app redirects to Microsoft’s `SSO URL`
    
*   Microsoft authenticates and posts SAML response to your ACS endpoint