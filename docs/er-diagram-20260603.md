# 鍼灸マッサージ管理システムのER図

`DB_260603-1534.sql`のテーブル定義に基づく。44テーブル、49件の外部キー制約を業務別に示す。

線の左が参照先、右が外部キーを持つテーブル。左端の `||` は必須、`|o` は任意、右端の `o{` は0件以上を表す。線はダンプに定義された外部キーだけを示す。同じ参照先を持つ複数の列は、必須・任意が同じ場合に1本にまとめた。

各図には主キー（PK）と、その図で使う外部キー（FK）を表示する。全列の名前と型は各図の下で開ける。

## 利用者・医療機関・介護事業所

```mermaid
erDiagram
    clinic_users {
        int id PK
        int gender_id FK
    }
    gender {
        int id PK
    }
    doctors {
        int id PK
        int medical_institutions_id FK
    }
    medical_institutions {
        int id PK
    }
    caremanagers {
        int id PK
        int service_providers_id FK
    }
    service_providers {
        int id PK
    }
    gender |o..o{ clinic_users : "gender_id"
    medical_institutions |o..o{ doctors : "medical_institutions_id"
    service_providers |o..o{ caremanagers : "service_providers_id"
```

<details>
<summary>全列の名前と型</summary>

**`clinic_users`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id`、`age`、`gender_id`、`housecall_distance`、`housecall_additional_distance`、`application_count` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `last_name`、`first_name`、`last_kana`、`first_kana`、`postal_code`、`address_1`、`address_2`、`address_3`、`phone`、`cell_phone`、`fax`、`email`、`note` |
| `date` | `birthday` |
| `tinyint(1)` | `is_redeemed` |

**`gender`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `gender` |

**`doctors`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id`、`medical_institutions_id` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `last_name`、`first_name`、`last_name_kana`、`first_name_kana`、`postal_code`、`address_1`、`address_2`、`address_3`、`phone`、`cell_phone`、`fax`、`email`、`note` |

**`medical_institutions`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `medical_institution_name` |

**`caremanagers`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id`、`service_providers_id` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `last_name`、`first_name`、`last_name_kana`、`first_name_kana`、`postal_code`、`address_1`、`address_2`、`address_3`、`phone`、`cell_phone`、`fax`、`email`、`note` |

**`service_providers`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `service_provider_name` |

</details>

## 保険・入金

```mermaid
erDiagram
    insurances {
        int id PK
        int clinic_user_id FK
        int expenses_borne_ratio_id FK
        int insurance_type_1_id FK
        int insurance_type_2_id FK
        int insurance_type_3_id FK
        int insurers_id FK
        int relationship_with_clinic_user_id FK
        int self_or_family_id FK
    }
    insurers {
        int id PK
    }
    insurance_types_1 {
        int id PK
    }
    insurance_types_2 {
        int id PK
    }
    insurance_types_3 {
        int id PK
    }
    self_or_family {
        int id PK
    }
    expenses_borne_ratios {
        int id PK
    }
    relationships_with_clinic_user {
        int id PK
    }
    deposits {
        int id PK
        int insurer_id FK
    }
    clinic_users {
        int id PK
    }
    clinic_users ||..o{ insurances : "clinic_user_id"
    expenses_borne_ratios |o..o{ insurances : "expenses_borne_ratio_id"
    insurance_types_1 |o..o{ insurances : "insurance_type_1_id"
    insurance_types_2 |o..o{ insurances : "insurance_type_2_id"
    insurance_types_3 |o..o{ insurances : "insurance_type_3_id"
    insurers |o..o{ insurances : "insurers_id"
    relationships_with_clinic_user |o..o{ insurances : "relationship_with_clinic_user_id"
    self_or_family |o..o{ insurances : "self_or_family_id"
    insurers |o..o{ deposits : "insurer_id"
```

<details>
<summary>全列の名前と型</summary>

**`insurances`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id`、`clinic_user_id`、`insurance_type_1_id`、`insurance_type_2_id`、`insurance_type_3_id`、`self_or_family_id`、`relationship_with_clinic_user_id`、`insurers_id` |
| `datetime` | `created_at`、`updated_at` |
| `bigint(20)` | `insured_number`、`code_number`、`account_number`、`locality_code`、`recipient_code`、`public_funds_payer_code`、`public_funds_recipient_code`、`locality_code_family`、`recipient_code_family` |
| `date` | `license_acquisition_date`、`certification_date`、`issue_date`、`expiry_date` |
| `int(1)` | `expenses_borne_ratio_id` |
| `tinyint(1)` | `is_redeemed`、`is_healthcare_subsidized` |
| `varchar(255)` | `insured_name` |

**`insurers`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `insurer_name`、`postal_code`、`address`、`recipient_name` |
| `varchar(20)` | `insurer_number` |

**`insurance_types_1`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `insurance_type_1` |

**`insurance_types_2`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `insurance_type_2` |

**`insurance_types_3`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `insurance_type_3` |

**`self_or_family`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `subject_type` |

**`expenses_borne_ratios`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `expenses_borne_ratio` |

**`relationships_with_clinic_user`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `relationship` |

**`deposits`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id`、`clinic_user_id`、`insurer_id`、`total_amount`、`selfpay_amount`、`insurance_billing_amount`、`deposit_amount` |
| `varchar(7)` | `year_month` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `insured_name`、`treatment_type` |
| `date` | `therapy_period_start`、`therapy_period_end`、`deposit_date` |
| `text` | `treatment_dates` |

</details>

## 鍼灸の同意

```mermaid
erDiagram
    consents_acupuncture {
        int id PK
        int illness_name_acupuncture_id FK
        int bill_category_id FK
        int outcome_id FK
        int consenting_doctor_id FK
        bigint housecall_reason_id FK
        int clinic_user_id FK
    }
    illnesses_acupuncture {
        int id PK
    }
    housecall_reasons {
        bigint id PK
    }
    bill_categories {
        int id PK
    }
    outcomes {
        int id PK
    }
    doctors {
        int id PK
    }
    clinic_users {
        int id PK
    }
    illnesses_acupuncture |o..o{ consents_acupuncture : "illness_name_acupuncture_id"
    bill_categories |o..o{ consents_acupuncture : "bill_category_id"
    outcomes |o..o{ consents_acupuncture : "outcome_id"
    doctors |o..o{ consents_acupuncture : "consenting_doctor_id"
    housecall_reasons |o..o{ consents_acupuncture : "housecall_reason_id"
    clinic_users ||..o{ consents_acupuncture : "clinic_user_id"
```

<details>
<summary>全列の名前と型</summary>

**`consents_acupuncture`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id`、`clinic_user_id`、`bill_category_id`、`outcome_id`、`illness_name_acupuncture_id`、`first_therapy_content_id`、`condition_id`、`work_scope_type_id`、`consenting_doctor_id` |
| `datetime` | `created_at`、`updated_at` |
| `date` | `consenting_date`、`consenting_start_date`、`consenting_end_date`、`benefit_period_start_date`、`benefit_period_end_date`、`first_care_date`、`reconsenting_expiry`、`onset_and_injury_date` |
| `varchar(255)` | `illness_name_acupuncture_addendum`、`housecall_reason_addendum`、`therapy_period` |
| `tinyint(1)` | `is_housecall_required` |
| `bigint(20) unsigned` | `housecall_reason_id` |

**`illnesses_acupuncture`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `illness_name_acupuncture` |

**`housecall_reasons`**

| SQL型 | 列名 |
| --- | --- |
| `bigint(20) unsigned` | `id` |
| `varchar(255)` | `housecall_reason` |
| `timestamp` | `created_at`、`updated_at` |

**`bill_categories`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `bill_category` |

**`outcomes`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `outcome` |

</details>

## マッサージの同意・身体部位

```mermaid
erDiagram
    consents_massage {
        int id PK
        int injury_and_illness_name_id FK
        int condition_id FK
        int outcome_id FK
        int first_therapy_content_id FK
        int work_scope_type_id FK
        int consenting_doctor_id FK
        int clinic_user_id FK
    }
    bodyparts__consents_massage["bodyparts-consents_massage"] {
        int id PK
        int consents_massage_id FK
        int symtom_1_bodyparts_id FK
        int symtom_2_bodyparts_id FK
        int therapy_type_1_bodyparts_id FK
        int therapy_type_2_bodyparts_id FK
    }
    bodyparts {
        int id PK
    }
    illnesses_massage {
        int id PK
    }
    conditions {
        int id PK
    }
    therapy_contents {
        int id PK
    }
    work_scope_types {
        int id PK
    }
    outcomes {
        int id PK
    }
    doctors {
        int id PK
    }
    clinic_users {
        int id PK
    }
    illnesses_massage |o..o{ consents_massage : "injury_and_illness_name_id"
    conditions |o..o{ consents_massage : "condition_id"
    outcomes |o..o{ consents_massage : "outcome_id"
    therapy_contents |o..o{ consents_massage : "first_therapy_content_id"
    work_scope_types |o..o{ consents_massage : "work_scope_type_id"
    doctors |o..o{ consents_massage : "consenting_doctor_id"
    clinic_users ||..o{ consents_massage : "clinic_user_id"
    consents_massage ||..o{ bodyparts__consents_massage : "consents_massage_id"
    bodyparts |o..o{ bodyparts__consents_massage : "症状・施術の部位（4項目）"
```

<details>
<summary>全列の名前と型</summary>

**`consents_massage`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id`、`clinic_user_id`、`consenting_doctor_id`、`injury_and_illness_name_id`、`bill_category_id`、`outcome_id`、`housecall_reason_id`、`first_therapy_content_id`、`condition_id`、`work_scope_type_id` |
| `datetime` | `created_at`、`updated_at` |
| `date` | `consenting_date`、`consenting_start_date`、`consenting_end_date`、`benefit_period_start_date`、`benefit_period_end_date`、`first_care_date`、`reconsenting_expiry`、`onset_and_injury_date` |
| `tinyint(1)` | `is_symptom_1`、`is_symptom_2`、`is_symptom_3`、`is_therapy_type_1`、`is_therapy_type_2`、`is_housecall_required` |
| `varchar(255)` | `symtom_2_addendum`、`symtom_3_addendum`、`housecall_reason_addendum`、`care_level`、`notes`、`therapy_period` |

**`bodyparts-consents_massage`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id`、`consents_massage_id`、`symtom_1_bodyparts_id`、`symtom_2_bodyparts_id`、`therapy_type_1_bodyparts_id`、`therapy_type_2_bodyparts_id` |
| `datetime` | `created_at`、`updated_at` |

**`bodyparts`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `bodypart` |

**`illnesses_massage`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `illness_name` |

**`conditions`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `condition_name` |

**`therapy_contents`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id` |
| `tinyint(4)` | `therapy_type` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `therapy_content` |

**`work_scope_types`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `work_scope_type` |

</details>

## 施術実績・施術者

```mermaid
erDiagram
    records {
        int id PK
        int bill_category_id FK
        int clinic_user_id FK
        int therapist_id FK
        int therapy_content_id FK
    }
    bodyparts__records["bodyparts-records"] {
        int id PK
        int therapy_type_bodyparts_id FK
        int records_id FK
    }
    therapists {
        int id PK
    }
    bill_categories {
        int id PK
    }
    clinic_users {
        int id PK
    }
    therapy_contents {
        int id PK
    }
    bodyparts {
        int id PK
    }
    bill_categories |o..o{ records : "bill_category_id"
    clinic_users |o..o{ records : "clinic_user_id"
    therapists |o..o{ records : "therapist_id"
    therapy_contents |o..o{ records : "therapy_content_id"
    bodyparts |o..o{ bodyparts__records : "therapy_type_bodyparts_id"
    records ||..o{ bodyparts__records : "records_id"
```

<details>
<summary>全列の名前と型</summary>

**`records`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id`、`clinic_user_id`、`housecall_distance`、`therapy_days`、`therapy_content_id`、`self_fee_id`、`bill_category_id`、`therapist_id` |
| `datetime` | `created_at`、`updated_at` |
| `date` | `date`、`consent_expiry` |
| `time` | `start_time`、`end_time` |
| `varchar(255)` | `therapy_type`、`therapy_category`、`insurance_category`、`abstract` |

**`bodyparts-records`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id`、`records_id`、`therapy_type_bodyparts_id` |
| `datetime` | `created_at`、`updated_at` |

**`therapists`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `last_name`、`first_name`、`last_name_kana`、`first_name_kana`、`postal_code`、`address_1`、`address_2`、`address_3`、`phone`、`cell_phone`、`fax`、`email`、`note` |
| `bigint(20)` | `license_hari_code_number`、`license_kyu_code_number`、`license_massage_code_number`、`member_number` |
| `date` | `license_hari_issued_date`、`license_kyu_issued_date`、`license_massage_issued_date` |

</details>

## 施術計画・報告

```mermaid
erDiagram
    plans {
        int id PK
        int clinic_user_id FK
        int eating_assistance_level_id FK
        int moving_assistance_level_id FK
        int personal_grooming_assistance_level_id FK
        int using_toilet_assistance_level_id FK
        int bathing_assistance_level_id FK
        int walking_assistance_level_id FK
        int using_stairs_assistance_level_id FK
        int changing_clothes_assistance_level_id FK
        int defecation_assistance_level_id FK
        int urination_assistance_level_id FK
    }
    assistance_levels {
        int id PK
    }
    reports {
        int id PK
        int clinic_user_id FK
    }
    clinic_users {
        int id PK
    }
    clinic_users ||..o{ plans : "clinic_user_id"
    assistance_levels |o..o{ plans : "介助度（10項目）"
    clinic_users ||..o{ reports : "clinic_user_id"
```

<details>
<summary>全列の名前と型</summary>

**`plans`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id`、`clinic_user_id`、`eating_assistance_level_id`、`moving_assistance_level_id`、`personal_grooming_assistance_level_id`、`using_toilet_assistance_level_id`、`bathing_assistance_level_id`、`walking_assistance_level_id`、`using_stairs_assistance_level_id`、`changing_clothes_assistance_level_id`、`defecation_assistance_level_id`、`urination_assistance_level_id` |
| `datetime` | `created_at`、`updated_at` |
| `date` | `assessment_date`、`user_and_family_consent_date` |
| `varchar(255)` | `assessor`、`audience`、`eating_assistance_note`、`moving_assistance_note`、`personal_grooming_assistance_note`、`using_toilet_assistance_note`、`bathing_assistance_note`、`walking_assistance_note`、`using_stairs_assistance_note`、`changing_clothes_assistance_note`、`defecation_assistance_note`、`urination_assistance_note`、`communication_note`、`wish_of_user_and_familiy`、`care_purpose`、`rehabilitation_program`、`home_rehabilitation`、`change_since_previous_planning`、`note` |

**`assistance_levels`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `assistance_level` |

**`reports`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id`、`clinic_user_id` |
| `datetime` | `created_at`、`updated_at` |
| `date` | `service_provide_month` |
| `varchar(1000)` | `subjective_symptom_and_wish`、`objective_symptom`、`therapy_content`、`therapy_plan` |

</details>

## 文書・施術所・料金

```mermaid
erDiagram
    documents {
        int id PK
    }
    document_association {
        int id PK
        int document_id_2 FK
        int document_id_1
    }
    clinic_info {
        int id PK
        varchar clinic_name
    }
    license {
        int id PK
        varchar license
    }
    self_fees {
        int id PK
        varchar self_fee_name
        int amount
    }
    treatment_fees {
        int id PK
        date period_start
        date period_end
    }
    documents |o..o{ document_association : "document_id_2"
```

`document_association`の2つの文書IDのうち、`documents.id`への外部キーは`document_id_2`に定義されている。

<details>
<summary>全列の名前と型</summary>

**`documents`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `document_category`、`document_name` |
| `text` | `content` |
| `decimal(5,1)` | `font_size` |
| `decimal(5,2)` | `line_height` |
| `double` | `content_start_y` |
| `tinyint(1)` | `show_patient_info` |
| `varchar(100)` | `patient_name`、`patient_illness` |

**`document_association`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id`、`document_id_1`、`document_id_2` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `comment` |

**`clinic_info`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id`、`bank_code`、`bank_branch_code`、`bank_account_number`、`license_hari_number`、`license_kyu_number`、`license_massage_number`、`therapist_number`、`medical_institution_number` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `clinic_name`、`owner_last_name`、`owner_first_name`、`postal_code`、`address_1`、`address_2`、`address_3`、`phone`、`cellphone`、`freephone`、`fax`、`email`、`website_url`、`bank_name`、`bank_branch_name`、`bank_account_name`、`bank_account_name_kana`、`billing_prefecture`、`document_formats` |
| `date` | `owner_birthday`、`license_hari_issued_date`、`license_kyu_issued_date`、`license_massage_issued_date` |
| `time` | `business_hours_start`、`business_hours_end` |
| `tinyint(1)` | `closed_day_monday`、`closed_day_tuesday`、`closed_day_wednesday`、`closed_day_thursday`、`closed_day_friday`、`closed_day_saturday`、`closed_day_sunday`、`should_round_amount` |
| `varchar(50)` | `bank_account_type`、`health_center_registerd_location` |

**`license`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `license` |

**`self_fees`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id`、`amount` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `self_fee_name` |

**`treatment_fees`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id`、`hari_first`、`hari_normal`、`hari_and_elec_needle_first`、`hari_and_elec_needle_normal`、`kyu_first`、`kyu_normal`、`kyu_and_elec_moxa_heater_first`、`kyu_and_elec_moxa_heater_normal`、`hari_and_kyu_first`、`hari_and_kyu_normal`、`hari_and_kyu_elec_ray_first`、`hari_and_kyu_elec_ray_normal`、`housecall_max_2km_first`、`housecall_max_2km_normal`、`housecall_additional_max_4km_first`、`housecall_additional_max_4km_normal`、`massage_trunk_first`、`massage_trunk_normal`、`massage_upper_limb_r_first`、`massage_upper_limb_r_normal`、`massage_upper_limb_l_first`、`massage_upper_limb_l_normal`、`massage_lower_limb_r_first`、`massage_lower_limb_r_normal`、`massage_lower_limb_l_first`、`massage_lower_limb_l_normal`、`manual_correction_first`、`manual_correction_normal`、`fomentation_first`、`fomentation_normal`、`fomentation_and_elec_ray_first`、`fomentation_and_elec_ray_normal` |
| `datetime` | `created_at`、`updated_at` |
| `date` | `period_start`、`period_end` |

</details>

## アカウント・お知らせ・システム管理

```mermaid
erDiagram
    user_accounts {
        int id PK
        varchar login_id
    }
    notices {
        bigint id PK
        varchar title
    }
    notice_reads {
        bigint id PK
        bigint user_id
        bigint notice_id
    }
    sessions {
        varchar id PK
        int last_activity
    }
    migrations {
        int id PK
        varchar migration
    }
```

`notice_reads`には`(user_id, notice_id)`の複合UNIQUE制約があり、同じ組み合わせの重複を防ぐ。どちらの列にも外部キー制約はない。

<details>
<summary>全列の名前と型</summary>

**`user_accounts`**

| SQL型 | 列名 |
| --- | --- |
| `int(11)` | `id`、`is_admin` |
| `datetime` | `created_at`、`updated_at` |
| `varchar(255)` | `name`、`login_id`、`password`、`plain_password`、`remember_token` |
| `timestamp` | `last_login_at` |

**`notices`**

| SQL型 | 列名 |
| --- | --- |
| `bigint(20) unsigned` | `id` |
| `timestamp` | `created_at`、`updated_at` |
| `varchar(255)` | `title` |
| `text` | `content` |

**`notice_reads`**

| SQL型 | 列名 |
| --- | --- |
| `bigint(20) unsigned` | `id`、`user_id`、`notice_id` |
| `timestamp` | `created_at`、`updated_at` |

**`sessions`**

| SQL型 | 列名 |
| --- | --- |
| `varchar(255)` | `id` |
| `bigint(20) unsigned` | `user_id` |
| `varchar(45)` | `ip_address` |
| `text` | `user_agent` |
| `longtext` | `payload` |
| `int(11)` | `last_activity` |

**`migrations`**

| SQL型 | 列名 |
| --- | --- |
| `int(10) unsigned` | `id` |
| `varchar(255)` | `migration` |
| `int(11)` | `batch` |

</details>
