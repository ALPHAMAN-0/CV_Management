# C4 Level 4: Code, the core attribute library classes

This level shows the classes of the attribute library, the part of the domain model that exists today. Only fields and relations that the code shows are drawn. Planned profile values, projects and positions are not in the code yet.

```mermaid
classDiagram
    class AttributeDefinition {
        +int Id
        +string Name
        +string NormalizedName
        +string Description
        +AttributeCategory Category
        +AttributeType Type
        +SystemAttributeKey SystemKey
        +int Version
    }
    class AttributeOption {
        +int Id
        +string Label
        +int SortOrder
    }
    class Profile {
        +string UserId
        +int Version
        +DateTimeOffset UpdatedAt
    }
    class AttributeType {
        <<enumeration>>
        String
        Text
        Number
        Date
        Period
        Boolean
        Dropdown
        Image
    }
    class SystemAttributeKey {
        <<enumeration>>
        FirstName
        LastName
        Location
        Photo
    }
    AttributeDefinition "1" *-- "0..*" AttributeOption : contains
    AttributeDefinition --> AttributeType : has type
    AttributeDefinition --> SystemAttributeKey : marks system attribute
```

## Notes

- `AttributeDefinition.Name` is written only through `Rename`, so `NormalizedName` (trimmed, upper case) never drifts from it. The database enforces its uniqueness.
- `AttributeDefinition.Type` is fixed at creation, because stored values live in the slot of the type.
- `AttributeOption` belongs to one attribute. Removing an option deletes its row.
- `Profile` is keyed by the user id (`UserId`). It is created on first sign-in. The Profile carries the version token for the aggregate; values and projects are planned.
- `AttributeCategory` has eight members: Personal, Contact, Education, Experience, Skills, Languages, Certifications and Other.

**Evidence:** `src/CvPlatform.Domain/AttributeDefinition.cs`, `AttributeOption.cs`, `AttributeType.cs`, `AttributeCategory.cs`, `SystemAttributeKey.cs`, `Profile.cs`
