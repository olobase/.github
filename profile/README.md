<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/olobase/.github/main/profile/logo-dark.svg">
    <img src="https://raw.githubusercontent.com/olobase/.github/main/profile/logo.svg" alt="olobase" width="240">
  </picture>
</p>

**An open source knowledge graph database for structured, sourced data.**

Olobase stores what you know as a graph of linked facts, in many languages, with sources and a full revision history. Edit it like a wiki, query it with SPARQL, build on it with a REST API. It follows the data model of Wikibase, the software behind Wikidata, and runs as one small server on PostgreSQL, with QLever for SPARQL.

- **Statements with sources:** qualifiers, references and ranks; "unknown value" and "no value"
- **Every change is a revision:** history, safe concurrent editing, restore
- **Validated on every write:** datatypes, existing link targets, schemas
- **Many languages:** labels, descriptions and aliases in any BCP 47 language
- **SPARQL 1.1 and RDF:** Turtle, N-Triples, RDF/XML and JSON-LD
- **Works with Wikidata:** external IDs and `owl:sameAs` mappings

### Repositories

| | |
|---|---|
| [**olobase**](https://github.com/olobase/olobase) | The server: REST API, validation, revisions, SPARQL sync. Rust, PostgreSQL, QLever. Includes the setup wizard. |
| [**olobase-panel**](https://github.com/olobase/olobase-panel) | The control panel: a wiki-like web interface for browsing and editing. Angular. |
| [**olobase-docs**](https://github.com/olobase/olobase-docs) | User guide and API reference. |

### Try it

```sh
git clone https://github.com/olobase/olobase.git
cd olobase && ./setup.sh
```

The wizard sets up the server, PostgreSQL, QLever and the control panel with Docker Compose.

### Status

**v0.1** (headless core and a basic control panel) is complete. Next is **v0.2**: diffs, revert, conflict merging, schema-driven forms, single sign-on and a SPARQL editor. Questions, ideas and bug reports are welcome in the issues of each repository.

[olobase.org](https://olobase.org) · Apache License 2.0
