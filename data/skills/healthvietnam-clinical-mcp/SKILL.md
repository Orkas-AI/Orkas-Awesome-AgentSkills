---
name: healthvietnam-clinical-mcp
description_zh: "连接 HealthVietnam 零认证 Streamable HTTP MCP 服务端（https://healthvietnam.com/mcp）获取 12 个只读健康计算与临床资料工具：支持 WHO 亚太 BMI/TDEE（>=23 超重 / >=25 肥胖）、CKD-EPI 2021 eGFR、ADAG HbA1c-eAG、FIB-4、HOMA-IR 计算，严格执行 Zero-PHI 隐私边界与急症红旗提示；适合"查亚太 BMI 标准""计算 eGFR""连接健康 MCP 服务端"；触发词：HealthVietnam、临床计算、WHO 亚太 BMI、eGFR、Zero-PHI、MCP"
description_en: "Connect to HealthVietnam's zero-auth Streamable HTTP MCP server (https://healthvietnam.com/mcp) for 12 read-only clinical calculation and bilingual directory tools covering WHO Asia-Pacific BMI/TDEE (>=23 overweight / >=25 obese), CKD-EPI 2021 eGFR, ADAG HbA1c-eAG, FIB-4, and HOMA-IR with strict Zero-PHI guardrails and emergency red-flag escalation; For: 'calculate WHO Asia-Pacific BMI', 'check CKD-EPI 2021 eGFR methodology', 'connect HealthVietnam MCP'; Triggers: HealthVietnam, clinical calculator, WHO Asia-Pacific BMI, eGFR, Zero-PHI, remote MCP"
category: "data"
---

# healthvietnam-clinical-mcp

Integration and methodology skill for [HealthVietnam](https://github.com/healthvietnam/healthvietnam.com) and its zero-authentication Streamable HTTP MCP endpoint (`https://healthvietnam.com/mcp`).

## Guardrails

- **Zero-PHI:** Never pass personal names, phone numbers, national IDs, dates of birth, or identifiable patient records to public endpoints. Use anonymized bounded numeric inputs only.
- **Guideline accuracy:** Distinguish WHO Asia-Pacific BMI cutoffs (`>= 23.0` overweight, `>= 25.0` obesity) from global cohorts, and attribute formula models accurately (CKD-EPI 2021 race-free eGFR, ADAG HbA1c-eAG, FIB-4, HOMA-IR).
- **Non-diagnostic & urgent escalation:** Outputs are strictly educational; chest pain, acute dyspnea, stroke signs, anaphylaxis, or shock require immediate emergency care (`115` in Vietnam).

## Tools (`https://healthvietnam.com/mcp`)

- `calculate_health_metric`, `recommend_clinical_tools`, `get_clinical_methodology`, `get_health_quiz_methodology` (`41` calculators/screeners total, `16` interactive web calculators at `https://healthvietnam.com/en/tools`).
- `search_medical_guides`, `get_medical_knowledge_graph`, `search_medical_hubs`, `list_health_topics`, `search_medical_directory`, `search_healthcare_jobs`, `get_career_knowledge_graph`, `calculate_vn_salary_benefits` across `15` locales (`8` live site editions + `7` gateway locales).
