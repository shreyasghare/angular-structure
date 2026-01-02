# Utilities & Helpers Patterns Guide

## Overview

This project uses pure utility functions organized by domain (HTTP, date, number, array, object, etc.). Utilities are stateless, pure functions that can be easily tested and reused.

---

## Utility File Organization

### File Structure

```
src/app/shared/util/
├── http.util.ts              # HTTP utilities
├── date.util.ts              # Date manipulation
├── number.util.ts            # Number utilities
├── arr.util.ts               # Array operations
├── obj.util.ts               # Object operations
├── form.util.ts              # Form utilities
├── condition.util.ts         # Conditional utilities
├── local-storage.util.ts     # LocalStorage utilities
├── map.util.ts               # Map utilities
├── message.util.ts           # Message utilities
├── display-fns.util.ts       # Display functions
├── types.util.ts             # Type utilities
├── vessels.util.ts           # Vessel-specific utilities
├── zone.util.ts              # Zone utilities
├── calendar.util.ts          # Calendar utilities
└── validators/               # Custom validators
    ├── validators.util.ts
    ├── date-validators.util.ts
    └── validators-helper.util.ts
```

### Naming Conventions

- **File**: `kebab-case.util.ts` (e.g., `http.util.ts`)
- **Functions**: `camelCase` (e.g., `toHttpParams`)
- **Export**: Named exports (not default)

---

## HTTP Utilities

### Location: `src/app/shared/util/http.util.ts`

### `toHttpParams`

Converts an object to `HttpParams` for query strings.

```typescript
export function toHttpParams(obj: { [key: string]: any }): HttpParams {
  let params = new HttpParams();
  for (const key in obj) {
    if (obj.hasOwnProperty(key)) {
      const val = obj[key];
      if (val !== null && val !== undefined && val !== '') {
        if (val instanceof Array) {
          val.forEach((item, i) => {
            params = params.append(`${key}[${i}]`, item.toString());
          });
        } else {
          params = params.append(key, val.toString());
        }
      }
    }
  }
  return params;
}
```

**Usage**:
```typescript
const params = toHttpParams({
  page: 1,
  size: 10,
  filters: ['active', 'pending'],
});

this.httpClient.get('/api/data', { params });
```

**Features**:
- Handles arrays (e.g., `filters[0]=active&filters[1]=pending`)
- Skips null/undefined/empty values
- Converts values to strings

---

### `toFormData`

Converts an object to `FormData` for multipart/form-data requests.

```typescript
export function toFormData(obj: { [key: string]: any }): FormData {
  const formData = new FormData();
  for (const key in obj) {
    if (obj.hasOwnProperty(key)) {
      const val = obj[key];
      appendToFormData(formData, key, val);
    }
  }
  return formData;
}
```

**Usage**:
```typescript
const formData = toFormData({
  name: 'John',
  file: fileObject,
  metadata: { key: 'value' },
});

this.httpClient.post('/api/upload', formData);
```

**Features**:
- Handles File objects
- Handles nested objects
- Handles arrays
- Skips null/undefined/empty values

---

### `downloadBlob`

Downloads a Blob as a file.

```typescript
export function downloadBlob(file: Blob, name: string): void {
  const anchor = document.createElement('a');
  const objectUrl = window.URL.createObjectURL(file);
  anchor.href = objectUrl;
  anchor.download = name;
  anchor.click();
  window.URL.revokeObjectURL(objectUrl);
}
```

**Usage**:
```typescript
this.httpClient.get('/api/export', { responseType: 'blob' })
  .subscribe(blob => {
    downloadBlob(blob, 'export.xlsx');
  });
```

---

### `getStaticDataWithErrorCatcher`

Wraps an Observable with error handling for static data.

```typescript
export function getStaticDataWithErrorCatcher<T>(
  fetch: Observable<T[]>,
  errMsg: string,
  toastrMsgSvc: ToastrMessageService,
): Observable<T[]> {
  return fetch.pipe(
    catchError((err) =>
      handleFetchStaticDataError<T>(err, errMsg, toastrMsgSvc),
    ),
  );
}
```

**Usage**:
```typescript
readonly roles$ = getStaticDataWithErrorCatcher(
  this.httpClient.get<Role[]>('/api/roles'),
  'Failed to load roles',
  this.toastrService,
);
```

---

## Date Utilities

### Location: `src/app/shared/util/date.util.ts`

### Date Comparison Functions

```typescript
export function isTwoPeriodsOverlap(
  start1: string,
  end1: string,
  start2: string,
  end2: string,
): boolean {
  const range1Start = dayjs.utc(start1);
  const range1End = dayjs.utc(end1);
  const range2Start = dayjs(start2);
  const range2End = dayjs(end2);

  return (
    range1Start.isSameOrBefore(range2End) &&
    range1End.isSameOrAfter(range2Start)
  );
}

export function isDateWithinPeriod(
  inputDate: string,
  start: string,
  end: string,
): boolean {
  const inputDayjs = dayjs.utc(inputDate);
  const startDayjs = dayjs(start);
  const endDayjs = dayjs(end);

  return inputDayjs.isBetween(startDayjs, endDayjs, undefined, '[]');
}

export function isEndDateBeforeStartDate(start: string, end: string): boolean {
  const startDayjs = dayjs(start);
  const endDayjs = dayjs(end);
  return endDayjs.isBefore(startDayjs);
}
```

**Usage**:
```typescript
if (isDateWithinPeriod(selectedDate, startDate, endDate)) {
  // Date is within range
}
```

**Features**:
- Uses dayjs for date manipulation
- Supports UTC dates
- Handles date range comparisons

---

## Array Utilities

### Location: `src/app/shared/util/arr.util.ts`

### `hasRedundantItems`

Checks if an array has duplicate items.

```typescript
function hasRedundantItems<T>(arr: T[]): boolean {
  const uniqueSet = new Set<T>();
  for (const item of arr) {
    if (uniqueSet.has(item)) {
      return true;
    }
    uniqueSet.add(item);
  }
  return false;
}
```

---

### `removeObjectByKeys`

Removes objects from array matching specified keys.

```typescript
function removeObjectByKeys<T>(
  array: T[],
  object: T,
  keys: (keyof T)[],
): T[] {
  return array.filter(
    (item) => !keys.every((key) => item[key] === object[key]),
  );
}
```

**Usage**:
```typescript
const filtered = removeObjectByKeys(
  items,
  { id: 1, name: 'Test' },
  ['id', 'name']
);
```

---

### `isObjectInArray`

Checks if an object exists in array based on keys.

```typescript
function isObjectInArray<T>(
  array: T[],
  object: T,
  keys: (keyof T)[],
): boolean {
  return array.some((item) => keys.every((key) => item[key] === object[key]));
}
```

---

### `combineAndRemoveDuplicates`

Combines two arrays and removes duplicates based on keys.

```typescript
function combineAndRemoveDuplicates<T>(
  arr1: T[],
  arr2: T[],
  keys: (keyof T)[],
): T[] {
  const set = new Set<string>();
  function getKey(item: T): string {
    return keys.map((key) => item[key]).join('|');
  }
  return arr1.concat(arr2).filter((item) => {
    const key = getKey(item);
    if (set.has(key)) {
      return false;
    } else {
      set.add(key);
      return true;
    }
  });
}
```

---

### `sortArrayByPaths`

Sorts array by multiple paths (nested properties).

```typescript
function sortArrayByPaths<T extends Record<string, any>>(
  arr: T[],
  paths: string[],
): T[] {
  return arr.slice().sort((a, b) => {
    for (const path of paths) {
      const valueA = getValueByPath(a, path);
      const valueB = getValueByPath(b, path);
      if (valueA < valueB) return -1;
      if (valueA > valueB) return 1;
    }
    return 0;
  });
}
```

**Usage**:
```typescript
const sorted = sortArrayByPaths(items, ['customer.name', 'date']);
```

---

## Object Utilities

### Location: `src/app/shared/util/obj.util.ts`

### `getKeyNames`

Gets key names from an object.

```typescript
function getKeyNames<T>(obj: T): Record<keyof T, string> {
  const result: Partial<Record<keyof T, string>> = {};
  for (const key in obj) {
    result[key] = key;
  }
  return result as Record<keyof T, string>;
}
```

---

### `getLabelNames`

Gets formatted label names from object keys.

```typescript
function getLabelNames<T>(
  obj: T,
  customLabels: Partial<Record<keyof T, string>> = {},
  removeIdSuffix = true,
): Record<keyof T, string> {
  const result: Partial<Record<keyof T, string>> = {};
  for (const key in obj) {
    let label = customLabels[key] || key;
    if (!customLabels[key]) {
      label = label
        .replace(/([A-Z])/g, ' $1')
        .replace(/^\w/, (c) => c.toUpperCase());
      if (removeIdSuffix && label.endsWith(' Id')) {
        label = label.slice(0, -3);
      }
    }
    result[key] = label;
  }
  return result as Record<keyof T, string>;
}
```

**Usage**:
```typescript
const labels = getLabelNames(customer, {
  firstName: 'First Name',
  lastName: 'Last Name',
});
// { firstName: 'First Name', lastName: 'Last Name', ... }
```

---

### `getValueByPath`

Gets nested value from object using dot notation path.

```typescript
function getValueByPath<T extends Record<string, any>>(
  obj: T,
  path: string,
): any {
  return path.split('.').reduce((acc, part) => {
    if (Array.isArray(acc)) {
      return acc
        .filter((item) => !!item && !item.isDynamic)
        .map((item) => item[part]);
    }
    return acc && acc[part];
  }, obj);
}
```

**Usage**:
```typescript
const value = getValueByPath(customer, 'address.city');
```

---

## Number Utilities

### Location: `src/app/shared/util/number.util.ts`

### `parseNumber`

Safely parses number, returns 0 if null.

```typescript
function parseNumber(input: number | null): number {
  return input ?? 0;
}
```

---

## Form Utilities

### Location: `src/app/shared/util/form.util.ts`

Form-specific utilities for validation, transformation, etc.

---

## LocalStorage Utilities

### Location: `src/app/shared/util/local-storage.util.ts`

Utilities for LocalStorage operations with type safety.

---

## Best Practices

### ✅ DO

1. **Keep functions pure** - No side effects, no state
2. **Use TypeScript generics** - For reusable functions
3. **Handle null/undefined** - Always check for null values
4. **Export named exports** - Not default exports
5. **Group related functions** - By domain (HTTP, date, etc.)
6. **Document complex functions** - Add JSDoc comments
7. **Test utilities** - Pure functions are easy to test
8. **Use const** - For immutable values

### ✖ AVOID

1. **Don't mutate inputs** - Always return new values
2. **Don't use `any`** - Use generics or proper types
3. **Don't create side effects** - Keep functions pure
4. **Don't mix domains** - Keep utilities focused
5. **Don't forget null checks** - Handle edge cases
6. **Don't create utilities for one-off use** - Only if reusable

---

## Creating New Utilities

### Step-by-Step Guide

#### 1. Determine Domain

Choose appropriate file or create new one:
- HTTP operations → `http.util.ts`
- Date operations → `date.util.ts`
- Array operations → `arr.util.ts`
- Object operations → `obj.util.ts`

#### 2. Create Pure Function

```typescript
// date.util.ts
export function formatDateRange(start: string, end: string): string {
  const startDate = dayjs(start).format('MMM DD, YYYY');
  const endDate = dayjs(end).format('MMM DD, YYYY');
  return `${startDate} - ${endDate}`;
}
```

#### 3. Add Type Safety

```typescript
export function formatDateRange(
  start: string | Date,
  end: string | Date,
): string {
  const startDate = dayjs(start).format('MMM DD, YYYY');
  const endDate = dayjs(end).format('MMM DD, YYYY');
  return `${startDate} - ${endDate}`;
}
```

#### 4. Handle Edge Cases

```typescript
export function formatDateRange(
  start: string | Date | null,
  end: string | Date | null,
): string {
  if (!start || !end) {
    return 'N/A';
  }
  const startDate = dayjs(start).format('MMM DD, YYYY');
  const endDate = dayjs(end).format('MMM DD, YYYY');
  return `${startDate} - ${endDate}`;
}
```

#### 5. Export from File

```typescript
export { formatDateRange, isDateValid, ... };
```

---

## Testing Utilities

### Basic Test Structure

```typescript
import { formatDateRange } from './date.util';

describe('formatDateRange', () => {
  it('should format date range', () => {
    const result = formatDateRange('2024-01-01', '2024-01-31');
    expect(result).toBe('Jan 01, 2024 - Jan 31, 2024');
  });

  it('should handle null values', () => {
    const result = formatDateRange(null, null);
    expect(result).toBe('N/A');
  });
});
```

### Testing Pure Functions

Pure functions are easy to test - same input always produces same output:

```typescript
describe('toHttpParams', () => {
  it('should convert object to HttpParams', () => {
    const params = toHttpParams({ page: 1, size: 10 });
    expect(params.get('page')).toBe('1');
    expect(params.get('size')).toBe('10');
  });

  it('should handle arrays', () => {
    const params = toHttpParams({ filters: ['a', 'b'] });
    expect(params.getAll('filters[0]')).toContain('a');
  });

  it('should skip null values', () => {
    const params = toHttpParams({ page: 1, filter: null });
    expect(params.has('filter')).toBe(false);
  });
});
```

---

## Utility Patterns

### Pattern 1: Generic Functions

```typescript
export function mapArray<T, R>(
  arr: T[],
  mapper: (item: T) => R,
): R[] {
  return arr.map(mapper);
}
```

### Pattern 2: Null-Safe Functions

```typescript
export function safeGet<T>(
  obj: T | null | undefined,
  defaultValue: T,
): T {
  return obj ?? defaultValue;
}
```

### Pattern 3: Predicate Functions

```typescript
export function filterArray<T>(
  arr: T[],
  predicate: (item: T) => boolean,
): T[] {
  return arr.filter(predicate);
}
```

### Pattern 4: Transformation Functions

```typescript
export function transformObject<T, R>(
  obj: T,
  transformer: (key: keyof T, value: T[keyof T]) => R,
): R[] {
  return Object.keys(obj).map((key) =>
    transformer(key as keyof T, obj[key as keyof T]),
  );
}
```

---

## Integration with Services

### Using Utilities in Services

```typescript
import { toHttpParams } from '../util/http.util';
import { isDateWithinPeriod } from '../util/date.util';

@Injectable({ providedIn: 'root' })
export class MyService {
  getData(params: FilterParams): Observable<Data[]> {
    const httpParams = toHttpParams(params);
    return this.httpClient.get<Data[]>('/api/data', { params: httpParams });
  }

  isDateValid(date: string, start: string, end: string): boolean {
    return isDateWithinPeriod(date, start, end);
  }
}
```

---

## Troubleshooting

### Issue: Function not found

**Solution**: Check import path, ensure function is exported.

### Issue: Type errors

**Solution**: Add proper TypeScript types, use generics for flexibility.

### Issue: Null reference errors

**Solution**: Add null checks, use nullish coalescing (`??`).

---

**End of Utilities & Helpers Patterns Guide**

