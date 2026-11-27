# openflexo-odt — Known defects

Defects of openflexo-odt that are known and not fixed yet: symptom, what is verified, how to reproduce. Identifiers are stable and never
reused: `ODT-D-<n>`. Fixed defects go to `FIXED_DEFECTS.md`.

Status legend: `TODO` · `IN PROGRESS` · `BLOCKED` · `NOT REPRODUCED` · `DONE` · `DEFERRED`.

---

## Resources

### ODT-D-1 — An .odt document never loads, and saving one would empty its file  ·  `TODO`

**GitHub:** [openflexo-team/openflexo-odt#2](https://github.com/openflexo-team/openflexo-odt/issues/2)

**Symptom.** `ODTDocumentResourceImpl.loadResourceData()` prints a debug line and returns null: no `.odt` document ever has
contents. `writeToFile()` opens a `FileOutputStream` on the file (which truncates it), writes nothing, and builds a
transformer through the JDK-internal `com.sun.org.apache.xalan.internal.xsltc.trax.TransformerFactoryImpl`. It is not
reached today, because the resource data is always null, but a load implemented without changing it would let a save empty
the user's file. No ODF library is declared in the build.

**What is verified (2026-11-26, read).** The code above; there is no test of loading or saving.

**Decision to take.** Implement loading and saving with an ODF library (through a helper of the build plugin), or keep the
adapter as a proof of concept and make the save refuse explicitly. Replaces T-ODT-1 of the former `TA-BACKLOG.md` of
openflexo-technology-adapters.
