# データベース - ER図

RailwayのDB（MySQL 9.7.4）の構造（2026-12-08時点）。

- 線は外部キー制約がある関連だけ
- Laravelの管理用テーブル（cache・cache_locks・migrations・sessions）は省略

```mermaid
erDiagram

  assistance_levels["assistance_levels（要介助度）"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) assistance_level
  }
  bill_categories["bill_categories（請求区分）"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) bill_category
  }
  bodyparts["bodyparts（身体部位）"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) bodypart
  }
  bodyparts__consents_massage["bodyparts-consents_massage（M:N型リレーション中間テーブル（身体部位 − 同意医師履歴(あんま・マッサージ)））"] {
    int id PK
    datetime created_at
    datetime updated_at
    int consents_massage_id FK
    int symtom_1_bodyparts_id FK
    int symtom_2_bodyparts_id FK
    int therapy_type_1_bodyparts_id FK
    int therapy_type_2_bodyparts_id FK
  }
  bodyparts__records["bodyparts-records（M:N型リレーション中間テーブル（身体部位 − 実績データ））"] {
    int id PK "Primary Key"
    datetime created_at
    datetime updated_at
    int records_id FK
    int therapy_type_bodyparts_id FK
  }
  caremanagers["caremanagers（ケアマネ）"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) last_name
    varchar(255) first_name
    varchar(255) last_name_kana
    varchar(255) first_name_kana
    int service_providers_id FK
    varchar(255) postal_code
    varchar(255) address_1
    varchar(255) address_2
    varchar(255) address_3
    varchar(255) phone
    varchar(255) cell_phone
    varchar(255) fax
    varchar(255) email
    varchar(255) note
  }
  clinic_info["clinic_info（自社情報）"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) clinic_name
    varchar(255) owner_last_name
    varchar(255) owner_first_name
    date owner_birthday
    varchar(255) postal_code
    varchar(255) address_1
    varchar(255) address_2
    varchar(255) address_3
    varchar(255) phone
    varchar(255) cellphone
    varchar(255) freephone
    varchar(255) fax
    varchar(255) email
    varchar(255) website_url
    time business_hours_start
    time business_hours_end
    tinyint(1) closed_day_monday
    tinyint(1) closed_day_tuesday
    tinyint(1) closed_day_wednesday
    tinyint(1) closed_day_thursday
    tinyint(1) closed_day_friday
    tinyint(1) closed_day_saturday
    tinyint(1) closed_day_sunday
    varchar(50) bank_account_type
    varchar(255) bank_name
    varchar(255) bank_branch_name
    varchar(255) bank_account_name
    varchar(255) bank_account_name_kana
    int bank_code
    int bank_branch_code
    int bank_account_number
    varchar(50) health_center_registerd_location
    int license_hari_number
    date license_hari_issued_date
    int license_kyu_number
    date license_kyu_issued_date
    int license_massage_number
    date license_massage_issued_date
    varchar(255) billing_prefecture
    int therapist_number
    int medical_institution_number
    tinyint(1) should_round_amount
    varchar(255) document_formats
  }
  clinic_users["clinic_users（利用者）"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) last_name
    varchar(255) first_name
    varchar(255) last_kana
    varchar(255) first_kana
    date birthday
    int age
    int gender_id FK
    varchar(255) postal_code
    varchar(255) address_1
    varchar(255) address_2
    varchar(255) address_3
    varchar(255) phone
    varchar(255) cell_phone
    varchar(255) fax
    varchar(255) email
    int housecall_distance
    int housecall_additional_distance
    tinyint(1) is_redeemed
    int application_count
    varchar(255) note
  }
  conditions["conditions（発病負傷経過）"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) condition_name
  }
  consents_acupuncture["consents_acupuncture（同意医師履歴情報（はり・きゅう））"] {
    int id PK
    datetime created_at
    datetime updated_at
    int clinic_user_id FK
    date consenting_date
    date consenting_start_date
    date consenting_end_date
    date benefit_period_start_date
    date benefit_period_end_date
    date first_care_date
    date reconsenting_expiry
    int bill_category_id FK
    int outcome_id FK
    int illness_name_acupuncture_id FK
    varchar(255) illness_name_acupuncture_addendum
    tinyint(1) is_housecall_required
    bigint_unsigned housecall_reason_id FK
    varchar(255) housecall_reason_addendum
    varchar(255) therapy_period
    int first_therapy_content_id
    int condition_id
    int work_scope_type_id
    date onset_and_injury_date
    int consenting_doctor_id FK
  }
  consents_massage["consents_massage（同意医師履歴（あんま・マッサージ））"] {
    int id PK
    datetime created_at
    datetime updated_at
    int clinic_user_id FK
    int consenting_doctor_id FK
    date consenting_date
    date consenting_start_date
    date consenting_end_date
    date benefit_period_start_date
    date benefit_period_end_date
    date first_care_date
    int injury_and_illness_name_id FK
    date reconsenting_expiry
    int bill_category_id
    int outcome_id FK
    tinyint(1) is_symptom_1
    tinyint(1) is_symptom_2
    varchar(255) symtom_2_addendum
    tinyint(1) is_symptom_3
    varchar(255) symtom_3_addendum
    tinyint(1) is_therapy_type_1
    tinyint(1) is_therapy_type_2
    tinyint(1) is_housecall_required
    int housecall_reason_id
    varchar(255) housecall_reason_addendum
    varchar(255) care_level
    varchar(255) notes
    varchar(255) therapy_period
    int first_therapy_content_id FK
    int condition_id FK
    int work_scope_type_id FK
    date onset_and_injury_date
  }
  deposits["deposits（入金管理）"] {
    int id PK
    int clinic_user_id
    varchar(7) year_month
    datetime created_at
    datetime updated_at
    int insurer_id FK
    varchar(255) insured_name
    date therapy_period_start
    date therapy_period_end
    varchar(255) treatment_type
    text treatment_dates
    int total_amount
    int selfpay_amount
    int insurance_billing_amount
    int deposit_amount
    date deposit_date
  }
  doctors["doctors（医師）"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) last_name
    varchar(255) first_name
    varchar(255) last_name_kana
    varchar(255) first_name_kana
    int medical_institutions_id FK
    varchar(255) postal_code
    varchar(255) address_1
    varchar(255) address_2
    varchar(255) address_3
    varchar(255) phone
    varchar(255) cell_phone
    varchar(255) fax
    varchar(255) email
    varchar(255) note
  }
  document_association["document_association（文書関連付け）"] {
    int id PK
    datetime created_at
    datetime updated_at
    int document_id_1
    int document_id_2 FK
    varchar(255) comment "文書名称コメント"
  }
  documents["documents（文書）"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) document_category
    varchar(255) document_name
    text content
    decimal(5-1) font_size
    decimal(5-2) line_height
    double content_start_y
    tinyint(1) show_patient_info
    varchar(100) patient_name
    varchar(100) patient_illness
  }
  expenses_borne_ratios["expenses_borne_ratios（一部負担金の割合）"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) expenses_borne_ratio
  }
  gender["gender（性別）"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) gender
  }
  housecall_reasons["housecall_reasons"] {
    bigint_unsigned id PK
    varchar(255) housecall_reason
    timestamp created_at
    timestamp updated_at
  }
  illnesses_acupuncture["illnesses_acupuncture（病名（はり・きゅう））"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) illness_name_acupuncture
  }
  illnesses_massage["illnesses_massage（傷病名（あんま・マッサージ））"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) illness_name
  }
  insurance_types_1["insurance_types_1（保険種別１）"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) insurance_type_1
  }
  insurance_types_2["insurance_types_2（保険種別２）"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) insurance_type_2
  }
  insurance_types_3["insurance_types_3（保険種別３）"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) insurance_type_3
  }
  insurances["insurances（保険情報）"] {
    int id PK
    datetime created_at
    datetime updated_at
    int clinic_user_id FK
    int insurance_type_1_id FK
    int insurance_type_2_id FK
    int insurance_type_3_id FK
    int self_or_family_id FK
    bigint insured_number
    bigint code_number
    bigint account_number
    bigint locality_code
    bigint recipient_code
    date license_acquisition_date
    date certification_date
    date issue_date
    int expenses_borne_ratio_id FK
    date expiry_date
    tinyint(1) is_redeemed
    varchar(255) insured_name
    int relationship_with_clinic_user_id FK
    tinyint(1) is_healthcare_subsidized
    bigint public_funds_payer_code
    bigint public_funds_recipient_code
    bigint locality_code_family
    bigint recipient_code_family
    int insurers_id FK
  }
  insurers["insurers（保険者）"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) insurer_name
    varchar(20) insurer_number
    varchar(255) postal_code
    varchar(255) address
    varchar(255) recipient_name
  }
  license["license（資格種類）"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) license
  }
  medical_institutions["medical_institutions（医療機関名）"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) medical_institution_name
  }
  notice_reads["notice_reads"] {
    bigint_unsigned id PK
    bigint_unsigned user_id
    bigint_unsigned notice_id
    timestamp created_at
    timestamp updated_at
  }
  notices["notices"] {
    bigint_unsigned id PK
    timestamp created_at
    timestamp updated_at
    varchar(255) title
    text content
  }
  outcomes["outcomes（転帰）"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) outcome
  }
  plans["plans（計画情報）"] {
    int id PK
    datetime created_at
    datetime updated_at
    int clinic_user_id FK
    date assessment_date
    varchar(255) assessor
    varchar(255) audience
    int eating_assistance_level_id FK
    varchar(255) eating_assistance_note
    int moving_assistance_level_id FK
    varchar(255) moving_assistance_note
    int personal_grooming_assistance_level_id FK
    varchar(255) personal_grooming_assistance_note
    int using_toilet_assistance_level_id FK
    varchar(255) using_toilet_assistance_note
    int bathing_assistance_level_id FK
    varchar(255) bathing_assistance_note
    int walking_assistance_level_id FK
    varchar(255) walking_assistance_note
    int using_stairs_assistance_level_id FK
    varchar(255) using_stairs_assistance_note
    int changing_clothes_assistance_level_id FK
    varchar(255) changing_clothes_assistance_note
    int defecation_assistance_level_id FK
    varchar(255) defecation_assistance_note
    int urination_assistance_level_id FK
    varchar(255) urination_assistance_note
    varchar(255) communication_note
    varchar(255) wish_of_user_and_familiy
    varchar(255) care_purpose
    varchar(255) rehabilitation_program
    varchar(255) home_rehabilitation
    varchar(255) change_since_previous_planning
    varchar(255) note
    date user_and_family_consent_date
  }
  records["records（実績データ）"] {
    int id PK
    datetime created_at
    datetime updated_at
    int clinic_user_id FK
    date date
    time start_time
    time end_time
    varchar(255) therapy_type
    varchar(255) therapy_category
    varchar(255) insurance_category
    int housecall_distance
    int therapy_days
    date consent_expiry
    int therapy_content_id FK
    int self_fee_id
    int bill_category_id FK
    int therapist_id FK
    varchar(255) abstract
  }
  relationships_with_clinic_user["relationships_with_clinic_user（利用者との続柄）"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) relationship
  }
  reports["reports（報告書データ）"] {
    int id PK
    datetime created_at
    datetime updated_at
    int clinic_user_id FK
    date service_provide_month
    varchar(1000) subjective_symptom_and_wish
    varchar(1000) objective_symptom
    varchar(1000) therapy_content
    varchar(1000) therapy_plan
  }
  self_fees["self_fees（自費施術料金）"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) self_fee_name
    int amount
  }
  self_or_family["self_or_family（本人・家族）"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) subject_type
  }
  service_providers["service_providers（サービス事業者名）"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) service_provider_name
  }
  therapists["therapists（施術者）"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) last_name
    varchar(255) first_name
    varchar(255) last_name_kana
    varchar(255) first_name_kana
    varchar(255) postal_code
    varchar(255) address_1
    varchar(255) address_2
    varchar(255) address_3
    varchar(255) phone
    varchar(255) cell_phone
    varchar(255) fax
    varchar(255) email
    bigint license_hari_code_number
    date license_hari_issued_date
    bigint license_kyu_code_number
    date license_kyu_issued_date
    bigint license_massage_code_number
    date license_massage_issued_date
    bigint member_number
    varchar(255) note
  }
  therapy_contents["therapy_contents（施術内容）"] {
    int id PK
    tinyint therapy_type "1:はり･きゅう, 2:あんま･マッサージ"
    datetime created_at
    datetime updated_at
    varchar(255) therapy_content
  }
  treatment_fees["treatment_fees（施術料金）"] {
    int id PK
    datetime created_at
    datetime updated_at
    int hari_first
    int hari_normal
    int hari_and_elec_needle_first
    int hari_and_elec_needle_normal
    int kyu_first
    int kyu_normal
    int kyu_and_elec_moxa_heater_first
    int kyu_and_elec_moxa_heater_normal
    int hari_and_kyu_first
    int hari_and_kyu_normal
    int hari_and_kyu_elec_ray_first
    int hari_and_kyu_elec_ray_normal
    int housecall_max_2km_first
    int housecall_max_2km_normal
    int housecall_additional_max_4km_first
    int housecall_additional_max_4km_normal
    int massage_trunk_first
    int massage_trunk_normal
    int massage_upper_limb_r_first
    int massage_upper_limb_r_normal
    int massage_upper_limb_l_first
    int massage_upper_limb_l_normal
    int massage_lower_limb_r_first
    int massage_lower_limb_r_normal
    int massage_lower_limb_l_first
    int massage_lower_limb_l_normal
    int manual_correction_first
    int manual_correction_normal
    int fomentation_first
    int fomentation_normal
    int fomentation_and_elec_ray_first
    int fomentation_and_elec_ray_normal
    date period_start
    date period_end
  }
  user_accounts["user_accounts（システムユーザー（システム管理者が作成））"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) name
    varchar(255) login_id
    varchar(255) password
    varchar(255) plain_password
    varchar(255) remember_token
    timestamp last_login_at "前回ログイン日時"
    int is_admin
  }
  work_scope_types["work_scope_types（業務上外等区分）"] {
    int id PK
    datetime created_at
    datetime updated_at
    varchar(255) work_scope_type
  }
  consents_massage ||--o{ bodyparts__consents_massage : "consents_massage_id"
  bodyparts |o--o{ bodyparts__consents_massage : "symtom_1_bodyparts_id"
  bodyparts |o--o{ bodyparts__consents_massage : "symtom_2_bodyparts_id"
  bodyparts |o--o{ bodyparts__consents_massage : "therapy_type_1_bodyparts_id"
  bodyparts |o--o{ bodyparts__consents_massage : "therapy_type_2_bodyparts_id"
  records ||--o{ bodyparts__records : "records_id"
  bodyparts |o--o{ bodyparts__records : "therapy_type_bodyparts_id"
  service_providers |o--o{ caremanagers : "service_providers_id"
  gender |o--o{ clinic_users : "gender_id"
  bill_categories |o--o{ consents_acupuncture : "bill_category_id"
  clinic_users ||--o{ consents_acupuncture : "clinic_user_id"
  doctors |o--o{ consents_acupuncture : "consenting_doctor_id"
  housecall_reasons |o--o{ consents_acupuncture : "housecall_reason_id"
  illnesses_acupuncture |o--o{ consents_acupuncture : "illness_name_acupuncture_id"
  outcomes |o--o{ consents_acupuncture : "outcome_id"
  clinic_users ||--o{ consents_massage : "clinic_user_id"
  conditions |o--o{ consents_massage : "condition_id"
  doctors |o--o{ consents_massage : "consenting_doctor_id"
  therapy_contents |o--o{ consents_massage : "first_therapy_content_id"
  illnesses_massage |o--o{ consents_massage : "injury_and_illness_name_id"
  outcomes |o--o{ consents_massage : "outcome_id"
  work_scope_types |o--o{ consents_massage : "work_scope_type_id"
  insurers |o--o{ deposits : "insurer_id"
  medical_institutions |o--o{ doctors : "medical_institutions_id"
  documents |o--o{ document_association : "document_id_2"
  clinic_users ||--o{ insurances : "clinic_user_id"
  expenses_borne_ratios |o--o{ insurances : "expenses_borne_ratio_id"
  insurance_types_1 |o--o{ insurances : "insurance_type_1_id"
  insurance_types_2 |o--o{ insurances : "insurance_type_2_id"
  insurance_types_3 |o--o{ insurances : "insurance_type_3_id"
  insurers |o--o{ insurances : "insurers_id"
  relationships_with_clinic_user |o--o{ insurances : "relationship_with_clinic_user_id"
  self_or_family |o--o{ insurances : "self_or_family_id"
  assistance_levels |o--o{ plans : "bathing_assistance_level_id"
  assistance_levels |o--o{ plans : "changing_clothes_assistance_level_id"
  clinic_users ||--o{ plans : "clinic_user_id"
  assistance_levels |o--o{ plans : "defecation_assistance_level_id"
  assistance_levels |o--o{ plans : "eating_assistance_level_id"
  assistance_levels |o--o{ plans : "moving_assistance_level_id"
  assistance_levels |o--o{ plans : "personal_grooming_assistance_level_id"
  assistance_levels |o--o{ plans : "urination_assistance_level_id"
  assistance_levels |o--o{ plans : "using_stairs_assistance_level_id"
  assistance_levels |o--o{ plans : "using_toilet_assistance_level_id"
  assistance_levels |o--o{ plans : "walking_assistance_level_id"
  bill_categories |o--o{ records : "bill_category_id"
  clinic_users |o--o{ records : "clinic_user_id"
  therapists |o--o{ records : "therapist_id"
  therapy_contents |o--o{ records : "therapy_content_id"
  clinic_users ||--o{ reports : "clinic_user_id"
```
