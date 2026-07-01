# AML Clinical Data Dictionary

> **Disclaimer**: Due to patient privacy and institutional compliance, the raw clinical dataset (`AML_Rosewell_Final.csv`) is NOT hosted in this repository. 
> 
> To run the pipeline on your own cohort, ensure your dataset is saved as a CSV file in the `data/` folder and matches the following general schema.

## Demographics & Baseline Clinical Features
*   **Study_ID**: Unique patient identifier
*   **Age_at__Dx**: Age at diagnosis (numeric)
*   **Sex**: Patient sex (categorical)
*   **Race**: Patient race (categorical)
*   **Date_of_Dx**: Date of AML diagnosis (datetime)
*   **ECOG_at_Dx**: ECOG performance status at diagnosis (numeric)
*   **WBC_at_Dx**: White blood cell count at diagnosis (numeric)
*   **Hb_at_Dx**: Hemoglobin at diagnosis (numeric)
*   **Platelet_count_at_Dx**: Platelet count at diagnosis (numeric)

## Disease Characteristics & Treatment
*   **AML_type**: De novo vs secondary AML (categorical)
*   **Peripheral_blasts**: Percentage of peripheral blasts (numeric)
*   **Bone_marrow_blast**: Percentage of bone marrow blasts (numeric)
*   **Extramedullary_disease_at_Dx**: Presence of extramedullary disease (binary)
*   **Cytogenetic_risk_group**: Cytogenetic risk category (categorical)
*   **ELN_risk_stratification_2022**: ELN 2022 risk group (categorical)
*   **High_vs_low_intensity_treatment**: Treatment intensity (binary/categorical)
*   **Allo_HSCT**: Allogeneic stem cell transplant received (binary)

## Genomic Mutations (Binary: 1 = Mutated, 0 = Wild-type)
*   **FLT3_ITD**, **FLT3_TKD**
*   **DNMT3A**, **NPM1**, **TET2**
*   **IDH1**, **IDH2**
*   **NRAS**, **KRAS**
*   **RUNX1**, **ASXL1**, **WT1**
*   **PTPN11**, **RAD21**, **TP53**

## Measurable Residual Disease (MRD)
*   **MRD_measured_EOI**: Was MRD measured at end of induction? (binary)
*   **MRD_status_post_induction**: Positive or Negative status (categorical)

## Outcomes & Follow-up
*   **Date_of_CR**: Date of Complete Remission (datetime)
*   **Date_of_relapse**: Date of relapse (datetime)
*   **Date_of_death_or_last_follow_up**: Date of last contact (datetime)
*   **Current_status**: Alive or Dead (binary)

*(Note: The script automatically calculates Overall Survival (`OS_days`, `OS_months`), `Survived_1yr`, `Survived_3yr`, `Survived_5yr`, and `Early_Death` flags from these baseline outcome dates).*
