# CloudmersiveDlpapiClient.DlpRedactionRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**inputText** | **String** | Text to scan for PII and redact sensitive data from. | [optional] 
**allowEmailAddress** | **Boolean** | Set to true to allow email addresses in the input text and not redact them. | [optional] 
**allowPhoneNumber** | **Boolean** | Set to true to allow phone numbers in the input text and not redact them. | [optional] 
**allowStreetAddress** | **Boolean** | Set to true to allow street addresses in the input text and not redact them. | [optional] 
**allowPersonName** | **Boolean** | Set to true to allow person names in the input text and not redact them. | [optional] 
**allowBirthDate** | **Boolean** | Set to true to allow birth dates in the input text and not redact them. | [optional] 
**allowPassportNumber** | **Boolean** | Set to true to allow passport numbers in the input text and not redact them. | [optional] 
**allowDriversLicense** | **Boolean** | Set to true to allow drivers license numbers in the input text and not redact them. | [optional] 
**allowSocialSecurityNumber** | **Boolean** | Set to true to allow social security numbers in the input text and not redact them. | [optional] 
**allowTaxpayerID** | **Boolean** | Set to true to allow taxpayer IDs in the input text and not redact them. | [optional] 
**allowCreditCardNumber** | **Boolean** | Set to true to allow credit card numbers in the input text and not redact them. | [optional] 
**allowCreditCardExpirationDate** | **Boolean** | Set to true to allow credit card expiration dates in the input text and not redact them. | [optional] 
**allowCreditCardVerificationCode** | **Boolean** | Set to true to allow credit card verification codes in the input text and not redact them. | [optional] 
**allowBankAccountNumber** | **Boolean** | Set to true to allow bank account numbers in the input text and not redact them. | [optional] 
**allowIBAN** | **Boolean** | Set to true to allow IBANs in the input text and not redact them. | [optional] 
**allowHealthInsuranceNumber** | **Boolean** | Set to true to allow health insurance numbers in the input text and not redact them. | [optional] 
**allowBearerToken** | **Boolean** | Set to true to allow bearer tokens in the input text and not redact them. | [optional] 
**allowHttpCookie** | **Boolean** | Set to true to allow HTTP cookies in the input text and not redact them. | [optional] 
**allowPrivateKeys** | **Boolean** | Set to true to allow private keys in the input text and not redact them. | [optional] 
**allowCredentials** | **Boolean** | Set to true to allow credentials (usernames/passwords) in the input text and not redact them. | [optional] 
**allowDeepWebUrls** | **Boolean** | Set to true to allow deep web URLs (.onion) in the input text and not redact them. | [optional] 
**allowSourceCode** | **Boolean** | Set to true to allow source code in the input text and not redact it. | [optional] 
**allowIpAddress** | **Boolean** | Set to true to allow IP addresses in the input text and not redact them. | [optional] 
**allowMacAddress** | **Boolean** | Set to true to allow MAC addresses in the input text and not redact them. | [optional] 
**redactionMode** | **String** | Redaction mode: \"Delete\" to remove PII entirely, or \"ReplaceWithAsterisk\" to replace PII characters with asterisks (*). | [optional] 


