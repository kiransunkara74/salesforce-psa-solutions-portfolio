# Source (sanitised)

| File | What it is |
| --- | --- |
| `index.html` | The dashboard page: HTML, CSS and JavaScript (loaders, calcs, draw functions), using d3 v7 and the Claude dashboard `dash` API |
| `datasets/*.json` | The 10 SOQL dataset definitions: query, connector, tool and parameter rules |
| `dash-config.json` | Title, refresh setting and default filter values |

**Sanitised for publication:** company logo replaced with a placeholder, brand font names renamed, default Salesforce Contact Ids replaced with `003XXXXXXXXXXXXXX1`–`7`, employee names removed from comments.

This code runs only inside a Claude Dashboard artifact with a Salesforce connector; it is shared here for review, not to run standalone. See the [Technical Design & Developer Guide](../docs/02-technical-design-developer-guide.md).
