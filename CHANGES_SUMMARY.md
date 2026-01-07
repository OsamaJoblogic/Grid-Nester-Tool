# Dynamic Question Field Extraction - Changes Summary

## Problem
The `grid_nester.py` script had hardcoded question/field names (like `p2q1`, `sp1q1`, etc.) throughout the code, which meant it could only work with specific template structures. This made the script inflexible and unable to handle different forms with different field names.

## Solution
Implemented dynamic field extraction from the CSHTML template file, allowing the script to automatically detect and use whatever field names are present in the template.

## Changes Made

### 1. **Added `page_fields` Dictionary to `__init__`**
   - Maps page names to their extracted field lists
   - Example: `{"GP1": ["FormId", "gp1q1", "gp1q2_Guid"]}`

### 2. **Added `_extract_fields_from_cshtml()` Method**
   - Automatically extracts field names from `SaveXDetailPage` functions in the CSHTML
   - Uses regex patterns to find `InsertItem` calls with field arrays
   - Supports both `SaveXDetailPage` and `SaveX` function naming conventions
   - Stores extracted fields in the `page_fields` dictionary
   - Called automatically when template is loaded

### 3. **Added `_get_page_fields()` Helper Method**
   - Retrieves the list of fields for a given page
   - Returns empty list if page fields not found (for graceful fallback)

### 4. **Updated `load_template()` Method**
   - Now calls `_extract_fields_from_cshtml()` after loading the template
   - Ensures field extraction happens automatically during initialization

### 5. **Updated `update_save_functions()` Method**
   - Now uses dynamically extracted fields instead of hardcoded `p2q1`
   - Builds field arrays dynamically for both InsertItem and UpdateItem operations
   - Handles different field combinations for different pages

### 6. **Updated `update_empty_models()` Method**
   - Simplified to use flexible pattern matching
   - No longer looks for hardcoded `p2q1` field
   - Works with any field structure in the empty model

### 7. **Updated `update_database_schema()` Method**
   - Now generates CREATE TABLE statements with dynamically extracted fields
   - Uses regex patterns to find and replace schema definitions
   - Builds field lists from the extracted page_fields dictionary

## Benefits

✅ **Template Agnostic** - Works with any CSHTML template structure  
✅ **No Hardcoding** - Field names are discovered automatically  
✅ **Scalable** - Supports pages with any number of fields  
✅ **Flexible** - Handles different naming conventions  
✅ **Maintainable** - Reduced code duplication and special cases  

## How It Works

1. User loads a CSHTML template file
2. Script automatically extracts all field names from SaveDetailPage functions
3. Script uses these extracted fields for:
   - Building InsertItem/UpdateItem calls
   - Creating database schema
   - Generating model structures
4. All transformations use dynamic field names instead of hardcoded values

## Example

### Before (Hardcoded)
```python
old_insert = (
    f"InsertItem('{table_name}',\n"
    f"            ['FormId', 'p2q1'],\n"
    f"            [model.FormId(), model.p2q1()],"
)
```

### After (Dynamic)
```python
fields = self._get_page_fields(nested_page)
# fields = ["FormId", "gp1q1", "gp1q2_Guid"]
old_fields_array = "', '".join(fields)
# Generates correct field arrays for any template
```

## Testing Recommendations

1. Test with different CSHTML templates
2. Verify field extraction works for pages with various field counts
3. Check that generated output maintains correct field references
4. Ensure database schema reflects extracted fields
