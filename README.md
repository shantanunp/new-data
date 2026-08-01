@workspace For every @Entity class in src/main/java/com/kodiakservice/entity, 
generate the entity graph in CHUNKED form as follows.

STEP 1 — Generate entity sections
For each entity, produce a markdown section in this exact format:

## EntityName
table: <table_name> | pk: <pk_field>

**Relations**

| Field | Target | Type | Join | Notes |
|---|---|---|---|---|
| <fieldName> | <TargetEntity> | ManyToOne/OneToMany/ManyToMany/OneToOne | <join info> | |

**Columns**

| Field | Type | Column |
|---|---|---|
| <fieldName> | <JavaType> | <db_column_name> |

Rules for each section:
1. Include EVERY persistent field: @Id, @Column (explicit name or not), 
   @ManyToOne, @OneToMany, @ManyToMany, @OneToOne. Do NOT skip a field just 
   because it lacks an explicit @Column(name=...).
2. If @Column has no "name" attribute, derive the column name using 
   standard JPA snake_case conversion (e.g. fullName -> full_name). Mark 
   inferred names with a trailing "*" (e.g. full_name*).
3. Join column format depends on the relationship type -- always give 
   enough detail to write the JOIN without looking at the source again:
   - Single FK (@JoinColumn): "fk: <column>"
   - Owning side with no @JoinColumn specified: "fk: <field>_id" (JPA default)
   - Inverse side (mappedBy): "mappedBy: <field>"
   - Composite key (@JoinColumns, plural): list EVERY column pair as 
     "<this_column>-><target_column>", comma-separated, e.g. 
     "fk: region_code->region_code, branch_id->branch_id"
     Do NOT abbreviate or refer back to the source file.
   - Many-to-many (@JoinTable): "via join table: <table> 
     (<this_fk_col>-><join_table_col>, <join_table_col>-><other_fk_col>)"
   - Never leave FK ownership ambiguous -- always show which side owns it.
4. In Notes, write "not null" if non-nullable, and append "composite key" 
   or "many-to-many" flags so these stand out.
5. If an entity has no relations, omit the Relations table entirely.
6. Preserve field declaration order from the class.
7. Skip: getters, setters, add*/remove* helper methods, lifecycle 
   callbacks (@PrePersist, @PreUpdate etc.), @Transient fields, static 
   fields, imports. Do NOT include any explanation, prose, or restated 
   source code -- only the tables above, nothing else, per entity.

STEP 2 — Split into chunks
Group entities into chunks of at most 10 entities per chunk. Put Deal and 
its direct relations (Loan, Party, Collateral, Asset, LpaRequest) together 
in chunk-01. For the remaining entities, group by whichever entities are 
most often joined with each other (based on shared foreign keys), roughly 
10 per chunk. Name files chunk-01.md, chunk-02.md, etc.

STEP 3 — Generate an index
Create index.md with one row per entity:

| Entity | File | Summary |
|---|---|---|
| Deal | chunk-01.md | central hub, most relations point here |
| Loan | chunk-01.md | 1:many off Deal |
...

Summary should be one short phrase describing what the table holds or its 
relation to Deal -- not a restatement of the full schema.

STEP 4 — Write locally only
Write index.md and all chunk-NN.md files to the local folder 
.github/skills/sql-validation/entity-graph/ on disk. Create the folder if 
it doesn't exist. This is a local file write only -- do NOT use git or any 
GitHub MCP tool (no git add, commit, push, create_or_update_file, or PR 
operations). Nothing should be staged or pushed to any branch.
