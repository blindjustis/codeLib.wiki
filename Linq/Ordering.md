#Order of results

results of a query can be ordered by `.OrderBy(f)` where `f` is a lambda expression that selects the column to order by.
To sord in descending order use `.OrderByDescending(f)`.

If multiple fields are to be used for ordering, create a `Tuple<>` of them, or if the sorts are in different directions,

use `.ThenBy(f)` or `.ThenByDescending(f)`.

