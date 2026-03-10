# UML2YANG — Detailed Guide

## Table of Contents
- [Overview](#overview)
- [Repository & Branches](#repository--branches)
- [Local Setup](#local-setup)
- [Support a New UML→YANG Module](#support-a-new-uml→yang-module)
- [Build & Output Locations](#build--output-locations)
- [Generate OpenAPI (OAS) from YANG](#generate-openapi-oas-from-yang)
- [Notes on Pyang & Post‑Processing](#notes-on-pyang--post-processing)

---

## Overview
The **UML2YANG** toolchain converts UML/XMI models into YANG modules and provides a path to generate OpenAPI (Swagger/OAS) documents from the resulting YANG. The workflow covers: setup, running the tool, extending support for new models, and post‑processing/pyang usage.

---

## Repository & Branches
- **Main repo**: <https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-xhaul-uml-yang>  
  **Branch**: `experimental`  
  **Setup path**: `models/tools` within the `experimental` branch.

- **YangJsonTools repo** (for YANG→Swagger/OAS): <https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common>  
  **Branch**: `Toolchain`.

---

## Local Setup
Follow these high‑level steps to prepare your environment. Paths below assume a workspace root (denoted as `<workspace>`):

```bash
# Navigate to tools
cd <workspace>/5G-xHaul/models/tools

# Build toolchain (requires Maven and Java)
sudo mvn clean compile
```

This compiles the modules and prepares the XMI→YANG build artifacts. The final YANG output is placed under:  
`<workspace>/5G-xHaul/models/tools/xmi-to-yang/target/yang/`.

---

## Support a New UML→YANG Module
To add support for a *new* model (i.e., a new folder under **pruning-and-refactoring**), proceed as follows:

1. **Create a new module entry**
   - Go to:  
     `<workspace>/5G-xHaul/models/tools/pruning-and-refactoring/`
   - Edit `pom.xml` and add a new `<module>` entry for your model. Save and exit.

2. **Create the folder structure**
   - Create a new folder **with the exact name** you used in `pom.xml`.
   - Seed it by copying an existing module (e.g., `air-interface`) and then customize:  
     *Copy from:* `.../pruning-and-refactoring/air-interface` → *to:* `.../pruning-and-refactoring/<new-folder>`.
   - This provides the standard `pom.xml`, `src/main/resources`, and XSLT structure you will adapt.

3. **Adjust module-specific references**
   - Edit:  
     `<workspace>/5G-xHaul/models/tools/pruning-and-refactoring/<new-folder>/pom.xml`  
     Replace occurrences of `air-interface` with your `<new-folder>` name.
   - Navigate to:  
     `<workspace>/5G-xHaul/models/tools/pruning-and-refactoring/<new-folder>/src/main/resources/`  
     Rename the inner `air-interface` directory to your new name **and** copy your **new UML source files** into this location.
   - Rename the XSLT:  
     `.../src/main/resources/xslt/prune-and-refactor-air-interface.xslt` →  
     `.../src/main/resources/xslt/prune-and-refactor-<new-folder>.xslt`.

4. **Enhance the post‑processing script**
   - Go to: `5G-xHaul/models/tools/xmi-to-yang/src/main/bash/`
   - Edit `post-processing.sh` and update:
     - **namespace**
     - **fileversions**
     - **layer**
     - any **find/replace** rules specific to your filenames.

5. **Build**
   - From `.../models/tools`: run `sudo mvn clean compile`.

6. **Locate the output**
   - Generated YANG files will appear under:  
     `<workspace>/5G-xHaul/models/tools/xmi-to-yang/target/yang/`.
7. **Canonical order**
   - change the order in canonical form using the following command:  
     `sudo /usr/local/bin/pyang -f yang --yang-canonical -o YangModule.yang YangModule.yang`.

Example : `sudo /usr/local/bin/pyang -f yang --yang-canonical -o ethernet-container-2-0.yang ethernet-container-2-0.yang `



> **Tip:** Using an existing module as a template (e.g., `air-interface`) ensures consistent structure and reduces setup mistakes when introducing a new model.

---

## Build & Output Locations
- **Build command:** `sudo mvn clean compile`.  
- **Primary output:** `<workspace>/5G-xHaul/models/tools/xmi-to-yang/target/yang/` (YANG artifacts).  
- **Module sources:** under `pruning-and-refactoring/<module>/src/main/resources/` (includes UML inputs and XSLT).

---

## Generate OpenAPI (OAS) from YANG
Use the **YangJsonTools** pipeline to convert YANG to Swagger (then to OAS 3.0):

1. **Navigate to YangJsonTools**
```bash
cd ~/YANG2SWAGGER
cd onmi-iisomi-uml-common/
cd YangJsonTools/
```

2. **Create and activate a Python virtualenv** (example shown uses Python 3.6.x and installs `pyang` with the required plugins):
```bash
sudo /usr/local/bin/virtualenv env
sudo chmod -R 777 .
source env/bin/activate
export PYBINDPLUGIN=`pwd`
```
*The environment seeds pip, pyang, setuptools, and wheel as indicated in the presentation output.*

3. **Run pyang with the Swagger emitter**
```bash
pyang \
  --plugindir "$PYBINDPLUGIN" \
  -f swagger \
  -p input/ \
  -o export/air-interface-2-0.json \
  input/air-interface-2-0.yang
```
This generates a **Swagger 2.0** JSON file under `export/`. You can then open it in **Swagger Editor**, or convert it from Swagger 2.0 to **OAS 3.0** using the editor’s built‑in tools or your preferred converter.

> **Repos/Branches for this step:**  
> `onmi-iisomi-uml-common` → `YangJsonTools` (branch: `Toolchain`).

---

## Notes on Pyang & Post‑Processing
- The **post-processing.sh** script (under `xmi-to-yang/src/main/bash/`) is the place to set **namespace**, **fileversions**, **layer**, and any custom **find/replace** operations to clean up or standardize the generated YANG files. Adjust these whenever you introduce a new module or change naming/versioning conventions.
- If you encounter **pyang** errors while generating Swagger/OAS, verify that:
  - The YANG files compile cleanly after your post‑processing edits.
  - `--plugindir` points to your active `YangJsonTools` path, and the virtualenv is active.
  - The `-p` search path includes the directory containing your module dependencies.
  
  (These checks are consistent with the workflow and locations shown in the presentation.)

---

## Appendix: Common Paths & Files
- `.../pruning-and-refactoring/<module>/pom.xml` — module POM with module name updates.
- `.../pruning-and-refactoring/<module>/src/main/resources/` — UML sources and resources for the module.
- `.../pruning-and-refactoring/<module>/src/main/resources/xslt/prune-and-refactor-<module>.xslt` — module‑specific prune/refactor XSLT.
- `.../xmi-to-yang/src/main/bash/post-processing.sh` — post‑processing hooks (namespace, versions, layer, find/replace).
- Output YANG: `.../xmi-to-yang/target/yang/`.

---
## Lessons learnt

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/NQ1002~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/NQ1002~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{border:.5pt solid windowtext;}
.xl64
	{border:.5pt solid windowtext;
	white-space:normal;}
.xl65
	{font-weight:700;
	border:.5pt solid windowtext;
	background:#DAE9F8;
	mso-pattern:black none;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


S.No | YANG Artifact | Lessons learnt
-- | -- | --
1 | imports | Remove unused imports   to avoid pyang warnings (e.g., ietf-yang-types not used).
2 | augment | 1.   Never augment with a mandatory node. If you need that leaf, make it optional   (0..1) or provide it natively where it belongs.     2. Author specify→target as namespace:Class:Class/…/namespace:Attribute;   generator ignores the middle duplicate unless it’s RootElement, and   post‑processing normalizes to YANG Xpath.     Known examples :      UML:   /CoreModel:ControlConstruct:ControlConstruct/CoreModel:Equipment:Equipment     YANG: /core-model:control-construct/core-model:equipment     UML:   /CoreModel:ControlConstruct:ControlConstruct/CoreModel:Equipment:Equipment/CoreModel:Equipment:Connector     YANG:   /core-model:control-construct/core-model:equipment/core-model:connector
3 | When | When   statements are hardcoded in the post processing. In the UML, the provided   indication is manually observed and hardcoded in the postprocessing script.
4 | names | Names   must be valid identifiers (cannot start with a digit/hyphen). Fix in UML to   prevent pyang “should be identifier” errors.
5 | Lists & Keys | Keys   must be RW (config true) and must not have defaults.      In UML, mark keys with OpenModelAttribute::partOfObjectKey=1; do not set   readOnly.      Ensure list and keys have aligned config - pyang will fail if key config   differs from its list.
6 | Leafs (scalars) | 1.   Mandatory vs default: Do not combine mandatory true with default. If UML   multiplicity is 1 and no default, the tool may set mandatory true.      2. For signed  values (e.g., -1), the   type must be signed (int32 not uint32).
7 | Leaf‑list | 1.   If a leaf‑list element is part of a keyed structure, the corresponding scalar   key must have partOfObjectKey=1 in UML (the leaf‑list itself is not “key”).   Never attach default to a leaf‑list with min-elements > 0.     2. When you must ensure at least one value, either:     remove the default and keep min-elements 1, or set min-elements 0 if a   default is required (preferred: avoid defaults on leaf‑lists).
8 | leafref | 1.   Paths must be real within the accessible tree with correct prefixes; prefer   referencing UUIDs when possible.      2. The shared associations shall be marked with Stereotype   "LifecycleAggregate" for triggering the UML2YANG tool to add a required-instance   = true statement to the leaf-ref in YANG.
9 | RPC / Operations | Operation   parameters that are object references must be modeled with PassedByReference;   otherwise, the tool may generate a container instead of the intended leafref.
10 | deprecated | Including   Lifecycle Stereotypes «Deprecated» will create the "status   deprecated" substatement.
11 | instance-identifier | The   custom stereotype 5GxhaulModelAttribute/requireInstanceAtInstanceIdentifier   is for the datatype “InstanceIdentifier”. Marking this true will generate a   require-instance substatement for the "instance-identifier"   datatype like this      leaf deleted-object {           type instance-identifier {             require-instance false;           }           config false;           mandatory true;           description             "Object, which has been   deleted.";         }



</body>

</html>

