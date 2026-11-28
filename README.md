# sf-cert-journey-app

> A Salesforce app built **while studying for the Platform App Builder exam** — each week adds a new layer that covers exactly one exam domain.

Built by [Marcelo Gaete](https://www.linkedin.com/in/marcelo-gaete-492195190/) · Salesforce Technical Lead @ GFT Technologies

---

## What is this?

A **Cert Tracker** app running on a Salesforce Developer Org. It tracks certifications, study sessions, and exam topics — but the real point is that every feature maps to an App Builder exam domain:

| Week | Feature built | Exam domain covered |
|---|---|---|
| 1 | Custom Objects + Relationships + Formula Fields | Data Modeling (22%) |
| 2 | Record-Triggered Flows + Screen Flow + Approval Process | Business Logic (28%) |
| 3 | Validation Rules + Formula Fields + Order of Execution | Business Logic (28%) |
| 4 | Lightning App + Dynamic Forms + Dashboard | User Interface (17%) |
| 5 | Change Set deployment to sandbox | App Deployment (10%) |

---

## Data Model

```
Certification__c
│
├── Study_Session__c  (Master-Detail)
│   ├── Date__c
│   ├── Duration_Minutes__c
│   ├── Quality_Rating__c
│   ├── Topics_Covered__c
│   └── Notes__c
│
└── Exam_Topic__c  (Master-Detail)
    ├── Weight_Percent__c
    ├── Confidence_Level__c
    ├── Trailhead_URL__c
    └── Study_Notes__c

Certification__c Formula Fields:
  ├── Study_Hours__c       = Total_Study_Minutes__c / 60
  ├── Days_Until_Exam__c   = Target_Date__c - TODAY()
  └── Total_Study_Minutes__c  (Roll-Up SUM from Study_Session__c)
```

**Why Master-Detail and not Lookup?**
- Enables Roll-Up Summary Fields on `Certification__c`
- Child records are deleted when parent is deleted
- Sharing model is controlled by parent

---

## Automation (Flows)

### Flow 1 — Cert Status Auto-Update *(Week 2)*
- **Type:** Record-Triggered (Before Save)
- **Trigger:** Study_Session__c created
- **Action:** Updates `Last_Study_Date__c` on the related Certification
- **Why Before Save:** Only updates the same record's parent — no new DML transaction needed

### Flow 2 — Log Study Session Screen Flow *(Week 2)*
- **Type:** Screen Flow launched from Certification record page
- **Screen 1:** Select topics covered
- **Screen 2:** Duration + quality rating
- **Action:** Creates Study_Session__c record

### Flow 3 — Daily Study Reminder *(Week 2)*
- **Type:** Schedule-Triggered (daily at 7:00 AM)
- **Condition:** No Study_Session logged today for active Certifications
- **Action:** Send email reminder

---

## Validation Rules *(Week 3)*

| Object | Rule | Logic |
|---|---|---|
| Study_Session__c | No future dates | `Date__c > TODAY()` |
| Study_Session__c | Max 8 hours | `Duration_Minutes__c > 480` |
| Study_Session__c | Notes required for low quality | `Quality_Rating__c = "1 - Poor" \|\| Quality_Rating__c = "2 - Fair"` AND `ISBLANK(Notes__c)` |

---

## Key Exam Concepts Demonstrated

### Order of Execution (most important for the exam)
```
1. System Validation (required fields, field format)
2. Before-save Flows          ← our Flow 1 runs here
3. Before Triggers (Apex)
4. System Validation (again)
5. Duplicate Rules
6. Saved to DB (no commit yet)
7. After Triggers
8. Workflow Rules (legacy)
9. After-save Flows
10. Roll-Up Summary recalc   ← Total_Study_Minutes__c updates here
11. Commit to DB
12. Post-commit: async emails
```

### Lookup vs Master-Detail — decision used in this project
| | Lookup | Master-Detail |
|---|---|---|
| Child without parent | ✅ Allowed | ❌ Not allowed |
| Roll-Up Summary | ❌ No | ✅ Yes |
| Sharing | Independent | Inherited from parent |
| Cascade delete | ❌ No | ✅ Yes |
| Max per object | Many | 2 |

---

## How to deploy to your org

```bash
# Authenticate to your org
sf org login web --alias my-dev-org

# Deploy all metadata
sf project deploy start --source-dir force-app --target-org my-dev-org

# Open the org
sf org open --target-org my-dev-org
```

---

## Follow the build

I'm documenting every week of this build on LinkedIn:
👉 [linkedin.com/in/marcelo-gaete-492195190](https://www.linkedin.com/in/marcelo-gaete-492195190/)

Topics covered each week match the exam domains — if you're studying for Platform App Builder, follow along.

---

## Tech Stack

![Salesforce](https://img.shields.io/badge/Salesforce-00A1E0?style=flat-square&logo=salesforce&logoColor=white)
![Flow Builder](https://img.shields.io/badge/Flow_Builder-00A1E0?style=flat-square&logo=salesforce&logoColor=white)
![SFDX](https://img.shields.io/badge/SFDX-CLI-333?style=flat-square)
![XML](https://img.shields.io/badge/Metadata_XML-333?style=flat-square)
