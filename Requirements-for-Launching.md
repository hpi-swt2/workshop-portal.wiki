Meeting Notes from Thursday, 12. May 2017.

**Data Protection:**

Our data protection commissioner wishes for the option to log in [w/ OpenID and/or oAuth](https://github.com/hpi-schuelerklub/workshop-portal/issues/637). We should do some research on how this would benefit data protection and which of those works better for this use case. They seemed to prefer OpenID and it is supposedly the standard. 
Besides that a nice feature that might be useful to user. Should be implemented.

**Log In:**

Apparently Data Protection only allows storing sensitive data for a limited amount of time. therefore we shouldn't ask at account creation for all data like street, country and so on but rather [for a limited set](https://github.com/hpi-schuelerklub/workshop-portal/issues/638) . Those should be moved to an application field on the long run. 

**Opt In:**

We need users [confirming their wish to create an account](https://github.com/hpi-schuelerklub/workshop-portal/issues/638). This should be done via e-mail w/ a link to click on in order to opt in.
