# CloudmersiveDlpapiClient.DlpRedactionResponse

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**redactedText** | **String** | The redacted text with PII removed or replaced, or the original text if no disallowed PII was found. | [optional] 
**cleanResult** | **Boolean** | True if no disallowed PII or sensitive data types were detected; false if any disallowed type was found and redacted. | [optional] 
**containsEmailAddress** | **Boolean** | True if the input contains email addresses. | [optional] 
**containsPhoneNumber** | **Boolean** | True if the input contains phone numbers. | [optional] 
**containsStreetAddress** | **Boolean** | True if the input contains street addresses. | [optional] 
**containsPersonName** | **Boolean** | True if the input contains person names. | [optional] 
**containsBirthDate** | **Boolean** | True if the input contains birth dates. | [optional] 
**containsPassportNumber** | **Boolean** | True if the input contains passport numbers. | [optional] 
**containsDriversLicense** | **Boolean** | True if the input contains drivers license numbers. | [optional] 
**containsSocialSecurityNumber** | **Boolean** | True if the input contains social security numbers. | [optional] 
**containsTaxpayerID** | **Boolean** | True if the input contains taxpayer IDs. | [optional] 
**containsCreditCardNumber** | **Boolean** | True if the input contains credit card numbers. | [optional] 
**containsCreditCardExpirationDate** | **Boolean** | True if the input contains credit card expiration dates. | [optional] 
**containsCreditCardVerificationCode** | **Boolean** | True if the input contains credit card verification codes. | [optional] 
**containsBankAccountNumber** | **Boolean** | True if the input contains bank account numbers. | [optional] 
**containsIBAN** | **Boolean** | True if the input contains IBANs. | [optional] 
**containsHealthInsuranceNumber** | **Boolean** | True if the input contains health insurance numbers. | [optional] 
**containsBearerToken** | **Boolean** | True if the input contains bearer tokens. | [optional] 
**containsHttpCookie** | **Boolean** | True if the input contains HTTP cookies. | [optional] 
**containsPrivateKeys** | **Boolean** | True if the input contains private keys. | [optional] 
**containsCredentials** | **Boolean** | True if the input contains credentials (usernames/passwords). | [optional] 
**containsDeepWebUrls** | **Boolean** | True if the input contains deep web URLs (.onion). | [optional] 
**containsSourceCode** | **Boolean** | True if the input contains source code. | [optional] 
**containsIpAddress** | **Boolean** | True if the input contains IP addresses. | [optional] 
**containsMacAddress** | **Boolean** | True if the input contains MAC addresses. | [optional] 


