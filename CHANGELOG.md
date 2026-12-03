# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

### Changed
- Apply PascalCase and CamelCase
- Replace abbreviations

### Removed
- Empty `ap-usageNote-nl` values
- Empty `ap-usageNote-en` values
- Empty `usageNote-nl` values
- Empty `usageNote-en` values
- Empty `ap-definition-en` values
- Empty `ap-definition-nl` values
- Empty `definition-en` values
- Empty `definition-nl` values
- Duplicate class LegalEntity
- Parents of enums TechnicalOrganisationalMeasure and OrganisationalMeasure

### Added
- Add EN tags to PurposeType
- Add EN tags to DataSubjectType
- Add EN tags to ConsentStatus
- Add EN tags to ProcessingType
- Add EN tags to PersonalDataType
- Add EN tags to OrganisationalMeasure
- Add EN tags to TechnicalMeasure
- Add EN tags to IndicationMethodType
- Add EN tags to DurationType
- Add EN tags to LiveDataType
- Add EN tags to TechnicalOrganisationalMeasure
- Add EN tag to Organisation
- Add EN tags to PersonalData

## 2022-01-18
  - Added a filter to the datamodel so that it is possible to further specify the personal data which is required.

## 2022-05-13 (Aanpassingen publieke review)
  - Added cardinalities where these were missing.
  - Changed the attributes "HumanReadibleForm" to more specific attributes for each class. To give more meaning to the document that is associated with a class.
  - Changed the boolean properties and used code lists instead.
  - Completed the missing labels and definitions.

## 2025-09-09
  - error fixes: 
  diagram: OSLO-Consent-remapped2DPV
  - 2025-09-09T08:16:14.478Z error: [AttributeConverterHandler]: Unable to determine the range for attribute (Model:ADMS:Identifier:attributedBy).
  - 2025-09-09T08:16:14.479Z error: [AttributeConverterHandler]: Unable to determine the range for attribute (Model:OSLO-Person:RegisteredPerson:registration).
  - 2025-09-09T08:16:14.479Z error: [AttributeConverterHandler]: Unable to determine the range for attribute (Model:REGORG:RegisteredOrganisation:registration).
  fix: Solved by resetting the range of the conflicting types
