# Signals & Signal Store Patterns Guide

## Overview

This project uses Angular Signals and NgRx Signal Stores as part of a **hybrid state management approach**. Signals provide fine-grained reactivity, while Signal Stores offer a structured way to manage feature-level state without the complexity of NgRx.

---

## State Management Decision Tree

```
Is the state shared across features?
├─ YES → Use NgRx Store
│   └─ Does it have side effects?
│       ├─ YES → Use Actions + Effects + Reducers
│       └─ NO → Use Actions + Reducers only
│
└─ NO → Is it complex with multiple operations?
    ├─ YES → Use Signal Store
    │   └─ Does it need side effects (API calls)?
    │       ├─ YES → Use rxMethod with tapResponse
    │       └─ NO → Use withMethods with patchState
    │
    └─ NO → Use Component Signals
        └─ Truly local component state
```

---

## When to Use Signals vs Signal Store vs NgRx

### Component Signals

**Use for**:
- ✅ Form values (reactive forms preferred, but signals for simple cases)
- ✅ UI toggles (modals, dropdowns, sidebars)
- ✅ Temporary user input
- ✅ Component-specific flags
- ✅ Local computed values
- ✅ Input/output signal conversions

**When NOT to Use**:
- ✖ State shared across components
- ✖ State that needs to persist
- ✖ Complex state with multiple operations

### Signal Store

**Use for**:
- ✅ Feature-level state (not shared across features)
- ✅ UI state that needs reactivity
- ✅ State with simple side effects (API calls)
- ✅ State that doesn't need time-travel debugging
- ✅ Local feature state with multiple operations
- ✅ State that benefits from computed signals

**When NOT to Use**:
- ✖ Shared state across features (use NgRx)
- ✖ State with complex side effects (use NgRx Effects)
- ✖ Reference data (use NgRx)
- ✖ Truly local component state (use component signals)

### NgRx Store

**Use for**:
- ✅ Shared state across multiple features
- ✅ Complex state with multiple operations
- ✅ State requiring complex side effects
- ✅ Reference data (dropdowns, enums, lookup tables)
- ✅ State that needs time-travel debugging

---

## Component Signals Best Practices

### ✅ DO

1. **Use `signal()` for mutable state**
```typescript
readonly selectedId = signal<number | null>(null);
readonly isOpen = signal(false);
readonly searchTerm = signal('');
```

2. **Use `computed()` for derived state**
```typescript
readonly filteredItems = computed(() =>
  this.items().filter(item => 
    item.name.toLowerCase().includes(this.searchTerm().toLowerCase())
  )
);

readonly hasResults = computed(() => this.filteredItems().length > 0);
```

3. **Use `effect()` sparingly** - Only for side effects
```typescript
effect(() => {
  if (this.selectedId()) {
    this.loadDetails(this.selectedId()!);
  }
});
```

4. **Convert observables to signals** when needed in templates
```typescript
readonly customers = toSignal(this.customerService.getCustomers(), {
  initialValue: []
});
```

5. **Use `readonly` for signal declarations**
```typescript
readonly customerId = signal(0);  // ✅ DO
customerId = signal(0);            // ✖ AVOID
```

6. **Access signals with `()` in templates**
```typescript
// Template
@if (isOpen()) {
  <div>Content</div>
}

@for (item of filteredItems(); track item.id) {
  <div>{{ item.name }}</div>
}
```

### ✖ AVOID

1. **Don't mutate signals directly** - Use `set()` or `update()`
```typescript
// ✖ AVOID
this.selectedId = 5;  // Wrong!

// ✅ DO
this.selectedId.set(5);
this.selectedId.update(id => id + 1);
```

2. **Don't create signals in computed functions** - Computed should be pure
```typescript
// ✖ AVOID
readonly computed = computed(() => {
  const newSignal = signal(0);  // Don't create signals here
  return newSignal();
});

// ✅ DO
readonly computed = computed(() => {
  return this.items().length;
});
```

3. **Don't use signals for form state** - Use reactive forms
```typescript
// ✖ AVOID
readonly formValue = signal({ name: '', email: '' });

// ✅ DO
form = this.fb.group({
  name: [''],
  email: ['']
});
```

4. **Don't subscribe to signals** - They're already reactive
```typescript
// ✖ AVOID
this.selectedId.subscribe(id => { ... });  // Wrong!

// ✅ DO
effect(() => {
  const id = this.selectedId();
  // Use id here
});
```

5. **Don't store observables in signals** - Convert them
```typescript
// ✖ AVOID
readonly customers$ = signal(this.service.getCustomers());

// ✅ DO
readonly customers = toSignal(this.service.getCustomers(), {
  initialValue: []
});
```

---

## Signal Store Patterns

### Basic Signal Store Structure

```typescript
import { inject } from '@angular/core';
import { patchState, signalStore, withMethods, withState } from '@ngrx/signals';

interface MyState {
  data: string[];
  loading: boolean;
  error: string | null;
}

const initialState: MyState = {
  data: [],
  loading: false,
  error: null,
};

export const MyStore = signalStore(
  { providedIn: 'root' },  // Optional: root-level provider
  withState(initialState),
  withMethods((store) => ({
    setData: (data: string[]) => patchState(store, { data }),
    setLoading: (loading: boolean) => patchState(store, { loading }),
    reset: () => patchState(store, initialState),
  }))
);
```

### Signal Store with API Calls (rxMethod)

```typescript
import { inject } from '@angular/core';
import { tapResponse } from '@ngrx/operators';
import { patchState, signalStore, withMethods, withState } from '@ngrx/signals';
import { rxMethod } from '@ngrx/signals/rxjs-interop';
import { pipe, switchMap, tap } from 'rxjs';
import { MyService } from './my.service';
import { ApiState, initializeApiState, setErrorApiState, setLoadingApiState, setSuccessApiState } from '../app.utils';

interface MyState {
  items: ApiState<Item[]>;
}

const initialState: MyState = {
  items: initializeApiState<Item[]>(),
};

export const MyStore = signalStore(
  { providedIn: 'root' },
  withState(initialState),
  withMethods((store, service = inject(MyService)) => ({
    loadItems: rxMethod<void>(
      pipe(
        tap(() =>
          patchState(store, {
            items: setLoadingApiState(store.items()),
          })
        ),
        switchMap(() =>
          service.getItems().pipe(
            tapResponse({
              next: (data) =>
                patchState(store, {
                  items: setSuccessApiState(store.items(), data),
                }),
              error: ({ error }) =>
                patchState(store, {
                  items: setErrorApiState(store.items(), error),
                }),
            })
          )
        )
      )
    ),
  }))
);
```

### Signal Store with Computed Signals

```typescript
import { computed } from '@angular/core';
import { signalStore, withComputed, withMethods, withState } from '@ngrx/signals';

export const MyStore = signalStore(
  withState(initialState),
  withMethods((store) => ({
    // Methods
  })),
  withComputed((store) => ({
    // Computed signals
    itemCount: computed(() => store.items().length),
    hasItems: computed(() => store.items().length > 0),
    filteredItems: computed(() =>
      store.items().filter(item => item.isActive)
    ),
  }))
);
```

### Signal Store with Hooks (onInit, onDestroy)

```typescript
import { effect, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { ActivatedRoute } from '@angular/router';
import { signalStore, withHooks, withMethods, withState } from '@ngrx/signals';

export const MyStore = signalStore(
  withState(initialState),
  withMethods((store) => ({
    // Methods
  })),
  withHooks({
    onInit: (store) => {
      const route = inject(ActivatedRoute);
      
      // Sync with route params
      const queryParamsSignal = toSignal(route.queryParams, {
        initialValue: {} as Params,
      });

      effect(() => {
        const params = queryParamsSignal();
        if (params['filter']) {
          patchState(store, { filter: params['filter'] });
        }
      });
    },
    onDestroy: (store) => {
      // Cleanup logic
      console.log('Store destroyed');
    },
  })
);
```

### Signal Store with Logging

```typescript
import { withSignalStoreLogging } from '../signal-store.logging';

export const MyStore = signalStore(
  withState(initialState),
  withMethods((store, service = inject(MyService)) => {
    const methods = {
      loadItems: rxMethod<void>(/* ... */),
      setFilter: (filter: string) => patchState(store, { filter }),
    };

    // Wrap methods with logging (development only)
    return withSignalStoreLogging(
      store,
      'MyStore',
      methods
    )! as typeof methods;
  })
);
```

---

## Signal Store File Structure

### Standard Structure

```
store/
└── <feature-name>/
    └── <feature-name>.store.ts     # Signal Store
```

### Complex Feature Structure

```
store/
└── <feature-name>/
    ├── <feature-name>.store.ts     # Main Signal Store
    └── <sub-feature>/
        └── <sub-feature>.store.ts  # Sub-feature Signal Store
```

---

## Signal Store Patterns

### Pattern 1: Simple UI State Store

```typescript
import { patchState, signalStore, withMethods, withState } from '@ngrx/signals';

interface FilterState {
  searchTerm: string;
  selectedCategory: string | null;
  sortBy: 'name' | 'date';
}

const initialState: FilterState = {
  searchTerm: '',
  selectedCategory: null,
  sortBy: 'name',
};

export const FilterStore = signalStore(
  { providedIn: 'root' },
  withState(initialState),
  withMethods((store) => ({
    setSearchTerm: (term: string) =>
      patchState(store, { searchTerm: term }),
    setCategory: (category: string | null) =>
      patchState(store, { selectedCategory: category }),
    setSortBy: (sortBy: 'name' | 'date') =>
      patchState(store, { sortBy }),
    reset: () => patchState(store, initialState),
  }))
);
```

### Pattern 2: API Data Store with Loading States

```typescript
import { inject } from '@angular/core';
import { tapResponse } from '@ngrx/operators';
import { patchState, signalStore, withComputed, withMethods, withState } from '@ngrx/signals';
import { rxMethod } from '@ngrx/signals/rxjs-interop';
import { pipe, switchMap, tap } from 'rxjs';
import { computed } from '@angular/core';
import { MyService } from './my.service';
import { ApiState, initializeApiState, setErrorApiState, setLoadingApiState, setSuccessApiState } from '../app.utils';

interface MyState {
  items: ApiState<Item[]>;
  selectedId: number | null;
}

const initialState: MyState = {
  items: initializeApiState<Item[]>(),
  selectedId: null,
};

export const MyStore = signalStore(
  { providedIn: 'root' },
  withState(initialState),
  withMethods((store, service = inject(MyService)) => ({
    loadItems: rxMethod<void>(
      pipe(
        tap(() =>
          patchState(store, {
            items: setLoadingApiState(store.items()),
          })
        ),
        switchMap(() =>
          service.getItems().pipe(
            tapResponse({
              next: (data) =>
                patchState(store, {
                  items: setSuccessApiState(store.items(), data),
                }),
              error: ({ error }) =>
                patchState(store, {
                  items: setErrorApiState(store.items(), error),
                }),
            })
          )
        )
      )
    ),

    selectItem: (id: number) =>
      patchState(store, { selectedId: id }),

    clearSelection: () =>
      patchState(store, { selectedId: null }),
  })),
  withComputed((store) => ({
    selectedItem: computed(() =>
      store.items.data()?.find(item => item.id === store.selectedId()) ?? null
    ),
    isLoading: computed(() => store.items.isLoading()),
    hasError: computed(() => store.items.error() !== null),
  }))
);
```

### Pattern 3: Store with Route Synchronization

```typescript
import { effect, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { ActivatedRoute, Params } from '@angular/router';
import { patchState, signalStore, withHooks, withMethods, withState } from '@ngrx/signals';

interface FilterState {
  startDate: string;
  endDate: string;
}

const initialState: FilterState = {
  startDate: '',
  endDate: '',
};

export const FilterStore = signalStore(
  withState(initialState),
  withMethods((store) => ({
    setDateRange: (start: string, end: string) =>
      patchState(store, { startDate: start, endDate: end }),
    reset: () => patchState(store, initialState),
  })),
  withHooks({
    onInit: (store) => {
      const route = inject(ActivatedRoute);

      const queryParamsSignal = toSignal(route.queryParams, {
        initialValue: {} as Params,
      });

      // Sync store with route params
      effect(() => {
        const params = queryParamsSignal();
        const startDate = params['filterStartDate'];
        const endDate = params['filterEndDate'];

        if (startDate) patchState(store, { startDate });
        if (endDate) patchState(store, { endDate });
      });
    },
  })
);
```

### Pattern 4: Store with Multiple API Operations

```typescript
interface CustomerState {
  customer: ApiState<Customer>;
  customerList: ApiState<CustomerList>;
  customerTag: ApiState<CustomerTag>;
  vesselPeriod: {
    create: ApiState<CustomerVesselPeriod>;
    update: ApiState<CustomerVesselPeriod>;
    delete: ApiState<{ id: number }>;
  };
}

export const CustomerStore = signalStore(
  { providedIn: 'root' },
  withState(initialState),
  withMethods((store, service = inject(CustomersService)) => ({
    // Load operations
    loadCustomerById: rxMethod<{ id: number }>(
      pipe(
        tap(() =>
          patchState(store, {
            customer: setLoadingApiState(store.customer()),
          })
        ),
        switchMap(({ id }) =>
          service.getCustomer(id).pipe(
            tapResponse({
              next: (customer) =>
                patchState(store, {
                  customer: setSuccessApiState(store.customer(), customer),
                }),
              error: ({ error }) =>
                patchState(store, {
                  customer: setErrorApiState(store.customer(), error),
                }),
            })
          )
        )
      )
    ),

    // Create operations
    addCustomer: rxMethod<{ description: string }>(
      pipe(
        tap(() =>
          patchState(store, {
            customer: setLoadingApiState(store.customer()),
          })
        ),
        switchMap(({ description }) =>
          service.addCustomer(description).pipe(
            tapResponse({
              next: (customer) =>
                patchState(store, {
                  customer: setSuccessApiState(store.customer(), customer),
                }),
              error: ({ error }) =>
                patchState(store, {
                  customer: setErrorApiState(store.customer(), error),
                }),
            })
          )
        )
      )
    ),

    // Update operations
    updateCustomer: rxMethod<{
      id: number;
      customerItem: Partial<Customer>;
      onSuccess?: () => void;
    }>(
      pipe(
        tap(() =>
          patchState(store, {
            customer: setLoadingApiState(store.customer()),
          })
        ),
        switchMap(({ id, customerItem, onSuccess = () => {} }) =>
          service.updateCustomer(id, customerItem).pipe(
            tapResponse({
              next: (customer) => {
                patchState(store, {
                  customer: setSuccessApiState(store.customer(), customer),
                });
                onSuccess();
              },
              error: ({ error }) =>
                patchState(store, {
                  customer: setErrorApiState(store.customer(), error),
                }),
            })
          )
        )
      )
    ),

    // Reset operations
    resetCustomerState: () =>
      patchState(store, { customer: initialState.customer }),
  })),
  withComputed((store) => ({
    customerData: computed(() => store.customer.data()),
    isLoading: computed(() => store.customer.isLoading()),
    hasError: computed(() => store.customer.error() !== null),
  }))
);
```

---

## Signal Store Best Practices

### ✅ DO

1. **Use `ApiState` pattern for API data**
```typescript
interface MyState {
  items: ApiState<Item[]>;
}

const initialState: MyState = {
  items: initializeApiState<Item[]>(),
};
```

2. **Use `rxMethod` for async operations**
```typescript
loadItems: rxMethod<void>(
  pipe(
    tap(() => patchState(store, { loading: true })),
    switchMap(() => service.getItems().pipe(
      tapResponse({
        next: (data) => patchState(store, { data }),
        error: ({ error }) => patchState(store, { error }),
        finalize: () => patchState(store, { loading: false }),
      })
    ))
  )
)
```

3. **Use `tapResponse` for error handling**
```typescript
tapResponse({
  next: (data) => patchState(store, { data }),
  error: ({ error }) => {
    console.error('Error:', error);
    patchState(store, { error: error.message });
  },
  finalize: () => patchState(store, { loading: false }),
})
```

4. **Use `withComputed` for derived state**
```typescript
withComputed((store) => ({
  itemCount: computed(() => store.items().length),
  hasItems: computed(() => store.items().length > 0),
}))
```

5. **Use `patchState` for state updates** - Always immutable
```typescript
patchState(store, { 
  ...store.items(),
  data: newData 
});
```

6. **Provide stores at appropriate scope**
```typescript
// Root-level (singleton)
signalStore({ providedIn: 'root' }, ...)

// Component-level (instance per component)
signalStore(...)  // No providedIn
```

7. **Use `withHooks` for initialization and cleanup**
```typescript
withHooks({
  onInit: (store) => {
    // Initialize from route params, localStorage, etc.
  },
  onDestroy: (store) => {
    // Cleanup
  },
})
```

8. **Use logging in development**
```typescript
return withSignalStoreLogging(store, 'MyStore', methods);
```

### ✖ AVOID

1. **Don't mutate state directly** - Always use `patchState`
```typescript
// ✖ AVOID
store.items().data.push(newItem);  // Mutation!

// ✅ DO
patchState(store, {
  items: {
    ...store.items(),
    data: [...store.items().data, newItem],
  },
});
```

2. **Don't create signals inside methods** - Use `patchState` instead
```typescript
// ✖ AVOID
setData: (data: Item[]) => {
  const newSignal = signal(data);  // Wrong!
  patchState(store, { data: newSignal() });
}

// ✅ DO
setData: (data: Item[]) => patchState(store, { data })
```

3. **Don't use Signal Store for shared state** - Use NgRx
```typescript
// ✖ AVOID: Shared across features
export const SharedDataStore = signalStore(...);

// ✅ DO: Use NgRx for shared state
```

4. **Don't skip error handling** - Always handle errors
```typescript
// ✖ AVOID
switchMap(() => service.getItems())  // No error handling

// ✅ DO
switchMap(() =>
  service.getItems().pipe(
    tapResponse({
      next: (data) => patchState(store, { data }),
      error: ({ error }) => patchState(store, { error }),
    })
  )
)
```

5. **Don't store observables in Signal Store** - Convert to signals
```typescript
// ✖ AVOID
interface State {
  items$: Observable<Item[]>;  // Wrong!
}

// ✅ DO
interface State {
  items: ApiState<Item[]>;
}
```

6. **Don't use Signal Store for form state** - Use reactive forms
```typescript
// ✖ AVOID
interface State {
  formValue: { name: string; email: string };
}

// ✅ DO: Use reactive forms in components
form = this.fb.group({
  name: [''],
  email: [''],
});
```

---

## Component Signal Patterns

### Pattern 1: Local Component State

```typescript
import { Component, signal, computed } from '@angular/core';

@Component({
  selector: 'vsp-example',
  template: `
    <input [value]="searchTerm()" (input)="onSearch($event)" />
    @if (isLoading()) {
      <div>Loading...</div>
    }
    @for (item of filteredItems(); track item.id) {
      <div>{{ item.name }}</div>
    }
  `,
})
export class ExampleComponent {
  readonly searchTerm = signal('');
  readonly isLoading = signal(false);
  readonly items = signal<Item[]>([]);

  readonly filteredItems = computed(() =>
    this.items().filter(item =>
      item.name.toLowerCase().includes(this.searchTerm().toLowerCase())
    )
  );

  readonly hasResults = computed(() => this.filteredItems().length > 0);

  onSearch(event: Event): void {
    const value = (event.target as HTMLInputElement).value;
    this.searchTerm.set(value);
  }
}
```

### Pattern 2: Converting Observables to Signals

```typescript
import { Component, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { MyService } from './my.service';

@Component({
  selector: 'vsp-example',
  template: `
    @for (item of items(); track item.id) {
      <div>{{ item.name }}</div>
    }
  `,
})
export class ExampleComponent {
  private readonly service = inject(MyService);

  readonly items = toSignal(this.service.getItems(), {
    initialValue: [],
  });
}
```

### Pattern 3: Computed Signals from Multiple Sources

```typescript
import { Component, computed, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { Store } from '@ngrx/store';
import { selectCustomers } from '../store/customers.selectors';
import { MyService } from './my.service';

@Component({
  selector: 'vsp-example',
})
export class ExampleComponent {
  private readonly store = inject(Store);
  private readonly service = inject(MyService);

  readonly customers = this.store.selectSignal(selectCustomers);
  readonly localItems = toSignal(this.service.getItems(), {
    initialValue: [],
  });

  readonly allItems = computed(() => [
    ...this.customers(),
    ...this.localItems(),
  ]);

  readonly totalCount = computed(() => this.allItems().length);
}
```

### Pattern 4: Effects for Side Effects

```typescript
import { Component, effect, signal } from '@angular/core';

@Component({
  selector: 'vsp-example',
})
export class ExampleComponent {
  readonly selectedId = signal<number | null>(null);

  constructor() {
    // Effect runs when selectedId changes
    effect(() => {
      const id = this.selectedId();
      if (id !== null) {
        this.loadDetails(id);
      }
    });
  }

  private loadDetails(id: number): void {
    // Load details for selected item
  }
}
```

---

## Signal Store Integration Patterns

### Pattern 1: Using Signal Store in Components

```typescript
import { Component, inject } from '@angular/core';
import { MyStore } from '../store/my.store';

@Component({
  selector: 'vsp-example',
  template: `
    @if (store.isLoading()) {
      <div>Loading...</div>
    }
    @if (store.hasError()) {
      <div>Error: {{ store.error() }}</div>
    }
    @for (item of store.items(); track item.id) {
      <div>{{ item.name }}</div>
    }
  `,
})
export class ExampleComponent {
  readonly store = inject(MyStore);

  ngOnInit(): void {
    this.store.loadItems();
  }
}
```

### Pattern 2: Component with Multiple Stores

```typescript
import { Component, inject } from '@angular/core';
import { CustomerStore } from '../store/customer/customer.store';
import { FilterStore } from '../store/filter.store';

@Component({
  selector: 'vsp-example',
})
export class ExampleComponent {
  readonly customerStore = inject(CustomerStore);
  readonly filterStore = inject(FilterStore);

  ngOnInit(): void {
    this.customerStore.loadCustomerList({
      searchTerm: this.filterStore.searchTerm(),
    });
  }
}
```

### Pattern 3: Store with Component-Level Provider

```typescript
import { Component } from '@angular/core';
import { FilterStore } from '../store/filter.store';

@Component({
  selector: 'vsp-example',
  providers: [FilterStore],  // Instance per component
})
export class ExampleComponent {
  readonly filterStore = inject(FilterStore);
}
```

---

## Computed Signals Best Practices

### ✅ DO

1. **Use computed for derived state**
```typescript
readonly filteredItems = computed(() =>
  this.items().filter(item => item.isActive)
);

readonly totalCount = computed(() => this.items().length);
```

2. **Keep computed functions pure** - No side effects
```typescript
readonly fullName = computed(() =>
  `${this.firstName()} ${this.lastName()}`
);
```

3. **Use computed for expensive calculations** - Memoized automatically
```typescript
readonly sortedItems = computed(() =>
  [...this.items()].sort((a, b) => a.name.localeCompare(b.name))
);
```

4. **Chain computed signals** - They're reactive
```typescript
readonly activeItems = computed(() =>
  this.items().filter(item => item.isActive)
);

readonly activeCount = computed(() => this.activeItems().length);
```

### ✖ AVOID

1. **Don't perform side effects in computed** - Use `effect()` instead
```typescript
// ✖ AVOID
readonly computed = computed(() => {
  this.loadData();  // Side effect!
  return this.items().length;
});

// ✅ DO
readonly count = computed(() => this.items().length);

effect(() => {
  if (this.count() > 0) {
    this.loadData();
  }
});
```

2. **Don't mutate data in computed** - Keep it pure
```typescript
// ✖ AVOID
readonly sorted = computed(() => {
  this.items().sort();  // Mutation!
  return this.items();
});

// ✅ DO
readonly sorted = computed(() =>
  [...this.items()].sort()
);
```

---

## Effects Best Practices

### ✅ DO

1. **Use effects for side effects only**
```typescript
effect(() => {
  const id = this.selectedId();
  if (id) {
    this.loadDetails(id);
  }
});
```

2. **Clean up effects** - Use `DestroyRef` or `onDestroy`
```typescript
constructor() {
  const destroyRef = inject(DestroyRef);
  
  const effectRef = effect(() => {
    // Side effect
  });
  
  destroyRef.onDestroy(() => {
    effectRef.destroy();
  });
}
```

3. **Use effects in Signal Store hooks**
```typescript
withHooks({
  onInit: (store) => {
    effect(() => {
      const filter = store.filter();
      // Sync with route, localStorage, etc.
    });
  },
})
```

### ✖ AVOID

1. **Don't use effects for derived state** - Use `computed()` instead
```typescript
// ✖ AVOID
effect(() => {
  this.filteredItems = this.items().filter(...);  // Use computed!
});

// ✅ DO
readonly filteredItems = computed(() =>
  this.items().filter(...)
);
```

2. **Don't create infinite loops** - Be careful with dependencies
```typescript
// ✖ AVOID: Infinite loop
effect(() => {
  this.count.set(this.count() + 1);  // Triggers itself!
});
```

---

## RxJS Integration Patterns

### Converting Observables to Signals

```typescript
import { toSignal } from '@angular/core/rxjs-interop';

// With initial value
readonly items = toSignal(this.service.getItems(), {
  initialValue: [],
});

// Without initial value (returns Signal<T | undefined>)
readonly item = toSignal(this.service.getItem(id));

// With manual subscription
readonly items = toSignal(this.service.getItems().pipe(
  catchError(() => of([]))
));
```

### Using Signals with RxJS Operators

```typescript
import { toObservable } from '@angular/core/rxjs-interop';
import { debounceTime, distinctUntilChanged } from 'rxjs/operators';

readonly searchTerm = signal('');

// Convert signal to observable for RxJS operators
readonly searchTerm$ = toObservable(this.searchTerm).pipe(
  debounceTime(300),
  distinctUntilChanged()
);

// Use in component
ngOnInit(): void {
  this.searchTerm$.subscribe(term => {
    this.performSearch(term);
  });
}
```

### Signal Store with RxJS Streams

```typescript
// In Signal Store
loadItems: rxMethod<string>(
  pipe(
    debounceTime(300),
    distinctUntilChanged(),
    switchMap((searchTerm) =>
      service.getItems(searchTerm).pipe(
        tapResponse({
          next: (data) => patchState(store, { data }),
          error: ({ error }) => patchState(store, { error }),
        })
      )
    )
  )
)
```

---

## Signal Store Logging Pattern

### Implementation

```typescript
import { effect, isDevMode, isSignal } from '@angular/core';

export function withSignalStoreLogging<T extends object>(
  store: T,
  storeName: string,
  methods?: Record<string, (...args: any[]) => any>,
): Record<string, (...args: any[]) => any> | void {
  if (!isDevMode()) return methods ?? {};

  // Watch signals
  for (const key in store) {
    const signal = store[key];
    if (!isSignal(signal)) continue;

    let previousValue: unknown;

    effect(() => {
      const currentValue = signal();
      const isFirstRun = previousValue === undefined;
      const hasChanged = previousValue !== currentValue;

      console.groupCollapsed(
        `%c🛰️ ${storeName} → %c${key}%c evaluated`,
        'color: gray;',
        'color: dodgerblue; font-weight: bold;',
        'color: gray;',
      );

      if (isFirstRun) {
        console.log(`%c   ↪ initial:`, 'color: gray;', currentValue);
      } else if (hasChanged) {
        console.log(`%c   ↪ from:`, 'color: orange;', previousValue);
        console.log(`%c   ↪ to:`, 'color: green;', currentValue);
      } else {
        console.log(`%c   ↪ unchanged:`, 'color: lightgray;', currentValue);
      }

      console.groupEnd();
      previousValue = currentValue;
    });
  }

  // Wrap method calls
  if (methods) {
    const wrapped: Record<string, (...args: any[]) => any> = {};
    for (const key in methods) {
      const fn = methods[key];
      wrapped[key] = (...args: any[]) => {
        console.groupCollapsed(
          `%c⚙️ ${storeName} → %c${key}()%c called`,
          'color: gray;',
          'color: deepskyblue; font-weight: bold;',
          'color: gray;',
        );
        console.log(`%c   ↪ args:`, 'color: violet;', args);
        console.groupEnd();
        return fn(...args);
      };
    }
    return wrapped;
  }
}
```

### Usage

```typescript
export const MyStore = signalStore(
  withState(initialState),
  withMethods((store, service = inject(MyService)) => {
    const methods = {
      loadItems: rxMethod<void>(/* ... */),
      setFilter: (filter: string) => patchState(store, { filter }),
    };

    return withSignalStoreLogging(store, 'MyStore', methods)! as typeof methods;
  })
);
```

---

## Common Patterns

### Pattern 1: Filter Store

```typescript
interface FilterState {
  searchTerm: string;
  category: string | null;
  sortBy: 'name' | 'date';
}

export const FilterStore = signalStore(
  { providedIn: 'root' },
  withState<FilterState>({
    searchTerm: '',
    category: null,
    sortBy: 'name',
  }),
  withMethods((store) => ({
    setSearchTerm: (term: string) =>
      patchState(store, { searchTerm: term }),
    setCategory: (category: string | null) =>
      patchState(store, { category }),
    setSortBy: (sortBy: 'name' | 'date') =>
      patchState(store, { sortBy }),
    reset: () => patchState(store, {
      searchTerm: '',
      category: null,
      sortBy: 'name',
    }),
  }))
);
```

### Pattern 2: Selection Store

```typescript
interface SelectionState {
  selectedIds: Set<number>;
  isAllSelected: boolean;
}

export const SelectionStore = signalStore(
  { providedIn: 'root' },
  withState<SelectionState>({
    selectedIds: new Set<number>(),
    isAllSelected: false,
  }),
  withMethods((store) => ({
    toggleSelection: (id: number) => {
      const current = new Set(store.selectedIds());
      if (current.has(id)) {
        current.delete(id);
      } else {
        current.add(id);
      }
      patchState(store, {
        selectedIds: current,
        isAllSelected: false,
      });
    },
    selectAll: (ids: number[]) => {
      patchState(store, {
        selectedIds: new Set(ids),
        isAllSelected: true,
      });
    },
    clearSelection: () => {
      patchState(store, {
        selectedIds: new Set(),
        isAllSelected: false,
      });
    },
  })),
  withComputed((store) => ({
    selectedCount: computed(() => store.selectedIds().size),
    hasSelection: computed(() => store.selectedIds().size > 0),
  }))
);
```

### Pattern 3: Pagination Store

```typescript
interface PaginationState {
  pageNumber: number;
  pageSize: number;
  totalItems: number;
}

export const PaginationStore = signalStore(
  { providedIn: 'root' },
  withState<PaginationState>({
    pageNumber: 1,
    pageSize: 10,
    totalItems: 0,
  }),
  withMethods((store) => ({
    setPage: (pageNumber: number) =>
      patchState(store, { pageNumber }),
    setPageSize: (pageSize: number) =>
      patchState(store, { pageSize, pageNumber: 1 }),
    setTotalItems: (totalItems: number) =>
      patchState(store, { totalItems }),
    nextPage: () =>
      patchState(store, { pageNumber: store.pageNumber() + 1 }),
    previousPage: () =>
      patchState(store, { pageNumber: Math.max(1, store.pageNumber() - 1) }),
    reset: () => patchState(store, {
      pageNumber: 1,
      pageSize: 10,
      totalItems: 0,
    }),
  })),
  withComputed((store) => ({
    totalPages: computed(() =>
      Math.ceil(store.totalItems() / store.pageSize())
    ),
    hasNextPage: computed(() =>
      store.pageNumber() < Math.ceil(store.totalItems() / store.pageSize())
    ),
    hasPreviousPage: computed(() => store.pageNumber() > 1),
  }))
);
```

---

## Performance Considerations

### ✅ DO

1. **Use computed for expensive calculations** - Automatically memoized
2. **Use `trackBy` in `@for` loops** - Even with signals
3. **Use `OnPush` change detection** - Works perfectly with signals
4. **Lazy load Signal Stores** - Provide at component level when needed

### ✖ AVOID

1. **Don't create signals in loops** - Create once, update many times
2. **Don't create unnecessary computed signals** - Only for derived state
3. **Don't use effects for derived state** - Use computed instead

---

## Testing Signal Stores

### Testing Signal Store

```typescript
import { TestBed } from '@angular/core/testing';
import { MyStore } from './my.store';

describe('MyStore', () => {
  let store: InstanceType<typeof MyStore>;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [MyStore],
    });
    store = TestBed.inject(MyStore);
  });

  it('should initialize with default state', () => {
    expect(store.items()).toEqual([]);
    expect(store.isLoading()).toBe(false);
  });

  it('should load items', () => {
    store.loadItems();
    // Wait for async operation
    // Assert state changes
  });

  it('should update filter', () => {
    store.setFilter('test');
    expect(store.filter()).toBe('test');
  });
});
```

---

## Troubleshooting

### Issue: Signal not updating

**Solution**: Ensure using `patchState` or `set()`/`update()` methods, check that signal is accessed with `()`.

### Issue: Computed not recalculating

**Solution**: Ensure computed depends on signals (accessed with `()`), check that source signals are updating.

### Issue: Effect running too often

**Solution**: Check effect dependencies, use `computed()` for derived state instead of `effect()`.

### Issue: Signal Store not reactive

**Solution**: Ensure using `patchState` to update state, check that signals are accessed with `()` in templates.

### Issue: Memory leak with effects

**Solution**: Clean up effects using `DestroyRef` or `onDestroy` hook in Signal Store.

---

## Migration Guide: Observable to Signal

### Before (Observable)

```typescript
export class MyComponent {
  items$ = this.service.getItems();
  isLoading$ = this.service.isLoading$;

  constructor() {
    this.items$.subscribe(items => {
      this.processItems(items);
    });
  }
}
```

### After (Signal)

```typescript
export class MyComponent {
  readonly items = toSignal(this.service.getItems(), {
    initialValue: [],
  });

  readonly isLoading = toSignal(this.service.isLoading$, {
    initialValue: false,
  });

  constructor() {
    effect(() => {
      const items = this.items();
      this.processItems(items);
    });
  }
}
```

---

**End of Signals & Signal Store Patterns Guide**

