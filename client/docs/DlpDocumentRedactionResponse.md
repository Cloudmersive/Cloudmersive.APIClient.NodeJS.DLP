# CloudmersiveDlpapiClient.DlpDocumentRedactionResponse

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**redactedDocument** | **Blob** | The redacted document as a rasterized PDF with PII regions blurred, or the original file if no disallowed PII was found. | [optional] 
**cleanResult** | **Boolean** | True if no disallowed PII or sensitive data types were detected; false if any disallowed type was found and redacted. | [optional] 
**containsEmailAddress** | **Boolean** | True if the document contains email addresses. | [optional] 
**containsPhoneNumber** | **Boolean** | True if the document contains phone numbers. | [optional] 
**containsStreetAddress** | **Boolean** | True if the document contains street addresses. | [optional] 
**containsPersonName** | **Boolean** | True if the document contains person names. | [optional] 
**containsBirthDate** | **Boolean** | True if the document contains birth dates. | [optional] 
**containsPassportNumber** | **Boolean** | True if the document contains passport numbers. | [optional] 
**containsDriversLicense** | **Boolean** | True if the document contains drivers license numbers. | [optional] 
**containsSocialSecurityNumber** | **Boolean** | True if the document contains social security numbers. | [optional] 
**containsTaxpayerID** | **Boolean** | True if the document contains taxpayer IDs. | [optional] 
**containsCreditCardNumber** | **Boolean** | True if the document contains credit card numbers. | [optional] 
**containsCreditCardExpirationDate** | **Boolean** | True if the document contains credit card expiration dates. | [optional] 
**containsCreditCardVerificationCode** | **Boolean** | True if the document contains credit card verification codes. | [optional] 
**containsBankAccountNumber** | **Boolean** | True if the document contains bank account numbers. | [optional] 
**containsIBAN** | **Boolean** | True if the document contains IBANs. | [optional] 
**containsHealthInsuranceNumber** | **Boolean** | True if the document contains health insurance numbers. | [optional] 
**containsBearerToken** | **Boolean** | True if the document contains bearer tokens. | [optional] 
**containsHttpCookie** | **Boolean** | True if the document contains HTTP cookies. | [optional] 
**containsPrivateKeys** | **Boolean** | True if the document contains private keys. | [optional] 
**containsCredentials** | **Boolean** | True if the document contains credentials (usernames/passwords). | [optional] 
**containsDeepWebUrls** | **Boolean** | True if the document contains deep web URLs (.onion). | [optional] 
**containsSourceCode** | **Boolean** | True if the document contains source code. | [optional] 
**containsIpAddress** | **Boolean** | True if the document contains IP addresses. | [optional] 
**containsMacAddress** | **Boolean** | True if the document contains MAC addresses. | [optional] 
**pagesRedacted** | [**[RedactedPageInfo]**](RedactedPageInfo.md) | List of pages that were redacted (had PII regions blurred). | [optional] 


