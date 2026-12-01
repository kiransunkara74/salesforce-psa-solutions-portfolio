# Source (sanitised)

| File | What it is |
| --- | --- |
| `index.html` | The dashboard page: HTML, CSS and JavaScript (30 loaders, 16 calcs, draw functions, Gmail drafting), using d3 v7 and the Claude dashboard `dash` API |
| `datasets/*.json` | The 30 SOQL dataset definitions (query, connector, tool and parameter rules) and a description of the `skills` file |
| `dash-config.json` | Title and default filter values |

**Sanitised for publication:** company logo replaced with a placeholder; company-specific code, report and font names renamed; Salesforce Contact and Project Ids replaced with `003XXXXXXXXXXXX…` / `a8GXXXXXXXXXXXX…` placeholders; employee names removed from comments. **The skills file is not included** because it holds named self-ratings.

This code runs only inside a Claude Dashboard artifact with Salesforce (and optionally Gmail) connectors; it is shared here for review, not to run standalone. See the [Technical Design & Developer Guide](../docs/02-technical-design-developer-guide.md).
