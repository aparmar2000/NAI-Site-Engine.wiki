### Overview
AI-generated entries within a site frontend are specified via YAML files in a particular format. These YAML config files specify the applicable tags, fields, and how the values for the fields are generated. Every specification for an entry must have a root `entry` object, which holds all values. Each entry specification must also have a unique `name`, a `text-generation` section, and a set of one or more `fields`. It may also have an `image-generation` section and a list of `tag-groups`.

### Text Generation Config
The required `text-generation` section specifies one or more sets of config settings for the text generation system. Each text generation config entry can hold any and all of the following fields:
* `generation-context`, which specifies how the context used for generation should be assembled. It, in turn, has its own set of field options:
    * `tags`, the set of values that will be injected into the [ATTG](https://docs.novelai.net/text/specialsymbols.html) as 'Tags'.
    * `genres`, the set of values that will be injected into the [ATTG](https://docs.novelai.net/text/specialsymbols.html) as 'Genres'.
    * `styles`, the set of values that will be injected as the values of a `[ Style: ]` block.
    * `max-examples`, the maximum number of examples that will be placed into the context. A value of `-1` will not apply any limit outside of the model's context length.
* `content-regex` - the regex that will be used both to extract the field values from the generated context and to verify that a complete entry has been generated.
* `target-min-length`, the minimum token length that the system will attempt to aim for. If not included, it will be estimated as 90% of the token length of the shortest template example. It will be enforced by making a handful of retry attempts if the generation of an entry ends too soon, but will work better if an `ending-bias` is supplied - in which case it will down bias the string provided in `ending-bias` proportional to the distance between the current length of the text generated so far and the desired minimum.
* `target-max-length`, the maximum token length that the system will attempt to aim for. If not included, it will be estimated as either 110% of the token length of the longest template example or the value of `target-min-length`, whichever is larger. Influences when the system will abort a generation attempt and restart, but otherwise has no effect unless an `ending-bias` is provided. If an `ending-bias` is provided, then the string provided will be biased up proportional to the distance between the current length of the text generated so far and the desired maximum.
* `ending-bias` is the string value that will be biased by `target-min-length` and `target-max-length` in order to influence the length of the generated output.

### Image Generation Config
The optional `image-generation` section specifies one or more sets of config settings for the image generation system. Each image generation config entry can hold any and all of the following fields:
* `generation-prompt`, which specifies how the prompt used for generation should be assembled. It holds a list of values with their own set of fields that will be joined together with commas in the final prompt.
    * `text-static`, the static string value that should be used in the prompt. If both `text-field` and `text-static` are present, the value from `text-field` will be used unless it is missing, of length 0, or only contains whitespace.
    * `text-field`, the name of the `type: text` field of the entry whose value should be used in the prompt.
    * `text-filter-regex`, a regex that will be applied to the value — if the result of the provided regex contains one or more groups, the value of the first group will be used. Otherwise, the entire matching value will be used. The regex will only be applied to `text-field` values — `text-static` values will not be altered.
    * `strip-commas`, a boolean value specifying if commas should be stripped from the value.
    * `strengthening-levels`, the number of strengthening (`{}`) or weakening (`[]`) brackets (as specified in the [NovelAI docs](https://docs.novelai.net/image/strengthening-weakening.html)) that the value will be wrapped in. If this field is left out, it will be assumed to be 0 and no strengthening or weakening will occur.

### Fields
The required `fields` section lists each field of the entry and its source with the following fields:
* `name`, the name of the field. Must be unique within the entry.
* `type`, the type of the field — must be one of `text` or `image`.
* `source`, the source of the field's value. Both a `generated` and a `default` source can be specified, in which case the `default` value will be used until the `generated` value is available.
    * `generated` - this object contains the details on where and how the value should be extracted from the generation system.
        * `generation-index` - the index of the generation config that should supply this field's value.
        * `generation-group` - the index of the regex match group to extract the value from — only for `text` type fields.
    * `default` - a static string value for the field.

### Tag Groups
The optional `tag-groups` section lists the tag groups that can be applied to the entry, each of which has its own properties, such as a name and a set of valid values.
* `group-name`, the name of the tag group. Must be unique within the entry, and tag groups with matching names across entry specifications will be considered the same tag group.
* `short-name`, the shortened name of the tag group used in URL query parameters. Has the same requirements and implications of uniqueness as `group-name`.
* `generation-context-prefix`, the prefix that will be used when this tag group is injected into text generation contexts. Is used as follows: `[ <generation-context-prefix>: <value>, <value> ]`. If not specified, will default to the `group-name`.
* `max-values`, the maximum number of values from this tag group an entry can have. A value of -1 indicates no limit. If not specified, will default to 1.
* `value-options`, the possible values for the tag group.