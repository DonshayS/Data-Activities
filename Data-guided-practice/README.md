
# 🧸 Toy Inventory Data Cleaning Workshop

This folder contains files for your **Guided Practice** and **Application Challenge** in the Data Cleaning Workshop.

---

## Files

| File | Description |
|------|--------------|
| `toy_inventory_practice.csv` | Guided practice dataset with two issues (date format inconsistency, numbers stored as text). |
| `toy_inventory_challenge.csv` | Challenge dataset with three issues (headers, mixed types, encoding). |
| `toy_inventory_clean.json` | Example of what a clean JSON output should look like. |
| `README.md` | Instructions for completing both activities. |

---

## Activity 1: Guided Practice 

### Goal
Work in pairs to clean a small dataset with **two intentional issues**.

### Steps
1. Open `toy_inventory_practice.csv`.

2. Identify the problems:
   - Inconsistent date formats.
   - Numbers stored as text in the `points` column.
   - Inconsistent capitalization in the `name` column.

3. Fix the issues using JavaScript:
   - Convert `"20"` and `"30"` to numeric values.
   - Standardize all dates to `YYYY-MM-DD`.
   - Capitalize all item names.

4. Save your cleaned version as `toy_inventory_clean.csv`.

5. Record your changes in a **Data Cleaning Log** (see example below).

**Data Cleaning Log Example**
| Step | Problem Found | Fix Applied | Why It Matters |
|------|----------------|--------------|----------------|
| 1 | Mixed date formats|
| 2 | Numbers stored as text | 
| 3 | Inconsistent capitalization | 

---

##  Activity 2:

### Goal
Clean the challenge dataset independently, fix all issues, and export as JSON.

### Steps
1. Open `toy_inventory_challenge.csv`.

2. Fix the following:
   - Rename headers: `id`, `item_name`, `category`, `points`, `date_added`, `city`.
   - Convert all points to numbers or `null`.
   - Standardize all dates to `YYYY-MM-DD`.
   - Fix capitalization (e.g., `CAKE` → `Cake`).
   - Ensure encoding supports special characters (UTF-8).

3. Save both:
   - `toy_inventory_clean.csv`
   - `toy_inventory_clean.json`

4. Write a **Data Cleaning Log** to document your process.

---

##  Stretch Task: Validate JSON Schema

If you finish early, validate your cleaned JSON using this schema:

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": { "type": "integer" },
      "item_name": { "type": "string" },
      "category": { "type": "string" },
      "points": { "type": ["number", "null"] },
      "date_added": { "type": "string", "pattern": "^\\d{4}-\\d{2}-\\d{2}$" },
      "city": { "type": ["string", "null"] }
    },
    "required": ["id", "item_name", "points", "date_added"]
  }
}
```
