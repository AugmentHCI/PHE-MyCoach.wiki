# PHE MyCoach

## Module data

### `Module` data structure
A module is a JSON stored as a JS object in a separate file (e.g. `PainEducationScript.js`). This can be imported by the ModuleParser to render the appropriate content. The module consists of a `module-title`, the `submodule-count` and an array of `submodules`.
```
const PainEducationScript = {
    "module-title": "Pijneducatie",
    "submodule-count": 6,
    "submodules": [ { ... } ]
}
export default PainEducationScript;
```
### `Submodule` data structure
Each `Module` consists of an array of `submodules`, which contain the following information:
* `code` `{String}`: The unique code of the submodule.
* `title` `{String}`: The title of the submodules.
* `title-markup` `{Array[String]}`: The title with each array-entry being a new line (used for formatting).
* `part` `{Int}`: The number of the submodule.
* `description` `{String}`: The short description of the module.
* `duration` `{String}`: The duration of the module.
* `type` `{String}`: The type of module it is (e.g. Informative, Interactive, etc.).
* `image` `{String}`: The image SVG title that represents the module.
* `cards` `{Array[Card]}`: The cards that make up the module (see below).
```
{ "code": "PE-MOD1",
  "title": "How pain emerges",
  "title-markup": ["How pain", "emerges"],
  "part": 1,
  "description": "Lorem ipsum",
  "duration": "10 minutes",
  "type": "Informative",
  "image": "new-ideas",
  "cards": [ { ... } ] 
}
```
### `Card` data structure
Cards are formatted in JSON, and contain the following fields:
* `code` `{String}`: A unique code of the card (module code - submodule code - card id, e.g. `"PE-MOD1-CARD1"`)
* `title` `{String}`: The header title used for the card.
* `contents` `{Array[Content]}`: The array of contents that belong to the card.

```
{  "code": "PE-MOD1-CARD1",
   "header": "Inleiding",
   "card-contents": [ { ... } ]
}
```

## User data
This describes the format that is used to store the user data.
```
{user: "id"}
```
