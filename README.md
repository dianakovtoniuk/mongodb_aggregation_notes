# MongoDB Aggregation Notes

A collection of MongoDB aggregation pipeline examples.

## Stages covered

`$match` · `$group` · `$project` · `$sort` · `$skip` · `$limit` · `$unwind` · `$filter` · `$size` · `$convert` · `$out`

## Files

| File | Description |
|---|---|
| `group-state.js` | Filter females with `$match`, count them per state with `$group` |
| `full-name.js` | Build a capitalized full name with `$project` and string operators |
| `convert.js` | Convert types and build a GeoJSON `location` field |
| `group-year.js` | Group persons by birth year and sort by count |
| `size.js` | Count array elements with `$size` |
| `filter.js` | Keep array items matching a condition with `$filter` |
| `unwind-max.js` | Flatten an array with `$unwind`, find the best score per document |
| `pagination.js` | Paginate results with `$sort`, `$skip`, `$limit` |
| `out.js` | Run the full transform pipeline and save the result with `$out` |

## Requirements

- MongoDB
- `mongosh`

## Collections

The examples use two collections:

- `persons`: documents with `name`, `gender`, `dob`, `location`, `email`
- `friends`: documents with `name`, `age`, `examScores` (array of `{ score }`)

Import your own data into a database, or adjust the field names in the scripts.

## Usage

Connect to your database:

```bash
mongosh "mongodb://localhost:27017/your_db"
```

Run a script:

```bash
load("group-state.js")
```

Or run it directly from the terminal:

```bash
mongosh "mongodb://localhost:27017/your_db" --file group-state.js
```

> `out.js` writes the result into a new `transformedPersons` collection.
