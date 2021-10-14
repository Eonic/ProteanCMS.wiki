Add Protean.Providers.Payment.JudoPay the solution and add it as a reference to the website project.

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