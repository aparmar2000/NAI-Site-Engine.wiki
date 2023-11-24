Tag groups are, as the name implies, a group of tags that can be applied to entries. Entry definitions can specify one or more tag groups that can be applied, and one or more tags from that group may be applied to the entry (depending on the tag groups' `max-selected-values` field). The specific fields in the config YAML are:
* `group-name`, the name of the tag group. Must be unique.
* `short-name`, the shortened name of the tag group used in URL query parameters. Must be unique.
* `generation-context-prefix`, the prefix that will be used when this tag group is injected into text generation contexts. Is used as follows: `[ <generation-context-prefix>: <value>, <value> ]`. If not specified, will default to the `group-name`.
* `max-selected-values`, the maximum number of values from this tag group an entry can have. A value of -1 indicates no limit. If not specified, will default to 1.
* `value-options`, the possible values for the tag group. Must be unique across all tag groups.