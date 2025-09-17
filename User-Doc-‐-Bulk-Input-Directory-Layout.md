# Bulk Input Directory Layout for MAR-DID

This document describes the required directory structure for bulk importing data into the Maritimes Datashop Inventory Dashboard (Mar-DID). Please follow this structure to ensure your data is ingested correctly by the system.

## Top-Level (Root) Directory

The root of your import directory must be named:

```
MAR-DID
```

## Mission Level

Inside `MAR-DID`, create a subdirectory for each mission. The mission directory **must** match the mission name exactly as it appears in the Mar-DID application (e.g., `CAR2025002`).

```
MAR-DID/
└── CAR2025002/
```

## Required Subdirectories per Mission

Within each mission directory, organize your data using the following subdirectories:

- **CTD/** — Contains CTD-related files, organized into these subfolders:
  - **BTL/** — Contains `.btl` and `.ros` files holding processed bottle data.
  - **CALIB/** — Contains calibration files (may be out of date).
  - **CNV/** — Created by CTDDAP; contains processed `.cnv` files.
  - **IGOS/** — Created by CTDDAP.
  - **ODF/** — Created by CTDDAP.
  - **QAT/** — Created by CTDDAP; contains `.qat` files (CSV tabular data).
  - **CTDDATA/** — Contains all processed data before sorting, such as `.sn` files and `.XMLCONF`.
  - **RAW_DATA/** — Contains raw CTD data: `.hex`, `.bl`, `.XMLCONF`, `.hdr`, and other raw files.
- **Biochem/** — Contains sample files (e.g., biological or chemical sample data).
- **Metadata/** — Contains supporting documentation:
  - Event metadata
  - Photos
  - Scanned logs
- **Other/** — For large datasets or data types not covered by the above.

### Example Directory Structure

```
MAR-DID/
└── CAR2025002/
    ├── CTD/
    │   ├── BTL/
    │   │   ├── profile1.btl
    │   │   ├── profile1.ros
    │   ├── CALIB/
    │   │   └── calib_2024.txt
    │   ├── CNV/
    │   │   └── cast001.cnv
    │   ├── IGOS/
    │   │   └── cast001.igos
    │   ├── ODF/
    │   │   └── cast001.odf
    │   ├── QAT/
    │   │   └── cast001.qat
    │   ├── CTDDATA/
    │   │   ├── file1.sn
    │   │   ├── file1.XMLCONF
    │   ├── RAW_DATA/
    │   │   ├── cast001.hex
    │   │   ├── cast001.bl
    │   │   ├── cast001.XMLCONF
    │   │   ├── cast001.hdr
    │   └── ...
    ├── Biochem/
    │   ├── biochem_samples_2025.xlsx
    ├── Metadata/
    │   ├── events/
    │   │   ├── 20250501.log
    │   │   ├── 20250501.csv
    │   │   ├── 20250501.json
    │   ├── photos/
    │   ├── scanned_logs/
    │      ├── 20250501.csv
    ├── Other/
    │   └── large_dataset1.zip
```

## Additional Guidelines

- **Mission Directory Naming:** Use the mission short name (e.g., `CAR2025002`) exactly as it appears in Mar-DID.
- **Empty Directories:** Avoid empty subdirectories. Only include subdirectories relevant to your mission's data.
- **File Naming:** Use descriptive file names that clearly indicate their content and format.
- **Nested Folders:** For supporting documents (like photos or scanned logs), you may create subfolders within `Metadata/` to keep files organized, as shown above.

## Summary Table

| Directory               | Purpose                                                         | Example Files                    |
|-------------------------|-----------------------------------------------------------------|----------------------------------|
| CTD/BTL/                | Processed bottle data (.btl, .ros files)                        | `profile1.btl`, `profile1.ros`   |
| CTD/CALIB/              | Calibration files (may be out of date)                          | `calib_2024.txt`                 |
| CTD/CNV/                | Processed `.cnv` files created by CTDDAP                       | `cast001.cnv`                    |
| CTD/IGOS/               | Files created by CTDDAP                                         | `cast001.igos`                   |
| CTD/ODF/                | Files created by CTDDAP                                         | `cast001.odf`                    |
| CTD/QAT/                | Tabular data files (.qat, CSV) created by CTDDAP                | `cast001.qat`                    |
| CTD/CTDDATA/            | All processed data before sorting, e.g., `.sn`, `.XMLCONF`      | `file1.sn`, `file1.XMLCONF`      |
| CTD/RAW_DATA/           | Raw CTD data: `.hex`, `.bl`, `.XMLCONF`, `.hdr`                | `cast001.hex`, `cast001.bl`      |
| Biochem/                | Biological and chemical sample data                             | `biochem_samples_2025.xlsx`      |
| Metadata/               | Event metadata, photos, scanned logs                            | `event_metadata.json`, `photos/` |
| Other/                  | Large or miscellaneous datasets                                 | `large_dataset1.zip`             |

---

For questions or assistance, please contact the Mar-DID support team.
