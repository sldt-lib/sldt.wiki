## Usage

Module: `sldt/utilsArray`
Each function is imported as an import member (there is no default export)

```javascript
import { isArray } from "sldt/utilsArray";
```

## Functions

### is Array

```typescript
function isArray(arg: any): boolean
```

_in fact, returns typed `arg is any[]` to help your IDE resolve its type and suggest methods_

Simply a link to `window.Array.isArray` function, for brevity

```javascript
if (isArray(response)) {
    // work with response as array, e.g. this.table = response.map()
}
```

### is non-empty (filled) array

```typescript
function isArrayFilled(arg: any): boolean
```

_in fact, returns typed `arg is any[]` to help your IDE resolve its type and suggest methods_

`isArray` + length more than 0

```javascript
if (isArrayFilled(response)) {
    this.displayTable = true;
    this.tableData = response.map((record) => {/*transform*/})
}
```

### Split array into chunks by some count of elements

```typescript
function splitIntoChunks<T>(source: T[], chunkSize: number): T[][]
```

A function you might need to work with high-loaded logic around records (one unnamed big company could not update more than 10 Opportunities in a transaction, this function helped to write a custom mass-record update).
The last chunk may be less than the others if the array is not a multiple of chunk size.

```javascript
const chunkSize = 100;
splitIntoChunks(longArray, chunkSize).forEach((chunk) => {
    serverCall(chunk).then(handleChunkResult).catch(handleChunkError);
})
```

### Filter and map an array

```typescript
function filterMap<T,V>(
    source: T[],
    filterer: (element: T, index: number, array: T[]) => boolean,
    mapper: (element: T, index: number, array: T[]) => V
): V[]
```

Maybe silly method in my hunt for optimizing my code, but in many times I needed to filter required records and them map them, why not to use a single iteration for it?

```javascript
const recordsToUpdate = filterMap(
    this.tableData,
    (tableRow) => tableRow.isSelected,
    (tableRow) => ({Id: tableRow.id, Value__c: tableRow.value})
);
updateOnServer(recordsToUpdate);
```

### Group array elements by key, storing equal key elements in arrays

```typescript
function groupToArrays<T,V>(
    source: T[],
    key: string|((el: T, index: number, array: T[]) => boolean),
    mapper?: (el: T, index: number, array: T[]) => V
): {[key:string]: V[]}
```

The most common task for grouping - common elements are aggregated into array, function returns an object where key is group key and value is an array

```javascript
let contactsByAccountId = groupToArrays(
    contacts,
    (contact) => contact.AccountId,
);
```

```javascript
let contactsByAccountId = groupToArrays(
    contacts,
    "AccountId",
);
```

```javascript
let contactIdsByAccountId = groupToArrays(
    contacts,
    "AccountId",
    contact => contact.Id
);
```

### Group array elements by key storing one element

the same but storing only last element with the same keys

```typescript
function groupToSingleValue<T,V>(
    source: T[],
    key: string|((el: T, index: number, array: T[]) => boolean),
    mapper?: (el: T, index: number, array: T[]) => V
): {[key:string]: V}
```

```javascript
let contactByExternalId = groupToSingleValue(contacts, "ContactExternalId__c");
```

### Group array of arrays concatenating them

```typescript
function groupToConcatenateArrays<T,V>(
    source: T[],
    key: string|((el: T, index: number, array: T[]) => boolean),
    mapper?: (el: T, index: number, array: T[]) => V
):  {[key:string]: V[]}
```

example: group contacts by account external id

```javascript
const contactsByAccountExternalId = groupToConcatenateArrays(
    accounts,
    "AccountExternalId__c",
    account => account.Contacts
);
```

### Group array of elements to a custom group

In case you want to define your own rules to create and fill the group, you can use a generic `group` method.

```typescript
function group<T,V, G>(
    source: T[],
    key: string|((el: T, index: number, array: T[]) => boolean),
    mapper?: (el: T, index: number, array: T[]) => V,
    regroup: (initialGroup: G, newValue: V) => G,
    getInitialGroup?: () => G
):  {[key:string]: G}
```

`regroup` defines how the elements are grouped when a new arrives.
`getInitialGroup` allows to define what object will aggregate the results into. If `getInitialGroup` is not defined, the first call of `regroup` gets `undefined` as a group.

For example, two-level grouping:

```javascript
const pbesByProductIdPricebookId = group(
    pricebookEntries,
    "ProductId",
    , // omit transform, leave the pbe as it is
    (pbesByProductId, pbe) => {
        pbesByProductId[pbe.ProductId] = pbe; return pbesByProductId;
    },
    () => ({})
);
const getListPrice = (pricebookId, productId) => {
    return pbesByProductIdPricebookId[pricebookId][productId];
}
```
