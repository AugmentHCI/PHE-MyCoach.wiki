# PHE MyCoach

## Module data

A module is stored in a JS object in a separate file (e.g. `PainEducationScript.js`). This can be imported by the ModuleParser to render the appropriate content. The module consists of a title, the `submodule-count` and an array of `submodules`.
```
const PainEducationScript = {
    "module-title": "Pijneducatie",
    "submodule-count": 6,
    "submodules": [{"PE-MOD1": {
        "title": "Ontstaan van pijn",
        "title-markup": ["Ontstaan", "van pijn"],
        "part": 1,
        "description": "In dit onderdeel zien we hoe pijn ontstaat en de weg die prikkels moeten afleggen naar onze hersenen.",
        "duration": "10 minuten",
        "type": "Informatief",
        "image": "new-ideas",
        "cards": [],
    },
    {"PE-MOD2": {
        "title": "Rol van het brein",
        "title-markup": ["Rol van", "het brein"],
        "part": 2,
        "description": "In dit onderdeel bespreken we welke rol ons brein heeft in het verwerken van onze prikkels, en onze pijnervaring.",
        "duration": "15 minuten",
        "type": "Informatief",
        "image": "new-ideas",
        "cards": [{}]
    }}]
}

export default PainEducationScript;
```

## User data
This describes the format that is used to store the user data.
```
{user: "id"}
```
