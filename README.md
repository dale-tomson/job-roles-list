# job-roles-list

A structured dataset of industry-standard job titles, expanded with realistic seniority levels and career progression variants.

## Overview

The dataset starts from a base list of **357 generic job titles** across a wide range of industries and expands each into its real-world title variants — where those variants genuinely exist. Roles that are already specific specializations, or where seniority is not conventionally expressed through title prefixes, are kept as-is.

| Stat | Value |
|---|---|
| Base job titles | 357 |
| Titles with expanded variants | 166 |
| Titles kept as-is | 191 |
| Total title variants | 1,037 |

## Files

| File | Description |
|---|---|
| `job-titles.json` | Original flat list of 357 base job titles |
| `expanded-job-titles.json` | Object mapping each base title to an array of its industry-standard variants |

## Structure

`expanded-job-titles.json` is a JSON object where each key is a base job title and the value is an array of variants:

```json
{
  "Software Engineer": [
    "Junior Software Engineer",
    "Software Engineer",
    "Senior Software Engineer",
    "Staff Software Engineer",
    "Principal Software Engineer",
    "Lead Software Engineer",
    "Software Engineer I",
    "Software Engineer II",
    "Software Engineer III",
    "Distinguished Software Engineer"
  ],
  "Adult Nurse": [
    "Adult Nurse"
  ]
}
```

## Expansion Logic

Different industries use different conventions for expressing seniority and progression. The expansion applies the appropriate track per role category rather than a one-size-fits-all prefix approach.

| Category | Progression Pattern |
|---|---|
| Software Engineering | Junior → Mid → Senior → Staff → Principal → Lead → I/II/III → Distinguished |
| Data & Analytics | Associate → Mid → Senior → Staff → Principal → Lead → I/II/III |
| General Engineering | Graduate → Mid → Senior → Principal → Lead → Chief |
| Medical & Clinical | Student/Foundation → Junior → Mid → Senior → Specialist → Lead → Consultant |
| Legal | Trainee/Pupil → Mid → Senior → Associate → Partner / KC |
| Finance & Accounting | Junior → Associate → Mid → Senior → Lead → Principal → Chief |
| Architecture | Part I/II Asst → Architect → Senior → Associate → Associate Director → Director |
| Teaching | Trainee → NQT → Mid → Senior → Head of Department → Head Teacher |
| Higher Education | Associate Lecturer → Lecturer → Senior Lecturer → Reader → Professor |
| Management | Assistant → Deputy → Mid → Senior → Group → Regional → General |
| Creative & Design | Junior → Mid → Senior → Lead → Principal |
| Consulting | Analyst → Associate → Consultant → Senior → Manager → Principal → Partner |

## Titles Kept As-Is

Roles are left unexpanded when they are already a specific specialization, or where leveling is governed by professional registration, internal grade structures, or licensing rather than title prefixes. Examples:

- **Nursing specializations** — `Adult Nurse`, `Children's Nurse`, `Mental Health Nurse` etc. Seniority tracks exist on `Nurse`, not the specialty name.
- **Therapy specializations** — `Music Therapist`, `AromaTherapist`, `PhysioTherapist` etc. Level is determined by professional registration bodies.
- **Uniformed & enforcement roles** — `Police Officer`, `Firefighter`, `Prison Officer`, `Air Traffic Controller`. Rank structures are internal and not reflected in public-facing titles.
- **Government & civil service** — `Border Force Officer`, `Civil Service Administrator`, `Diplomatic Service`. Grades are internal classifications.
- **Clinical & regulatory roles** — `Clinical Scientist`, `Regulatory Affairs Officer`, `Pharmacovigilance Officer`. Titles are qualification-gated.

## Use Cases

- Populating job title dropdowns and autocomplete fields
- Resume parsing and normalisation
- HR systems and applicant tracking
- Career mapping and skills taxonomy tools
- Recruiting search and candidate matching

## Contributing

If a title is missing a variant that is genuinely used in industry, or if an expansion looks incorrect for a specific region or sector, please open an issue or submit a pull request.
