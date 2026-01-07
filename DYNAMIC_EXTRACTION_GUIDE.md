# Dynamic Field Extraction - Quick Reference

## How the Script Now Works

### 1. Field Extraction Process
When a CSHTML template is loaded, the script automatically:
- Scans for all `SaveXDetailPage` or `SaveX` functions
- Finds the `InsertItem` calls within those functions
- Extracts the field names from the field array
- Stores them in the `page_fields` dictionary

### Example from CSHTML
```javascript
function SaveGP1DetailPage(model, callback) {
    if (model.Id() == undefined) {
        InsertItem('OSFNGTFV_GP1',
        ['FormId', 'gp1q1', 'gp1q2_Guid'],  // ← These fields are extracted
        [model.FormId(), model.gp1q1(), model.gp1q2_Guid()],
        ...
    }
}
```

### Result in page_fields
```python
page_fields['GP1'] = ['FormId', 'gp1q1', 'gp1q2_Guid']
```

### 2. Using the Extracted Fields

The script uses extracted fields to:

#### A. Build InsertItem calls dynamically
```python
fields = self._get_page_fields('GP1')
# ['FormId', 'gp1q1', 'gp1q2_Guid']

# Old (hardcoded):
# ['FormId', 'p2q1']

# New (dynamic):
# ['FormId', 'GeneralInfoId', 'gp1q1', 'gp1q2_Guid']
```

#### B. Generate database schemas dynamically
```python
nested_fields = self._get_page_fields('GP2')
# ['FormId', 'gp2p1', 'gp2q2']

# Generates:
# CREATE TABLE OSFNGTFV_GP2 (
#     Id INTEGER PRIMARY KEY ASC,
#     FormId INTEGER,
#     TimeStamp TIMESTAMP,
#     gp2p1 TEXT,
#     gp2q2 TEXT
# );
```

#### C. Build UpdateItem calls dynamically
```python
update_fields = [f for f in fields if f != 'FormId']
# ['gp1q1', 'gp1q2_Guid']

# Generates:
# UpdateItem('OSFNGTFV_GP1',
#     ['GeneralInfoId', 'gp1q1', 'gp1q2_Guid'],
#     'Id',
#     [model.GeneralInfoId(), model.gp1q1(), model.gp1q2_Guid(), model.Id()],
#     ...
# )
```

## Key Methods

### `_extract_fields_from_cshtml()`
- **Purpose**: Extract field names from the template
- **Called**: Automatically when template is loaded
- **Result**: Populates `page_fields` dictionary
- **Output**: Console messages showing extracted fields

### `_get_page_fields(page_name)`
- **Purpose**: Retrieve fields for a specific page
- **Parameters**: `page_name` (e.g., 'GP1', 'GP2')
- **Returns**: List of field names, or empty list if not found
- **Safe**: Handles cases where fields weren't extracted

### `update_save_functions()`
- **Uses**: Extracted fields from `page_fields`
- **Modifies**: InsertItem and UpdateItem calls
- **Adds**: GeneralInfoId parameter to both operations
- **Dynamic**: Works with any field structure

## Advantages Over Hardcoding

| Aspect | Hardcoded | Dynamic |
|--------|-----------|---------|
| **Flexibility** | Only works with specific templates | Works with any template |
| **Field Names** | Fixed to p2q1, p2q2, etc. | Auto-detects any names |
| **Maintainability** | Must update code for new fields | No code changes needed |
| **Error Handling** | Fails silently with wrong fields | Detects and warns about missing fields |
| **Scalability** | Limited to predefined structures | Scales to any field count |

## Debugging Tips

### To verify field extraction:
1. Run the script and check console output
2. Look for messages like: `✓ Extracted fields for GP1: ['FormId', 'gp1q1', 'gp1q2_Guid']`
3. If no message appears, check that SaveGP1DetailPage function exists in template

### If fields aren't extracting:
1. Verify SaveXDetailPage function name matches page name
2. Check that InsertItem call is properly formatted
3. Ensure field names are in brackets: `['field1', 'field2']`

### To add debug output:
```python
print(f"DEBUG: page_fields = {self.page_fields}")
```

## Examples of Templates This Now Works With

✓ OSFNGTFV.cshtml - 4 pages with varying field counts  
✓ NESTTEST.cshtml - Any page structure  
✓ Custom templates - Any field names and counts  
✓ Future templates - No code changes needed!
