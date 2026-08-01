@workspace For every @Entity class in src/main/java/com/kodiakservice/entity, 
generate a markdown section in this exact format:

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

Rules:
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
     Do NOT abbreviate or refer back to the source file -- every pair must 
     be spelled out so a JOIN can be written directly from this table.
   - Many-to-many (@JoinTable): "via join table: <table> 
     (<this_fk_col>-><join_table_col>, <join_table_col>-><other_fk_col>)", 
     e.g. "via join table: deal_tags (deal_id->deal_id, tag_id->tag_id)"
   - Never leave FK ownership ambiguous -- always show which side owns it.
4. In Notes, write "not null" if non-nullable, and append "composite key" 
   or "many-to-many" flags so these stand out when scanning the file.
5. If an entity has no relations, omit the Relations table entirely.
6. Preserve field declaration order from the class.
7. Skip: getters, setters, add*/remove* helper methods, lifecycle 
   callbacks (@PrePersist, @PreUpdate etc.), @Transient fields, static 
   fields, imports.
8. Output only the markdown, no explanation -- one continuous document, 
   one blank line between entities.
9. Write the result directly to the local file 
   .github/skills/sql-validation/entity-graph.md on disk only. Do not use 
   any git or GitHub tool (no git add, commit, push, or GitHub MCP file/PR 
   operations) — this is a local file write only, nothing should be staged 
   or pushed to any branch.
