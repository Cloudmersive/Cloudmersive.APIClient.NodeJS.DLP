# CloudmersiveDlpapiClient.DlpDocumentRedactionRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**inputFile** | **Blob** | Document file bytes (PDF, DOCX, PNG, or JPG) to scan for PII and redact. | [optional] 
**fileName** | **String** | Optional. Name of the input file including extension, used for format detection. If not provided, format is detected from file contents. | [optional] 
**recognitionMode** | **String** | Optional. Recognition mode for image processing. Options: null (default), \"Fast\", \"FastPlus\", \"FastMini\". | [optional] 
**redactionMode** | **String** | Redaction mode for PII regions. Options: \"BlackOut\" (default) draws black rectangles over PII rows, \"Blur\" applies Gaussian blur to PII rows, \"BlackOutEntirePage\" blacks out entire dirty pages, \"BlurEntirePage\" blurs entire dirty pages. | [optional] 
**allowEmailAddress** | **Boolean** | Set to true to allow email addresses in the document and not redact them. | [optional] 
**allowPhoneNumber** | **Boolean** | Set to true to allow phone numbers in the document and not redact them. | [optional] 
**allowStreetAddress** | **Boolean** | Set to true to allow street addresses in the document and not redact them. | [optional] 
**allowPersonName** | **Boolean** | Set to true to allow person names in the document and not redact them. | [optional] 
**allowBirthDate** | **Boolean** | Set to true to allow birth dates in the document and not redact them. | [optional] 
**allowPassportNumber** | **Boolean** | Set to true to allow passport numbers in the document and not redact them. | [optional] 
**allowDriversLicense** | **Boolean** | Set to true to allow drivers license numbers in the document and not redact them. | [optional] 
**allowSocialSecurityNumber** | **Boolean** | Set to true to allow social security numbers in the document and not redact them. | [optional] 
**allowTaxpayerID** | **Boolean** | Set to true to allow taxpayer IDs in the document and not redact them. | [optional] 
**allowCreditCardNumber** | **Boolean** | Set to true to allow credit card numbers in the document and not redact them. | [optional] 
**allowCreditCardExpirationDate** | **Boolean** | Set to true to allow credit card expiration dates in the document and not redact them. | [optional] 
**allowCreditCardVerificationCode** | **Boolean** | Set to true to allow credit card verification codes in the document and not redact them. | [optional] 
**allowBankAccountNumber** | **Boolean** | Set to true to allow bank account numbers in the document and not redact them. | [optional] 
**allowIBAN** | **Boolean** | Set to true to allow IBANs in the document and not redact them. | [optional] 
**allowHealthInsuranceNumber** | **Boolean** | Set to true to allow health insurance numbers in the document and not redact them. | [optional] 
**allowBearerToken** | **Boolean** | Set to true to allow bearer tokens in the document and not redact them. | [optional] 
**allowHttpCookie** | **Boolean** | Set to true to allow HTTP cookies in the document and not redact them. | [optional] 
**allowPrivateKeys** | **Boolean** | Set to true to allow private keys in the document and not redact them. | [optional] 
**allowCredentials** | **Boolean** | Set to true to allow credentials (usernames/passwords) in the document and not redact them. | [optional] 
**allowDeepWebUrls** | **Boolean** | Set to true to allow deep web URLs (.onion) in the document and not redact them. | [optional] 
**allowSourceCode** | **Boolean** | Set to true to allow source code in the document and not redact it. | [optional] 
**allowIpAddress** | **Boolean** | Set to true to allow IP addresses in the document and not redact them. | [optional] 
**allowMacAddress** | **Boolean** | Set to true to allow MAC addresses in the document and not redact them. | [optional] 


