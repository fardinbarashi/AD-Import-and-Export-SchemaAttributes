<h1 align="center">AD Schema Attribute Export / Import</h1>

<h3 align="center">Copy user schema attributes, including Exchange and custom extensions, to another forest</h3>

<p align="center">
  <img src="https://img.shields.io/badge/PowerShell-5.1%20%7C%207%2B-5391FE?logo=powershell&logoColor=white" alt="PowerShell 5.1 | 7+">
  <img src="https://img.shields.io/badge/Active%20Directory-schema-0078D4" alt="Active Directory schema">
  <img src="https://img.shields.io/badge/format-JSON-2EA44F" alt="JSON">
</p>

Two PowerShell scripts that copy the schema attributes production users have into another forest. Typically used to build a test environment where users can hold the same data as in production, even without an Exchange server.

| Script | Run in | What it does |
|---|---|---|
| `Export-SchemaAttributes.ps1` | Source (e.g. production) | Exports the schema definitions of a user's attributes to JSON |
| `Import-SchemaAttributes.ps1` | Target (e.g. test) | Creates the missing attributes and classes |

Attributes are recreated with the same OID, syntax, `schemaIDGUID`, link ID, flags and class structure. The export only reads the schema.

> ⚠️ **Schema changes are permanent.** Attributes and classes can be deactivated but never deleted. Always run the import with `-WhatIf` first and take a backup of the target domain controller.

---

## Requirements

| Component | Requirement |
|---|---|
| **PowerShell** | Windows PowerShell 5.1 or PowerShell 7+ |
| **Module** | `ActiveDirectory` (RSAT) |
| **Import** | Schema Admins in the target forest. The schema master is found automatically |

---

## Quick start

**1. Export in the source forest**

```powershell
.\Export-SchemaAttributes.ps1 -Identity username -Path C:\temp\SchemaAttributes.json
```

**2. Copy** `SchemaAttributes.json` to the target forest.

**3. Preview and import**

```powershell
.\Import-SchemaAttributes.ps1 -Path C:\temp\SchemaAttributes.json -WhatIf
.\Import-SchemaAttributes.ps1 -Path C:\temp\SchemaAttributes.json
```

Example export output:

```text
Done! Saved: C:\temp\SchemaAttributes.json
  Base          402 attributes
  Custom        24 attributes
  Exchange      451 attributes
  Forward links 41 (required by the backward links)
  Classes       14
```

---

## Reference

### Export-SchemaAttributes.ps1

Saves the full definition of every attribute, the class that holds it, a category (**Base**, **Exchange** or **Custom**), the class hierarchy of `user` and the forward link for every backward link.

| Parameter | Description |
|---|---|
| `-Identity` | Read the attribute list from this user |
| `-CsvPath` | CSV with the column `Attribute` and optionally `InUse` |
| `-OnlyUsed` | Only export attributes where `InUse` is `True` |
| `-Path` | Output JSON file. Default `.\SchemaAttributes.json` |

<details>
<summary><b>Create the CSV with every attribute a user can have</b></summary>

```powershell
$u = Get-ADUser 'username' -Properties *; $de = [ADSI]"LDAP://$($u.DistinguishedName)"; $de.RefreshCache([string[]]'allowedAttributes'); $r = $de.Properties['allowedAttributes'] | Sort-Object | ForEach-Object { $v = $u.$_; [pscustomobject]@{ Attribute = $_; InUse = -not [string]::IsNullOrEmpty("$v"); Value = ($v -join '; ') } }; $r | Export-Csv 'C:\temp\UserAttributes.csv' -NoTypeInformation -Encoding UTF8 -Delimiter ';'; "Attributes: $(@($r).Count)"
```

> ⚠️ The `Value` column contains real user data. Store the file securely and never commit it.
</details>

### Import-SchemaAttributes.ps1

1. Compares the export with the target schema
2. Creates missing attributes, forward links before backward links
3. Creates the holding classes and attaches them to `user`
4. Adds attributes to existing classes where needed
5. Refreshes the schema cache and verifies the result
6. Writes `SchemaImport-Report_<date>.csv`

| Parameter | Description |
|---|---|
| `-Path` | JSON file from the export |
| `-Attribute` | Only create these attributes |
| `-ExcludeExchange` | Skip Exchange attributes and classes |
| `-Force` | Do not ask for confirmation |
| `-ReportPath` | Report file. Default is next to the JSON file |
| `-WhatIf` | Show what would be done without changing anything |

<details>
<summary><b>Report status values</b></summary>

| Status | Meaning |
|---|---|
| `Created` | The attribute or class was created |
| `Already existed` | Already in the target schema |
| `Attached` | An auxiliary class was attached to its parent class |
| `Not created` | For example a base attribute or a backward link without forward link |
| `Conflict` | The OID is used by another attribute |
| `Not on user` | The attribute exists but is not available on users |
| `Deviation` | The holding class could not be created, so the attribute was added to `user` |
| `Error` | AD refused the change |

Show everything that needs attention:

```powershell
Import-Csv .\SchemaImport-Report_*.csv -Delimiter ';' -Encoding UTF8 |
    Where-Object Status -notin 'Created', 'Already existed', 'Attached'
```
</details>

### Notes

- Windows base attributes are never created. If they are missing, run `adprep /forestprep` from a newer Windows Server.
- If Exchange will be installed in the target forest later, use Exchange `setup /PrepareSchema` instead.
- Backward links (`...BL`) are filled in by AD and cannot be written directly.
- Re-running is safe, since existing attributes and classes are skipped.
- Files from the earlier Swedish version can still be used.
- Keep CSV and JSON exports out of the repository.

---

<p align="center">
  Made by <a href="https://www.linkedin.com/in/fardin-barashi-a56310a2/">Fardin Barashi</a> · <a href="LICENSE">License</a>
</p>
