# new-data


@workspace For every @Entity class in src/main/java/com/kodiakservice/entity, 
generate a markdown section in this exact format:

## EntityName
table: <table_name> | pk: <pk_field>

**Relations**

| Field | Target | Type | Join |
|---|---|---|---|
| <fieldName> | <TargetEntity> | ManyToOne/OneToMany/etc | fk: <column> or mappedBy: <field> |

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
3. In the Join column, always specify fk (owning side, from @JoinColumn) 
   or mappedBy (inverse side) -- never leave FK ownership ambiguous.
4. Add a Notes column only if a relation is marked not null -- write 
   "not null" there, otherwise leave blank.
5. If an entity has no relations, omit the Relations table entirely.
6. Preserve field declaration order from the class.
7. Skip: getters, setters, add*/remove* helper methods, lifecycle 
   callbacks (@PrePersist, @PreUpdate etc.), @Transient fields, static 
   fields, imports.
8. Output only the markdown, no explanation -- one continuous document, 
   one blank line between entities.
