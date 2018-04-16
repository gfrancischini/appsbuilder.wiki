## Entity (TO - Transfer Object)
**Do(s)**

1. Map only all columns of a single table to public properties with the same exact names and JS types corresponding to the SQL data type on a plain object. 

**Dont(s)**

1. Do not map relationships in Entity classes. 
1. Entity classes **may not** contain logic, they should be purely used as a in-memory representation of the database.

**Class Naming**
The Entity class must be named after the table, without the module prefix (bz, sl, etc.). In some cases, it may be necessary to keep the prefix when there are multiple tables for the same entity (bzAccount/slAccount for example). Only add the prefix to the lesser used class in these cases.

**Rationale**
1. Do not map relationships within entities because it is too complex to support properly (performance, lazy loading, cascading operations, etc.).
1. No logic allowed because it violates the layered design approach (UI / BLL / Data), which would make testing more difficult.
1. Do not use getters/setters because:
1. It isn’t possible (yet) to implement read-only fields, whilst allowing DAOs to set the values when retrieving from the DB
1. Entity classes should never contain logic. It would be too tempting to implement data validations, cleaning, etc. in the get/set methods.
1. Maintain the same names to make clear which column is mapped.
