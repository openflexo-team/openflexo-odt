# openflexo-odt — OpenDocument text technology adapter

**Status:** POC <!-- Active · Frozen · POC · Deprecated · Retired: same as TA-CATALOG.md -->

Proof of concept for OpenDocument text files: a paragraph role and an action are declared, but loading and saving are not implemented.

| | |
|---|---|
| Technology | OpenDocument text (.odt); no ODF library yet |
| Libraries | none |
| Family | `DOC` · `—` (see the classification of `openflexo-technology-adapters/TA-CATALOG.md`) |
| Resource factories | `ODTDocumentResourceFactory` (.odt) |
| Test resource center | none yet |

## FML surface

| Model slot | FML name | Roles | Edition actions and behaviours | Fetch requests |
|---|---|---|---|---|
| `ODTModelSlot` | `ODTModelSlot` | `ODTParagraphRole` | `AddODTParagraph` | — |

## Example

No VirtualModel nor script in the test resource center yet.

## Modules

| Module | Content |
|---|---|
| `odt-ta` | adapter, model slots, resources, domain model, dictionaries |
| `odt-ta-ui` | controller, icons, module views, inspectors |

## Build and test

From `openflexo-dev` (local sources of the whole platform):

    ./gradlew --continue :openflexo-odt:odt-ta:cleanTest :openflexo-odt:odt-ta:test

Tests run with `ignoreFailures = true`: read the `Results:` line, not the exit status.

## Known defects and backlog

- Known defects: [KNOWN_DEFECTS.md](KNOWN_DEFECTS.md) (`ODT-D-<n>`), fixed ones in `FIXED_DEFECTS.md` (created with the first fixed defect).
- Features, evolutions and user requests: [BACKLOG.md](BACKLOG.md) (`ODT-F-<n>`).
- Issues: https://github.com/openflexo-team/openflexo-odt/issues

## License

Dual-licensed under the EUPL (1.1 or later) and the GNU GPL (3 or later), as stated in the header of each source file;
[LICENSE](LICENSE) holds the text of the GPL.
