# Migrating from 2.x to 3.x

Version 3 regenerates every FHIR data type from the official FHIR StructureDefinitions and adds HAPI-style model classes. The data types are more accurate than before, and that is where most of the breaking changes come from: code that compiled against a wrong type in 2.x can fail to compile in 3.x.

Almost every change is a compile-time change. After upgrading, run your type check and work through the errors with this guide. The few changes in runtime behaviour are in the [utilities](#utilities) and are marked **Runtime**.

#### Table of Contents

- [Before you start](#before-you-start)
- [Imports](#imports)
- [All FHIR versions](#all-fhir-versions)
- [R4 (`fhirR4`, `IfhirR4`)](#r4-fhirr4-ifhirr4)
- [R5 (`fhirR5`)](#r5-fhirr5)
- [R3 (`fhirR3`)](#r3-fhirr3)
- [Utilities](#utilities)
- [Optional: move to the model classes](#optional-move-to-the-model-classes)

## Before you start

```shell
$ npm i @smile-cdr/fhirts@3
```

- The published package still works with TypeScript 5 and later, in CommonJS and ESM projects, with any `moduleResolution` setting. You do not need to upgrade TypeScript or Node to use it.
- `dstu2` and `QueryBuilder` are unchanged.
- What to expect by FHIR version:

| You use | Amount of work |
|---|---|
| `fhirR4`, `IfhirR4` | Small. Mostly date fields and a few properties that were `any` or `string`. |
| `fhirR5` | Medium. Coded elements are now typed with their codes, and properties that are not in FHIR R5 are gone. |
| `fhirR3` | Large. The R3 types were rewritten; several type names changed and the helper methods are gone. |
| Utilities | Small. Results that were `any` are typed. |

## Imports

Imports from the package root work as before:

```ts
import { fhirR4, IfhirR4, fhirR5, fhirR3, BundleUtils } from '@smile-cdr/fhirts';
```

### Deep imports of single files

Each data type now shares one file with its backbone elements, so the files for backbone elements no longer exist. Import from an entry point instead.

```ts
// 2.x
import { PatientContact } from '@smile-cdr/fhirts/dist/FHIR-R4/classes/patientContact';
import { BundleEntry } from '@smile-cdr/fhirts/dist/FHIR-R5/bundleEntry';
import { Patient } from '@smile-cdr/fhirts/dist/FHIR-R3';

// 3.x
import type { PatientContact } from '@smile-cdr/fhirts/r4';
import type { BundleEntry } from '@smile-cdr/fhirts/r5';
import type { Patient } from '@smile-cdr/fhirts/r3';
```

### Paths outside `dist`

The package now has an `exports` map. Paths under `@smile-cdr/fhirts/dist/` still resolve; any other deep path, such as `@smile-cdr/fhirts/src/...`, does not. Use one of the entry points:

| Entry point | Contents |
|---|---|
| `@smile-cdr/fhirts` | Data types of every version and the utilities |
| `@smile-cdr/fhirts/utils` | `BundleUtils`, `ResourceUtils`, `QueryBuilder`, `PatchUtils`, `fhirtsConstants` |
| `@smile-cdr/fhirts/r3`, `/r4`, `/r5`, `/dstu2` | Data types of one version |
| `@smile-cdr/fhirts/r4/interfaces` | The `IPatient`-style R4 interfaces |
| `@smile-cdr/fhirts/r3/model`, `/r4/model`, `/r5/model` | Model classes of one version |

Importing only what you need also makes your bundle smaller. See [Entry points and bundle size](GETTINGSTARTED.md#entry-points-and-bundle-size).

## All FHIR versions

### Elements named after reserved words

These elements now have the name FHIR JSON uses. The 2.x names had a leading underscore, which did not match the JSON a server sends.

| 2.x | 3.x |
|---|---|
| `_function` | `function` |
| `_class` | `class` |
| `_import` | `import` |
| `_extends` | `extends` |
| `_for` | `for` |
| `_abstract` | `abstract` |
| `_short` | `short` |
| `_case` | `case` |
| `_const` | `const` |

```ts
// 2.x
const taskSubject = task._for;
const encounterClasses = encounter._class;

// 3.x
const taskSubject = task.for;
const encounterClasses = encounter.class;
```

Destructuring needs a new name, because the property name is a reserved word:

```ts
const { for: taskSubject } = task;
```

This mostly affects R5 (34 elements). In R4 it affects `StructureMap.import` and `StructureMapGroup.extends`.

### Required primitives are optional

An element FHIR requires is a required property only when it is a complex type. Required primitives (`Bundle.type`, `Observation.status`, `Extension.url`, `Narrative.div` and others) are optional, because FHIR JSON may carry only the extension of a primitive.

Building objects is not affected. Reading one of these properties now gives `T | undefined`:

```ts
// 2.x
const bundleType: fhirR4.Bundle.TypeEnum = bundle.type;

// 3.x
const bundleType: fhirR4.Bundle.TypeEnum | undefined = bundle.type;
if (bundle.type === 'transaction') {
  // ...
}
```

To check that required elements are present, use `validate()` on the [model classes](#optional-move-to-the-model-classes).

## R4 (`fhirR4`, `IfhirR4`)

### Date fields are `Date | string`

Every `date`, `dateTime` and `instant` element is `Date | string`. In 2.x, 121 of them accepted a `Date` and the rest, such as `Patient.birthDate` and `Observation.effectiveDateTime`, were `string`. Assigning is not affected. Code that reads one of those as a `string` has to handle a `Date`:

```ts
// 2.x
const birthYear = patient.birthDate?.substring(0, 4);

// 3.x
const birthDate =
  patient.birthDate instanceof Date ? patient.birthDate.toISOString() : patient.birthDate;
const birthYear = birthDate?.substring(0, 4);
```

### `resourceType` is the literal resource name

`resourceType` was `string` on `Basic` and 18 other `fhirR4` classes, and on every `IfhirR4` interface. It is now the literal name, so a `string` variable is no longer accepted, and you can narrow on it.

```ts
// 2.x
const resourceTypeName: string = 'Patient';
const patient: IfhirR4.IPatient = { resourceType: resourceTypeName };

// 3.x
const patient: IfhirR4.IPatient = { resourceType: 'Patient' };
```

### Properties that were `any`

The 18 properties typed `any` have their FHIR type. A value outside the value set no longer compiles, and a `string` variable needs to be checked or cast.

```ts
// 2.x
bundleRequest.method = httpMethodFromConfig; // any string compiled

// 3.x
bundleRequest.method = fhirR4.BundleRequest.MethodEnum.POST;
bundleRequest.method = httpMethodFromConfig as fhirR4.BundleRequest.MethodEnum;
```

Affected properties include `BundleRequest.method`, `BundleSearch.mode`, `OperationOutcomeIssue.severity` and `code`, and `AllergyIntolerance.category`.

### `Extension.valueAge`, `valueCount`, `valueDistance`, `valueDuration`

These were `string` and are now `Age`, `Count`, `Distance` and `Duration`.

```ts
// 2.x
const extension: fhirR4.Extension = { url: durationUrl, valueDuration: '5' };

// 3.x
const extension: fhirR4.Extension = {
  url: durationUrl,
  valueDuration: { value: 5, unit: 'min', system: 'http://unitsofmeasure.org', code: 'min' },
};
```

### Removed properties

- `modifierExtension` is removed from 14 elements that FHIR types as `Element`, for example `TimingRepeat` and `DosageDoseAndRate`. Use `extension`.
- `contained` is removed from `ExampleScenarioInstance`.
- `Expression.LanguageEnum` is removed, because the binding is not required in FHIR. `Expression.language` is a `string`:

```ts
// 2.x
expression.language = fhirR4.Expression.LanguageEnum.Textfhirpath;

// 3.x
expression.language = 'text/fhirpath';
```

### `IfhirR4` interfaces extend the `fhirR4` classes

`IfhirR4.IPatient` now extends `fhirR4.Patient`, so the two always have the same properties. Everything listed above for `fhirR4` applies to `IfhirR4` too. No change is needed in how you use the interfaces.

## R5 (`fhirR5`)

### Coded elements are typed with their codes

384 elements with a required value set were `string` and now have a code type, with constants in a namespace as in R4.

```ts
// 2.x
const patient: fhirR5.Patient = { resourceType: 'Patient', gender: genderFromForm };

// 3.x: a known code
const patient: fhirR5.Patient = {
  resourceType: 'Patient',
  gender: fhirR5.Patient.GenderEnum.Female,
};

// 3.x: a string from elsewhere
const patient: fhirR5.Patient = {
  resourceType: 'Patient',
  gender: genderFromForm as fhirR5.Patient.GenderEnum,
};
```

String literals that are valid codes (`gender: 'female'`) compile without changes.

### Properties that are not in FHIR R5

137 properties that the 2.x types had but FHIR R5 does not define are removed:

- The 34 underscore forms of reserved words. See [Elements named after reserved words](#elements-named-after-reserved-words).
- `modifierExtension` on 17 elements that FHIR types as `Element`. Use `extension`.
- 86 others, such as `author`, `editor`, `reviewer`, `endorser`, `topic` and `relatedArtifact` on resources that do not define them (for example `Questionnaire.author` and `ObservationDefinition.endorser`).

A FHIR server ignores or rejects these properties, so remove them. If you need to carry the data, use an extension.

### `Xhtml`

`Xhtml` was an empty interface and is now `string`, so `Narrative.div` can be read as a string. Remove any casts that worked around it:

```ts
// 2.x
const hasTable = (narrative.div as string).includes('<table');

// 3.x
const hasTable = narrative.div?.includes('<table');
```

## R3 (`fhirR3`)

The R3 types were hand-written and covered 32 resources. They are now generated from the STU3 definitions like R4 and R5, and cover all 117 resources.

### Properties are optional

In 2.x every property was required, so objects usually needed a cast. Now only required elements of a complex type are required.

```ts
// 2.x
const patient = { resourceType: 'Patient', active: true } as fhirR3.Patient;

// 3.x
const patient: fhirR3.Patient = { resourceType: 'Patient', active: true };
```

Reading a property now gives `T | undefined`, so add the checks the compiler asks for (`patient.name?.[0]`).

Some properties also had the wrong cardinality in 2.x. For example `Patient.address` was a single `Address` and is now `Array<Address>`.

### `Code`

`Code` was a class with a validating constructor. It is now the alias `string`, as in R4 and R5, and coded elements with a required value set have a code type.

```ts
// 2.x
patient.gender = new fhirR3.Code('female');
const gender = patient.gender.getcode();

// 3.x
patient.gender = fhirR3.Patient.GenderEnum.Female;
const gender = patient.gender;
```

### Date fields

Date fields were `string | Date` and are now `string`, which is what FHIR JSON carries.

```ts
// 2.x
patient.birthDate = new Date(1990, 0, 31);

// 3.x
patient.birthDate = '1990-01-31';
```

### Setter methods

The data types no longer have methods. The setters that existed on a few 2.x classes move to the model classes, with HAPI naming:

| 2.x (`fhirR3`) | 3.x (`@smile-cdr/fhirts/r3/model`) |
|---|---|
| `usageContext.setvalueQuantity(quantity)` | `usageContext.setValueQuantity(quantity)` |
| `enableWhen.setanswerBoolean(true)` | `enableWhen.setAnswerBoolean(true)` |
| `option.setvalueString('Yes')` | `option.setValueString('Yes')` |

The model classes name a backbone element after its full path, so `EnableWhen` is `QuestionnaireItemEnableWhen` there and `FHIROption` is `QuestionnaireItemOption`.

```ts
// 2.x
const enableWhen = new fhirR3.EnableWhen();
enableWhen.question = 'has-allergies';
enableWhen.setanswerBoolean(true);

// 3.x, model class
import { QuestionnaireItemEnableWhen } from '@smile-cdr/fhirts/r3/model';

const enableWhen = new QuestionnaireItemEnableWhen()
  .setQuestion('has-allergies')
  .setAnswerBoolean(true);

// 3.x, plain data type
const enableWhen: fhirR3.QuestionnaireEnableWhen = {
  question: 'has-allergies',
  answerBoolean: true,
};
```

### Renamed types

Backbone elements of the data types follow the naming of R4 and R5: the resource name, then the element name.

| 2.x | 3.x |
|---|---|
| `FHIRElement` | `Element` |
| `BaseResource` | `DomainResource` |
| `DoseCoding` | `Quantity` (`Immunization.doseQuantity`) |
| `PractitionerForImmunization` | `ImmunizationPractitioner` |
| `ImmunizationExplaination` | `ImmunizationExplanation` |
| `VaccinationProtocol` | `ImmunizationVaccinationProtocol` |
| `Qualification` | `PractitionerQualification` |
| `Content` | `DocumentReferenceContent` |
| `Context` | `DocumentReferenceContext` |
| `ContextRelated` | `DocumentReferenceRelated` |
| `Link` | `PatientLink` |
| `Contact` | `PatientContact`, `OrganizationContact` |
| `Payload` | `CommunicationPayload`, `CommunicationRequestPayload` |
| `Requester` | `TaskRequester`, `ProcedureRequestRequester`, `CommunicationRequestRequester` |
| `Item` | `QuestionnaireItem` |
| `EnableWhen` | `QuestionnaireEnableWhen` |
| `FHIROption` | `QuestionnaireOption` |
| `Answer` | `QuestionnaireResponseAnswer` |
| `ReferenceRange` | `ObservationReferenceRange` |
| `Component` | `ObservationComponent` |
| `Participant` | `AppointmentParticipant` |
| `Activity` | `CarePlanActivity` |
| `ActivityDetail` | `CarePlanDetail` |
| `Input` | `TaskInput` |
| `Output` | `TaskOutput` |
| `Restriction` | `TaskRestriction` |
| `AvailableTime` | `PractitionerRoleAvailableTime`, `HealthcareServiceAvailableTime` |
| `NotAvailable` | `PractitionerRoleNotAvailable`, `HealthcareServiceNotAvailable` |
| `BundleSignature` | `Signature` |
| `Search` | `BundleSearch` |
| `Position` | `LocationPosition` |
| `Agent` | `AuditEventAgent` |
| `Network` | `AuditEventNetwork` |
| `Source` | `AuditEventSource` |
| `Entity` | `AuditEventEntity` |
| `EntityDetail` | `AuditEventDetail` |
| `Udi` | `DeviceUdi` |

## Utilities

Values that were `any` are now typed. Code that relied on `any` can show compile errors; the fixes are below.

### `BundleUtils`

`getResources` infers the resource type from the bundle, so the type argument is no longer needed. Passing one still works.

```ts
// 2.x
const claims = bundleUtils.getResources<fhirR4.Claim>(bundle.entry, 'Claim');

// 3.x
const claims = bundleUtils.getResources(bundle.entry, 'Claim'); // fhirR4.Claim[]
```

`getResource` and `getResourceByFullUrl` are typed `| null | undefined`. They have always returned `undefined` when nothing matches, so compare loosely or use optional chaining:

```ts
// 2.x
if (bundleUtils.getResource(bundle.entry, patientId) !== null) {
  // also ran when nothing was found
}

// 3.x
const patient = bundleUtils.getResource(bundle.entry, patientId);
if (patient != null) {
  // ...
}
```

**Runtime:** `getResources` skips bundle entries that have no `resource`. In 2.x it threw.

### `ResourceUtils`

`getValuesAtResourcePath` returns `unknown[]` instead of `any[]` unless you give the value type:

```ts
// 2.x
const familyNames = resourceUtils.getValuesAtResourcePath(patient, 'Patient.name.family');
const upperCaseNames = familyNames.map((familyName) => familyName.toUpperCase());

// 3.x
const familyNames = resourceUtils.getValuesAtResourcePath<string>(patient, 'Patient.name.family');
const upperCaseNames = familyNames.map((familyName) => familyName.toUpperCase());
```

`getIdentifiersByProperty` and `getCodingsByProperty` only accept the primitive elements that can be compared with a string: `id`, `use`, `system` and `value` for identifiers, and `id`, `system`, `version`, `code`, `display` and `userSelected` for codings. Properties such as `type`, `period`, `assigner` and `extension` never matched and no longer compile.

The three filters return the type of the list they are given, so the type argument and casts on the result can go:

```ts
// 2.x
const officialIdentifiers = resourceUtils.getIdentifiersByProperty<fhirR4.Identifier>(
  patient.identifier,
  'use',
  'official',
);

// 3.x
const officialIdentifiers = resourceUtils.getIdentifiersByProperty(patient.identifier, 'use', 'official');
```

**Runtime:**

- `getAllReferencesFromResource` no longer returns each reference with a leading `"`. Remove any code that stripped it.

```ts
// 2.x
const references = resourceUtils
  .getAllReferencesFromResource(carePlan)
  .map((reference) => reference.replace(/^"/, ''));

// 3.x
const references = resourceUtils.getAllReferencesFromResource(carePlan);
```

- `getValuesAtResourcePath` keeps `false`, `0` and numbers inside arrays, which 2.x dropped. Results can have more values than before.
- `getValuesAtResourcePath` returns nothing when the path continues past a primitive (`Patient.active.value`). In 2.x it returned the primitive.

### `PatchUtils`

`getPatchParameters()` returns a typed `Parameters` resource, and **Runtime:** a new object on every call. In 2.x it returned the internal object, so operations created later also appeared in a result already returned. If you relied on that, call `getPatchParameters()` again after adding operations.

```ts
// 2.x
const patchParameters = patchUtils.getPatchParameters();
patchUtils.createDeleteParameters('Patient.photo');
await send(patchParameters); // included the delete

// 3.x
patchUtils.createDeleteParameters('Patient.photo');
await send(patchUtils.getPatchParameters());
```

The `create...` methods return the `PatchUtils` instance, so calls can be chained. Existing `PATCH_DATATYPE` members are unchanged; 44 more were added.

## Optional: move to the model classes

Nothing requires you to adopt the model classes; the data types keep working as plain object shapes. They are worth a look where you build resources by hand or need runtime checks, because they do at runtime what the data types can only do at compile time.

```ts
// Data types: no runtime checks
import type { Patient } from '@smile-cdr/fhirts/r4';

const patient: Patient = {
  resourceType: 'Patient',
  name: [{ family: 'Smith', given: ['Jane'] }],
  gender: 'female',
  birthDate: '1990-01-31',
};
```

```ts
// Model classes: setters throw on invalid values, validate() reports what is missing
import { Patient } from '@smile-cdr/fhirts/r4/model';

const patient = new Patient().setGender('female').setBirthDate('1990-01-31');
patient.addName().setFamily('Smith').addGiven('Jane');

const validationIssues = patient.validate();
const patientJson = patient.toJSON(); // plain FHIR JSON, typed as the data type
```

A model class reads the JSON you already have, and `toJSON()` gives it back, so you can adopt them one call site at a time:

```ts
const patient = Patient.fromJSON(patientJsonFromServer);
if (patient.hasBirthDate()) {
  const birthDate = patient.getBirthDate();
}
```

See [Model classes with getters, setters and validation](GETTINGSTARTED.md#model-classes-with-getters-setters-and-validation) for the full API.
