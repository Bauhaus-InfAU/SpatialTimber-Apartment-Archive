# SpatialTimber Apartment Archive (data)

This repository holds the apartment archive of the research project SpatialTimber: apartment floor plans designed by the project's AI design agents and scripts, each stored with the record of how it was made.

## Licence

The data in this repository is licensed under the Creative Commons Attribution 4.0 International licence (CC BY 4.0, see `LICENSE`). Credit it as "SpatialTimber" with the address of this repository. The project's code, including `export_archive.py`, is under the Apache 2.0 licence of its own repository.

## What is in it

- `archive/drawings/`: 2004 drawings (one floor plan each, content-addressed, `dz1` hash).
- `archive/shapes/`: 1141 apartment outlines the drawings are placed on.
- `archive/tables/`: the append-only tables; `occurrences/` holds 1934 occurrences, one per drawing made, with its provenance (who designed it, which model, tool and prompt, which rules it was checked against, the run and its outcome).
- `archive/measures/`: the measured values per placement.
- `archive/rulesets/`: the rule sets the plans were checked against.
- `archive/blobs/`: 4251 content-addressed blobs (prompts, briefs, checker files, run records) the tables refer to.
- `briefs/`: the two source building briefs.
- `archive/FORMAT.md` and `archive/INDEX.md`: the formats and the index of the archive.

Interiors added later from the project's Design Studio carry `inputs.studio` in their occurrences; the project's apps mark them as added.

## How this copy was made

This is a cleaned copy of the project's working archive, made by `export_archive.py`:

- Local folder paths in the run records were replaced by `<workspace>` (the rest of the path kept), `<documents>` (only the last name kept, with a numbered folder `dir1`, `dir2`, ... in front where two such names would otherwise be the same) or `<home>`.
- Some internal source names were replaced by neutral ones (for example `design_repo`).
- `.gitattributes` keeps git from converting line endings: the blob names are the sha256 of the exact bytes.
- 1303 blobs and rule set files changed by that cleaning and carry new sha256 names or hashes; every reference to them was rewritten. Drawings and measures are unchanged, so drawing hashes (the interior ids) are the same as in the working archive. Shapes changed only outside their geometry, so their ids (`sh1`, a hash of the geometry) are the same too.
- Run session ids and `project.path_sha256` (a hash of a project folder's path, which groups the occurrences of one project) were replaced by a keyed hash (HMAC-SHA256) whose key was made for this copy and not kept: equal values stay equal, the original values cannot be recomputed. Session ids keep 12 hex, path hashes 64. People are named by role only.
- A blob's meta may name, in `source_files`, the file it was imported from in an older archive; that name is kept as it was, also where the blob itself was re-addressed.
- `occ_id` was hashed from the original record when the occurrence was written. It is kept as an identifier and cannot be recomputed from this copy.
- A renamed field keeps its old name in the source file a record points at (a verdict's `sources[].field` names the field as that file has it).
- `who.model` names the model as the record or its brief gave it. Where an occurrence's `quality` marks `who.model` as `reconstructed` (186 occurrences) it was not read from the run itself; in one experiment (E12c) the brief told the design agents which model name to write in their outputs ("proxy name"), and that is the name recorded for their interiors.
- The derived stores (`index.sqlite`, `facts.sqlite`, caches) are not included; the project's `stc` library rebuilds them.

## Reading it

With the project's `stc` library: `stc archive --home <this folder> health` checks the archive, `stc archive --home <this folder> query` lists placements, drawings or occurrences.
