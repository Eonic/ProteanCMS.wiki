We assume you have a ProteanCMS website setup and running locally on Local IIS in Visual Studio, with a root default.ashx and root bin.

Add Protean.Providers.Payment.JudoPay the solution and add it as a reference to the website project.

This is found in the Protean_AddOns Repo, note, for access to this contact Eonic Digital LLP.

Copy 

/xforms/paymentproviders/judopay.xml
/xsl/installedmodules/judopay.xsl 

from the judopay project to the website

Add

`  <xsl:import href="InstalledModules/judopay.xsl"/>`

to /xsl/installedModules.xsl

Add

 
```
<add name="JudoPay" type="Protean.Providers.Payment.JudoPay, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null" /> 

```
as so.... 
 
```
<protean>
    <web configSource="protean.web.config"/>
    <cart configSource="protean.cart.config"/>
    <payment configSource="protean.payment.config"/>
    <mailinglist configSource="protean.mailinglist.config"/>
    <theme configSource="protean.theme.config"/>
    <scheduler configSource="protean.scheduler.config"/>
    <paymentProviders>
      <providers>
        <add name="JudoPay" type="Protean.Providers.Payment.JudoPay, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null" />
      </providers>
    </paymentProviders>
  </protean>
```

Goto protean admin > Ecommerce > Settings > PaymentProviders

Add Judopay and complete the settings.

DLL's required.

Protean.Providers.Payment.judopay.dll
log4net.dll
Judopaydotnet.dll
fluentValidation.dll

These should be added to the project when building and the Protean.Providers.Payment.Judopay Project in the solutions.

---

- [ApplePay Using JudoPay](/Front-End-Developer-Guide/v5/eCommerce-Setup/JudoPay/ApplePay-using-Judopay)
- [Google Pay Functionality using Judopay](/Front-End-Developer-Guide/v5/eCommerce-Setup/JudoPay/Google-Pay-Functionality-using-Judopay)
- [Back to eCommerce Setup](/Front-End-Developer-Guide/v5/eCommerce-Setup)

---