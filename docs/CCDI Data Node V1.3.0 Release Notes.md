# CCDI Data Node V1.3.0 Release Notes
_Jagu, Subhashini (NIH/NCI)_

The Childhood Cancer Data Initiative (CCDI) is announcing the next
release of the CCDI-managed data sets within the Data Federation
Resource
([<u>https://cbiit.github.io/ccdi-federation-api-aggregation/</u>](https://cbiit.github.io/ccdi-federation-api-aggregation/)).

This change supports the CCDI V1.0 Data model and aligns with the
existing Data Federation API Specification (V1.3.0).  The release
includes updates to existing studies and a new study (phs004306),
bringing the total to 50 available studies in the API.

Other technical changes include additional unharmonized values that
align with the DCC model, implementation of gateways to support external
links, and implementation of two new file types.  Changes are summarized
below:

**Subject and Subject Experimental**

- Two unharmonized fields: dcc_sex_at_birth and
  dcc_associated_diagnosis_categories\_\<n\>.

- Gateways

**Sample and Sample Experimental**

- Six unharmonized fields: five library and disease fields, plus
  diagnosis category.

- Library includes (library selection, library strategy, library source
  molecule, fixation method, disease phase)

- Gateways

**File**

- New file types pathology_fle and generic_file

- Gateways 

## Additional Information**

Read more about CCDI Federation API in
the [documentation](https://cbiit.github.io/ccdi-federation-api/).
We look forward to seeing the community continue to leverage this API
and contribute to the ongoing enhancement of the CCDI Data Federation
Resource.

For questions related to CCDI Data Federation, please
email [ncichildhoodcancerdatainitiative@mail.nih.gov](mailto:ncichildhoodcancerdatainitiative@mail.nih.gov).
