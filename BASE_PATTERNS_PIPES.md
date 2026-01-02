# Pipes Patterns Guide

## Overview

This project uses Angular standalone pipes for data transformation in templates. Pipes provide a clean way to format and transform data without modifying the source data.

---

## When to Use Pipes vs Computed Signals

### Use Pipes When:
- ✅ Simple data transformation (formatting, parsing)
- ✅ Reusable across multiple templates
- ✅ Pure transformations (no side effects)
- ✅ Template-only transformations

### Use Computed Signals When:
- ✅ Complex calculations
- ✅ Derived state that changes frequently
- ✅ Component-specific transformations
- ✅ Need reactivity in component logic

---

## Pipe Structure

### Basic Standalone Pipe

```typescript
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({
  name: 'myPipe',
  standalone: true,
})
export class MyPipe implements PipeTransform {
  transform(value: any, ...args: any[]): any {
    // Transformation logic
    return transformedValue;
  }
}
```

### Key Points

- ✅ Always use `standalone: true`
- ✅ Implement `PipeTransform` interface
- ✅ `transform()` method takes value and optional arguments
- ✅ Keep pipes pure (no side effects)
- ✅ Return transformed value

---

## Pure vs Impure Pipes

### Pure Pipes (Default)

Pure pipes are **automatically memoized** - Angular only re-executes them when input values change.

```typescript
@Pipe({
  name: 'purePipe',
  standalone: true,
  pure: true, // Default, can be omitted
})
export class PurePipe implements PipeTransform {
  transform(value: string): string {
    return value.toUpperCase();
  }
}
```

**Use pure pipes for**:
- Simple transformations
- Formatting
- Filtering/sorting (when inputs change)

### Impure Pipes

Impure pipes execute on **every change detection cycle** - use sparingly!

```typescript
@Pipe({
  name: 'impurePipe',
  standalone: true,
  pure: false, // Impure - runs every change detection
})
export class ImpurePipe implements PipeTransform {
  transform(value: any[]): any[] {
    // This runs on every change detection!
    return value.filter(item => item.isActive);
  }
}
```

**⚠️ Avoid impure pipes** - Use computed signals or methods instead.

---

## Available Pipes

### 1. Enum to Array Pipe

**Purpose**: Converts TypeScript enums to arrays for use in templates.

```typescript
@Pipe({
  name: 'enumToArray',
  standalone: true,
})
export class EnumToArrayPipe implements PipeTransform {
  transform(value: any): EnumKeyValue[] {
    const keys = Object.keys(value);
    return keys.slice(keys.length / 2).map((key) => ({
      key,
      value: value[key],
    }));
  }
}
```

**Usage**:
```html
@for (item of StatusEnum | enumToArray; track item.key) {
  <option [value]="item.value">{{ item.key }}</option>
}
```

---

### 2. Parse Number Pipe

**Purpose**: Safely parses values to numbers.

```typescript
@Pipe({
  name: 'parseNumber',
  standalone: true,
})
export class ParseNumberPipe implements PipeTransform {
  transform(value: any): number | null {
    if (typeof value === 'number') {
      return value;
    }
    return null;
  }
}
```

**Usage**:
```html
{{ value | parseNumber }}
```

---

### 3. Period Pipe

**Purpose**: Converts frequency (Hertz) to period.

```typescript
@Pipe({
  name: 'period',
  standalone: true,
})
export class PeriodPipe implements PipeTransform {
  transform(
    value: number,
    unit: 's' | 'm' = 's',
    numSignificantFigures: number = 3,
  ): number {
    return transformFrequencyToPeriod(value, unit, numSignificantFigures);
  }
}
```

**Usage**:
```html
{{ frequency | period:'s':3 }}
```

---

### 4. Number Scientific Notation Pipe

**Purpose**: Formats numbers in scientific notation.

```typescript
@Pipe({
  name: 'numberScientificNotation',
  standalone: true,
})
export class NumberScientificNotationPipe implements PipeTransform {
  transform(value: number, precision: number = 2): string {
    return value.toExponential(precision);
  }
}
```

**Usage**:
```html
{{ largeNumber | numberScientificNotation:3 }}
```

---

### 5. Marker Options Pipe (Google Maps)

**Purpose**: Transforms data to Google Maps marker options.

```typescript
@Pipe({
  name: 'markerOptions',
  standalone: true,
})
export class MarkerOptionsPipe implements PipeTransform {
  transform(value: LocationData): google.maps.MarkerOptions {
    return {
      position: { lat: value.lat, lng: value.lng },
      title: value.name,
    };
  }
}
```

**Usage**:
```html
<google-map>
  <map-marker [options]="location | markerOptions"></map-marker>
</google-map>
```

---

### 6. Advanced Marker Options Pipe

**Purpose**: Transforms data to Google Maps Advanced Marker options.

```typescript
@Pipe({
  name: 'advancedMarkerOptions',
  standalone: true,
})
export class AdvancedMarkerOptionsPipe implements PipeTransform {
  transform(value: LocationData): google.maps.marker.AdvancedMarkerElementOptions {
    return {
      position: { lat: value.lat, lng: value.lng },
      title: value.name,
    };
  }
}
```

---

## Creating New Pipes

### Step-by-Step Guide

#### 1. Create Pipe File

**Location**: `src/app/shared/pipes/<name>.pipe.ts`

```typescript
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({
  name: 'myPipe',
  standalone: true,
})
export class MyPipe implements PipeTransform {
  transform(value: string, prefix: string = ''): string {
    return `${prefix}${value}`;
  }
}
```

#### 2. Export from Index (Optional)

```typescript
// shared/pipes/index.ts
export * from './my.pipe';
```

#### 3. Use in Component

```typescript
import { Component } from '@angular/core';
import { MyPipe } from '../pipes/my.pipe';

@Component({
  selector: 'vsp-example',
  standalone: true,
  imports: [MyPipe],
  template: `
    <div>{{ value | myPipe:'Prefix: ' }}</div>
  `,
})
export class ExampleComponent {
  value = 'Hello';
}
```

---

## Pipe Patterns

### Pattern 1: Simple Transformation

```typescript
@Pipe({
  name: 'uppercase',
  standalone: true,
})
export class UppercasePipe implements PipeTransform {
  transform(value: string): string {
    return value?.toUpperCase() ?? '';
  }
}
```

### Pattern 2: Multiple Arguments

```typescript
@Pipe({
  name: 'format',
  standalone: true,
})
export class FormatPipe implements PipeTransform {
  transform(value: number, format: string, precision: number = 2): string {
    return value.toFixed(precision);
  }
}
```

**Usage**: `{{ value | format:'currency':2 }}`

### Pattern 3: Array Transformation

```typescript
@Pipe({
  name: 'filter',
  standalone: true,
})
export class FilterPipe implements PipeTransform {
  transform<T>(value: T[], predicate: (item: T) => boolean): T[] {
    return value?.filter(predicate) ?? [];
  }
}
```

**⚠️ Note**: Array filtering in pipes can be inefficient. Prefer computed signals for complex filtering.

### Pattern 4: Null Safety

```typescript
@Pipe({
  name: 'safe',
  standalone: true,
})
export class SafePipe implements PipeTransform {
  transform<T>(value: T | null | undefined, defaultValue: T): T {
    return value ?? defaultValue;
  }
}
```

**Usage**: `{{ value | safe:'N/A' }}`

### Pattern 5: Chaining Pipes

```typescript
// Multiple pipes can be chained
{{ value | pipe1 | pipe2 | pipe3 }}
```

**Example**:
```html
{{ amount | currency:'USD':'symbol':'1.2-2' | uppercase }}
```

---

## Best Practices

### ✅ DO

1. **Keep pipes pure** - No side effects, no state
2. **Handle null/undefined** - Always check for null values
3. **Use TypeScript types** - Type inputs and outputs
4. **Make pipes reusable** - Generic transformations
5. **Document complex pipes** - Add JSDoc comments
6. **Export pure functions** - Export transform logic for reuse
7. **Use Angular built-in pipes** - When available (date, currency, etc.)

### ✖ AVOID

1. **Don't create impure pipes** - Use computed signals instead
2. **Don't put business logic** - Keep pipes focused on formatting
3. **Don't mutate input** - Always return new values
4. **Don't subscribe in pipes** - Pipes should be synchronous
5. **Don't use pipes for complex calculations** - Use computed signals
6. **Don't forget null checks** - Handle null/undefined gracefully

---

## Performance Considerations

### Pure Pipes are Memoized

Angular automatically memoizes pure pipes - they only re-execute when inputs change:

```typescript
// This only runs when 'value' changes
{{ value | myPipe }}
```

### Impure Pipes Run Every Change Detection

```typescript
// ⚠️ This runs on EVERY change detection cycle!
@Pipe({ pure: false })
export class ExpensivePipe {
  transform(value: any[]) {
    // Expensive operation runs constantly
    return value.map(/* ... */).filter(/* ... */).sort(/* ... */);
  }
}
```

**Solution**: Use computed signals instead:

```typescript
readonly filteredData = computed(() => 
  this.data().map(/* ... */).filter(/* ... */).sort(/* ... */)
);
```

---

## Testing Pipes

### Basic Test Structure

```typescript
import { MyPipe } from './my.pipe';

describe('MyPipe', () => {
  let pipe: MyPipe;

  beforeEach(() => {
    pipe = new MyPipe();
  });

  it('should transform value', () => {
    expect(pipe.transform('hello')).toBe('HELLO');
  });

  it('should handle null', () => {
    expect(pipe.transform(null)).toBe('');
  });

  it('should accept arguments', () => {
    expect(pipe.transform('hello', 'prefix')).toBe('prefixhello');
  });
});
```

### Testing with Angular Testing Utilities

```typescript
import { Component } from '@angular/core';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { MyPipe } from './my.pipe';

@Component({
  template: `{{ value | myPipe }}`,
  standalone: true,
  imports: [MyPipe],
})
class TestComponent {
  value = 'test';
}

describe('MyPipe Integration', () => {
  let fixture: ComponentFixture<TestComponent>;
  let component: TestComponent;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [TestComponent],
    });

    fixture = TestBed.createComponent(TestComponent);
    component = fixture.componentInstance;
  });

  it('should transform in template', () => {
    fixture.detectChanges();
    expect(fixture.nativeElement.textContent.trim()).toBe('TEST');
  });
});
```

---

## Pipe File Structure

### Standard Structure

```
src/app/shared/pipes/
├── my-pipe.pipe.ts
├── my-pipe.pipe.spec.ts
└── index.ts (optional)
```

### Naming Conventions

- **File**: `kebab-case.pipe.ts` (e.g., `parse-number.pipe.ts`)
- **Class**: `PascalCasePipe` (e.g., `ParseNumberPipe`)
- **Name**: `camelCase` (e.g., `parseNumber`)

---

## Integration with Components

### Using Pipes in Templates

```typescript
import { Component } from '@angular/core';
import { ParseNumberPipe } from '../pipes/parse-number.pipe';

@Component({
  selector: 'vsp-example',
  standalone: true,
  imports: [ParseNumberPipe],
  template: `
    <div>{{ value | parseNumber }}</div>
  `,
})
export class ExampleComponent {
  value: any = '123';
}
```

### Chaining Pipes

```html
{{ value | pipe1:arg1 | pipe2:arg2 | pipe3 }}
```

---

## Common Use Cases

### Use Case 1: Formatting Numbers

```typescript
@Pipe({
  name: 'formatNumber',
  standalone: true,
})
export class FormatNumberPipe implements PipeTransform {
  transform(value: number, decimals: number = 2): string {
    return value?.toFixed(decimals) ?? '0.00';
  }
}
```

### Use Case 2: Truncate Text

```typescript
@Pipe({
  name: 'truncate',
  standalone: true,
})
export class TruncatePipe implements PipeTransform {
  transform(value: string, length: number = 50): string {
    if (!value) return '';
    return value.length > length 
      ? `${value.substring(0, length)}...` 
      : value;
  }
}
```

### Use Case 3: Format Date Range

```typescript
@Pipe({
  name: 'dateRange',
  standalone: true,
})
export class DateRangePipe implements PipeTransform {
  transform(start: string, end: string): string {
    return `${this.formatDate(start)} - ${this.formatDate(end)}`;
  }

  private formatDate(date: string): string {
    return new Date(date).toLocaleDateString();
  }
}
```

**Usage**: `{{ startDate | dateRange:endDate }}`

---

## Troubleshooting

### Issue: Pipe not found

**Solution**: Ensure pipe is imported in component's `imports` array.

### Issue: Pipe not updating

**Solution**: Check if pipe is pure and inputs are changing. For arrays/objects, ensure reference changes.

### Issue: Performance problems

**Solution**: Avoid impure pipes, use computed signals for complex transformations.

### Issue: Null reference errors

**Solution**: Add null checks in pipe transform method.

---

**End of Pipes Patterns Guide**

