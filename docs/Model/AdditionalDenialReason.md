# AdditionalDenialReason

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status_code** | **int** | Reason code for denial. |
**reason** | **string** | Explanation for why a verification request was declined. |
**resubmit_allowed** | **bool** | Whether a Toll-Free Verification request qualifies for resubmission via PUT. |
**rejection_code** | **string** | Code for the denial reason, as a string.  - Codes from Bandwidth&#39;s review have a &#x60;TF-&#x60; prefix (for example, &#x60;TF-4001&#x60;). - Codes from Bandwidth&#39;s third-party verification partner have no prefix (for example, &#x60;4001&#x60; or &#x60;1101&#x60;).  The numeric part matches the integer denial code returned alongside it.  For a list of rejection codes and what they mean, see [Bandwidth Toll-Free Vetting Rejection Reasons](https://www.bandwidth.com/support/en/articles/18182873-bandwidth-toll-free-vetting-rejection-reasons).  **This field will be present starting February 2, 2027.** | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
