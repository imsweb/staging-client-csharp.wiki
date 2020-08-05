1. If Schema ID [#3800] = 00060 (Cervical Lymph Nodes, Unknown Primary of Head and Neck)

   * If EOD Regional Nodes [#774] = 000, convert Schema Discriminator 1 [#3926] = 1 and manually review. (Changes the schema)

   The value of 000 was not reused, so this conversion can always be applied.

2. If Schema ID [#3800] = 00112 (Hypopharynx), 00118 (Pharynx Other), 00119 (Middle Ear), 00121 (Maxillary Sinus), 00122 (Nasal Cavity and Ethmoid Sinus), 00128 (Sinus Other)

   * If EOD Primary Tumor [#772] = 800, convert Primary Site [#400] to C760 and manually review. (Changes the schema)

   The value of 800 was not reused, so this conversion can always be applied.

3. If Schema ID [#3800] = 00290 (NET Stomach) and EOD Mets [#776] = 20 or 30:

   * These values flipped: Recode EOD Mets = 20 to be EOD Mets = 30; Recode EOD Mets = 30 to be EOD Mets = 20

   Since the values are still both used, you may wish to consider an edit requiring a manual review of cases with these values if the Schema ID Version Original < 2.0.

4. If Schema ID [#3800] = 00360 (Lung)

   * If Visceral and Parietal Pleural Invasion [#3937] = 1 or 2, convert Visceral and Parietal Pleural Invasion = 4
   * If Visceral and Parietal Pleural Invasion = 3, convert Visceral and Parietal Pleural Invasion = 5

   The values of 1 - 3 were not reused, so this conversion can always be applied. No review necessary.

5. If Schema ID [#3800] = 00382 (Bone Spine)

   * If EOD Primary Tumor [#772] = 600, convert to EOD Primary Tumor = 750.

   The value of 600 was not reused, so this conversion can always be applied. No review is necessary.

6. If Schema ID [#3800] = 00421 (Soft Tissue Abdomen and Thoracic) and Primary Site [#400] = C473, C475, C493-C495 and Date of Diagnosis [#390] is 2018-2020,

   * Set Schema Discriminator 2 [#3927] = 8

   8 indicates a 2018-2020 diagnosis, so this can always be applied. No review is necessary.

7. If Schema ID [#3800] = 00500 (Vulva), 00510 (Vagina), 00520 (Cervix), 00530 (Corpus Carcinoma and Carcinosarcoma), 00541 (Corpus Sarcoma), 00542 (Corpus Adenosarcoma), 00551 (Ovary), 00552 (Primary Peritoneal Carcinoma), 00553 (Fallopian Tube) or 00560 (Placenta), for FIGO Stage [#3836]

   * FIGO stage is being converted from a 2 digit code to the actual stage values

     ```text
      01 -> 1
      02 -> 1A
      03 -> 1A1
      04 -> 1A2
      05 -> 1B
      06 -> 1B1
      07 -> 1B2
      08 -> 1C
      09 -> 1C1
      10 -> 1C2
      11 -> 1C3
      20 -> 2
      21 -> 2A
      22 -> 2A1
      23 -> 2A2
      24 -> 2B
      30 -> 3
      31 -> 3A
      32 -> 3A1
      33 -> 3A11
      34 -> 3A12
      35 -> 3A2
      36 -> 3B
      37 -> 3C
      38 -> 3C1
      39 -> 3C2
      40 -> 4
      41 -> 4A
      42 -> 4B
     ```

   These values are not reused, so this conversion can always be applied. No review is necessary.

8. If Schema ID [#3800] = 00530 (Corpus Carcinoma and Carcinosarcoma)

   * If Histology ICDO3 [#522] = 8380 and Behavior ICDO3 [#5423] = 2, manually review and set EOD Primary Tumor [#772] = 050, 070 or 080 as appropriate.

   This should always be done; AJCC ID will change to 53.

9. If Schema ID [#3800] = 00551 (Ovary)

   * If Histology ICDO3 [#522] = 8441 and Behavior ICDO3 [#5423] = 2, Set EOD Primary Tumor [#772] = 050.

   This could always be applied; AJCC ID will change to 55. No review is necessary.

10. If Schema ID [#3800] = 00553 (Fallopian Tube)

     * If Histology ICDO3 [#522] = 8441 and Behavior ICDO3 [#5423] = 2, manually review and set EOD Primary Tumor [#772] = 050, 070 or 080 as appropriate.

     This should always be done; AJCC ID will change to 55.

     * If EOD Primary Tumor [#772] = 200 EITHER correct the EOD Primary Tumor or change Primary Site [#400] to C569 and manually review the case (Schema would be Ovary)

     The value of 200 was not reused, so this review can always be required.

11. If Schema ID [#3800] = 00551 (Ovary), 00552 (Primary Peritoneal Carcinoma) or 00553 (Fallopian Tube)

     * If Residual Tumor Volume Post Cytoreduction [#3921] = 10, 20, convert Residual Tumor Volume Post Cytoreduction = 50
     * If Residual Tumor Volume Post Cytoreduction = 30, 40, convert Residual Tumor Volume Post Cytoreduction = 60
     * If Residual Tumor Volume Post Cytoreduction = 90, 91, convert Residual Tumor Volume Post Cytoreduction = 70
     * If Residual Tumor Volume Post Cytoreduction = 92, 93, convert Residual Tumor Volume Post Cytoreduction = 80
   
     The values of 10-40, 90-93 were not reused, so this conversion can always be applied. No review necessary.

12. If Schema ID [#3800] = 00671 (Melanoma Iris)

     * If EOD Regional Nodes [#774] = 400, convert EOD Regional Nodes = 300 and manually review. (Discrete tumor nodules do not apply to Iris, so original coding was questionable)

     The value of 400 was not reused, so this conversion can always be applied.

     * If EOD Regional Nodes [#774] = 500, convert EOD Regional Nodes = 300

     The value of 500 was not reused, so this conversion can always be applied. No review is necessary.

13. If Schema ID [#3800] = 00672 (Melanoma Choroid and Ciliary Body)

     * If EOD Regional Nodes [#774] = 500, convert EOD Regional Nodes = 300

     The value of 500 was not reused, so this conversion can always be applied. No review is necessary

14. If Schema ID [#3800] = 00690 (Lacrimal Gland), for each of Grade Clinical [#3843], Grade Pathological [#3844], Grade Post Therapy [#3845]

     * If Grade = A, convert Grade = 1
     * If Grade = B, convert Grade = 2
     * If Grade = C, convert Grade = 3
     * If Grade = D, convert Grade = 4
   
     These values are not reused so this conversion can always be applied. No review is necessary.

15. If Schema ID [#3800] = 00710 (Lymphoma Ocular Adnexa), for each of Grade Clinical [#3843], Grade Pathological [#3844], Grade Post Therapy [#3845]

     * If Grade = 4, convert Grade = 3
     * If Grade = 5, convert Grade = 4
     * If Grade = L, convert Grade = 9

     Codes 5 and L are not reused, so those conversions can always be applied. No review is necessary. However, Code 4 is still used, so you may wish to consider an edit requiring a manual review of cases with these values if the Schema ID Version Original < 2.0.

16. If Schema ID [#3800] = 00822 (Plasma Cell Disorders) and EOD Primary Tumor [#772] = '500'

     * Histology ICDO3 [#522] = 9731 or 9734, convert Histology ICDO3 [#522] = 9732 and manually review. (Changes the schema)

     The value 500 was not reused so this conversion can always be applied.

Some derivations were changed, including the determination of AJCC ID [#995] for several Female Genital schemas. If you use the EOD or SS2018 derived fields, we recommend running all cases through the algorithms again.