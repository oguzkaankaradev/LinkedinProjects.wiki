# Basic Features
* **CustomerGuid**: Each customer is assigned a unique GUID, which ensures the customer is uniquely identified in the system.
* **Username and Email:** These are the basic information needed for customer login and communication.
* **FirstName and LastName:** The customer's first and last name.
* **DateOfBirth and Gender:** The customer's date of birth and gender, which can be used to provide personalized services.
* **Address Information:** The customer's street address, city, postal code, and other location details.

# Advanced Features
* **VatNumber and VatNumberStatusId:** The customer's VAT number and status information, which are important for managing tax processes.
* **TimeZoneId:** The customer's time zone information, which is critical for accurate timing and communication.
* **CustomCustomerAttributesXML:** XML-formatted data containing custom attributes for the customer, providing flexibility.
* **CurrencyId and LanguageId:** The customer's preferred currency and language, which are important for global e-commerce platforms.
* **IsTaxExempt and AffiliateId:** Information on whether the customer is tax-exempt and the affiliate ID, which are important for business management.

# Performance and Security
* **HasShoppingCartItems:** Indicates whether the customer has items in their shopping cart, which helps in performance optimization.
* **FailedLoginAttempts and CannotLoginUntilDateUtc:** The number of failed login attempts and account lockout duration, enhancing security.
* **Active and Deleted:** Indicates whether the customer is active or deleted, used in account management.

https://github.com/oguzkaankaradev/LinkedinProjects/tree/master/src/core.Packages/Domain/Customers