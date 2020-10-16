# Azure AD Identity Platform (specifically multi-tenancy)

Before I can explain how developed this solution to multi tenancy security in Azure, we need to understand some concepts:

## What is an 'application'?
this refers to the physical application and best described with examples as defining it in technical terms probably wouldnt really help. 
eg: web app, web API, console application, native mobile application

## What is an 'application registration'?
this refers to the "logical" application in the identity provider (IdP) - in this example this is Azure Active Directory.  It defines characteristics of the application that uses it. eg: single/multi tenant, logical resources it requires access to, name, homepage etc. It defines the "template"" of the application.

## What is a 'service principal'?
this refers to an "avatar" to the application registration. the application registration defines the "configuration" of a physical application. this comes into its own when we start talking about multi tenanted applications where each user tenant may want to control certain aspects of the configuration.
the service principal creates an object that is templated from the application registration and allows the administrator to set certina properteries to tenant specific values.

## What is an '(Azure) enterprise application'?
these are simply service principals "registered" with the tenant and made visible through the portal.  registration is done thorugh "admin consent" and discussed later

## What is an 'organisation'?
container for all subscriptions

## What is a 'subscription'?
this is an entity that can incur charges.  resources are created against it

## What are 'licenses'?
these are agreenents and terms stating usage commitements and policy of cloud enterprise applications between the vendor and the subscription. this may include a charge depending on the vendor policy.

## What is a 'tenant'?
this is an instance of azure active directory that houses the users for which a many can exist to an organisation

## What is a 'user'?
this is a entity representing a operator in the organisation.  allows an adminisrator to control the access and privilege of the operator.  licenses may be applied to users to allow access to licenced cloud offerings

## What is a 'single tenant application'?
an application that only works in the home tenant

<img src="./.images/single-tenant.jpg" width="700">

## What is a 'multi tenancy application'?
an application that works for multiple tenants.  this would normally be in chorus with a licence and enterprise application.  the home tenant application registration is registered with the user tenant through various different methods eg: manual scripting, microsoft cloud app gallery, admin consent links etc.

<img src="./.images/multi-tenant.jpg" width="700">


## Summary

Overall, the view of a multi tenanted technical view would be:

In the diagram, we see that:
- an application registration is stored in the `service provider` (home tenant) 
- a physical application uses the registration details to be identified - and therefore managed - in AAD
- the home tenant admin can manage access to the application (through code)
- the application regsitration is registered in `client1` and `client2` (user tenants)
- the user tenants can now access the instance in the `service providers` 
- the admin of the user tenants can manage user access against their AAD

> Keep in mind that `enterprise applications` are essentially `service principals`.  

<img src="./.images/multi-tenancy-p1.png" width="1000">