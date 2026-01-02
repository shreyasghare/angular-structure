# State Management Patterns Guide

## Overview

This project uses a **hybrid state management approach**:
- **NgRx Store**: Complex state with side effects, shared state, reference data
- **Signal Stores**: Simple state, UI state, local feature state
- **Component Signals**: Truly local component state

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
    └─ NO → Use Component Signals
```

---

## NgRx Store Patterns

### When to Use NgRx

- ✅ Shared state across multiple features
- ✅ Complex state with multiple operations
- ✅ State requiring side effects (API calls, logging)
- ✅ Reference data (dropdowns, enums, lookup tables)
- ✅ State that needs time-travel debugging

### When NOT to Use NgRx

- ✖ Simple UI state (use component signals)
- ✖ Form state (use reactive forms)
- ✖ Truly local component state
- ✖ State without side effects (consider Signal Store)

---

## NgRx File Structure

### Standard Structure

```
store/
├── common/                          # Shared/global state
│   └── <entity-name>/
│       ├── <entity-name>.actions.ts
│       ├── <entity-name>.effects.ts
│       ├── <entity-name>.reducer.ts
│       └── <entity-name>.selectors.ts (optional)
│
└── <feature-name>/                  # Feature-specific state
    ├── <feature-name>.actions.ts
    ├── <feature-name>.effects.ts
    ├── <feature-name>.reducer.ts
    └── <feature-name>.selectors.ts
```

---

## NgRx Actions Pattern

### Using Generic Action Factory

**Location**: `src/app/store/utils/generic-action-factory.ts`

**Purpose**: Creates standard CRUD actions automatically.

```typescript
import { createStandardActions } from '../../utils/generic-action-factory';
import { COMMON_ACTION_TYPE_KEY } from '../common.actions';
import { FuelType } from 'src/app/main/models/common.model';

export const vesselFuelTypesActions = createStandardActions<FuelType>({
  moduleName: COMMON_ACTION_TYPE_KEY,
  entityName: 'Vessel Fuel Type',
});
```

### Generated Actions

The factory creates these actions:

```typescript
// Load single
vesselFuelTypesActions.load()
vesselFuelTypesActions.loadSuccess({ data: FuelType })
vesselFuelTypesActions.loadFailure({ error: string })

// Load list
vesselFuelTypesActions.loadList()
vesselFuelTypesActions.loadListSuccess({ data: FuelType[] })
vesselFuelTypesActions.loadListFailure({ error: string })

// Create
vesselFuelTypesActions.create({ data: FuelType })
vesselFuelTypesActions.createSuccess({ data: FuelType })
vesselFuelTypesActions.createFailure({ error: string })

// Update
vesselFuelTypesActions.update({ data: FuelType })
vesselFuelTypesActions.updateSuccess({ data: FuelType })
vesselFuelTypesActions.updateFailure({ error: string })

// Delete
vesselFuelTypesActions.delete({ id: string })
vesselFuelTypesActions.deleteSuccess({ id: string })
vesselFuelTypesActions.deleteFailure({ error: string })
```

### Custom Actions

For actions beyond CRUD, create them manually:

```typescript
import { createAction, props } from '@ngrx/store';

export const vesselFuelTypesActions = {
  ...createStandardActions<FuelType>({
    moduleName: COMMON_ACTION_TYPE_KEY,
    entityName: 'Vessel Fuel Type',
  }),
  
  // Custom actions
  reset: createAction(`[${COMMON_ACTION_TYPE_KEY}] Reset Vessel Fuel Type`),
  setSelected: createAction(
    `[${COMMON_ACTION_TYPE_KEY}] Set Selected Vessel Fuel Type`,
    props<{ id: number }>()
  ),
};
```

---

## NgRx Reducers Pattern

### Using Generic Reducer Factory

**Location**: `src/app/store/utils/generic-reducer-factory.ts`

**Purpose**: Creates standard reducer logic automatically.

```typescript
import { createStandardReducer } from '../../utils/generic-reducer-factory';
import { ApiState, initialApiState } from '../app.utils';
import { vesselFuelTypesActions } from './vessel-fuel-types.actions';

export interface VesselFuelTypesState extends ApiState<FuelType[]> {}

export const initialVesselFuelTypesState: VesselFuelTypesState =
  initialApiState<FuelType[]>([]);

export const vesselFuelTypesReducer = createStandardReducer<FuelType>(
  initialVesselFuelTypesState,
  vesselFuelTypesActions
);
```

### Custom Reducers

For custom reducer logic:

```typescript
import { createReducer, on } from '@ngrx/store';
import { vesselFuelTypesActions } from './vessel-fuel-types.actions';

export const vesselFuelTypesReducer = createReducer(
  initialVesselFuelTypesState,
  on(vesselFuelTypesActions.loadList, (state) => ({
    ...state,
    loading: true,
    error: null,
  })),
  on(vesselFuelTypesActions.loadListSuccess, (state, { data }) => ({
    ...state,
    data,
    loading: false,
    error: null,
  })),
  on(vesselFuelTypesActions.loadListFailure, (state, { error }) => ({
    ...state,
    loading: false,
    error,
  })),
  // Custom reducer
  on(vesselFuelTypesActions.reset, (state) => ({
    ...initialVesselFuelTypesState,
  }))
);
```

### ApiState Pattern

**Location**: `src/app/store/app.utils.ts`

Standard state shape for API data:

```typescript
export interface ApiState<T> {
  data: T;
  loading: boolean;
  error: string | null;
}

export const initialApiState = <T>(initialData: T): ApiState<T> => ({
  data: initialData,
  loading: false,
  error: null,
});
```

---

## NgRx Effects Pattern

### Using BaseEffects

**Location**: `src/app/store/utils/base-effects.ts`

**Purpose**: Provides helper method for creating load effects.

```typescript
import { Injectable } from '@angular/core';
import { BaseEffects } from '../utils/base-effects';
import { Actions, ofType } from '@ngrx/effects';
import { switchMap, map, catchError } from 'rxjs/operators';
import { of } from 'rxjs';
import { vesselFuelTypesActions } from './vessel-fuel-types.actions';
import { VesselFuelTypesService } from './vessel-fuel-types.service';

@Injectable()
export class VesselFuelTypesEffects extends BaseEffects {
  loadVesselFuelTypes$ = this.createLoadEffect({
    actionType: vesselFuelTypesActions.loadList,
    successAction: (data) => vesselFuelTypesActions.loadListSuccess({ data }),
    failureAction: (error) =>
      vesselFuelTypesActions.loadListFailure({ error: error.message }),
    apiCall: () => this.vesselFuelTypesService.getVesselFuelTypes(),
  });
}
```

### Manual Effects

For more complex effects:

```typescript
import { Injectable, inject } from '@angular/core';
import { Actions, createEffect, ofType } from '@ngrx/effects';
import { switchMap, map, catchError, tap } from 'rxjs/operators';
import { of } from 'rxjs';
import { vesselFuelTypesActions } from './vessel-fuel-types.actions';
import { VesselFuelTypesService } from './vessel-fuel-types.service';
import { ToastrMessageService } from 'src/app/shared/services/toastr-message.service';

@Injectable()
export class VesselFuelTypesEffects {
  private readonly actions$ = inject(Actions);
  private readonly service = inject(VesselFuelTypesService);
  private readonly toastr = inject(ToastrMessageService);

  loadVesselFuelTypes$ = createEffect(() =>
    this.actions$.pipe(
      ofType(vesselFuelTypesActions.loadList),
      switchMap(() =>
        this.service.getVesselFuelTypes().pipe(
          map((data) => vesselFuelTypesActions.loadListSuccess({ data })),
          catchError((error) => {
            this.toastr.error('Failed to load vessel fuel types');
            return of(
              vesselFuelTypesActions.loadListFailure({ error: error.message })
            );
          })
        )
      )
    )
  );
}
```

---

## NgRx Selectors Pattern

### Basic Selectors

```typescript
import { createSelector } from '@ngrx/store';
import { AppState } from '../app.state';

export const selectVesselFuelTypesState = (state: AppState) =>
  state.common.vesselFuelTypes;

export const selectVesselFuelTypes = createSelector(
  selectVesselFuelTypesState,
  (state) => state.data
);

export const selectVesselFuelTypesLoading = createSelector(
  selectVesselFuelTypesState,
  (state) => state.loading
);

export const selectVesselFuelTypesError = createSelector(
  selectVesselFuelTypesState,
  (state) => state.error
);
```

### Memoized Selectors

```typescript
export const selectVesselFuelTypeById = (id: number) =>
  createSelector(selectVesselFuelTypes, (fuelTypes) =>
    fuelTypes.find((ft) => ft.id === id)
  );
```

---

## Signal Store Pattern

### When to Use Signal Stores

- ✅ Simple feature state without complex side effects
- ✅ UI state that needs reactivity
- ✅ State that doesn't need time-travel debugging
- ✅ Local feature state

### When NOT to Use Signal Stores

- ✖ Shared state across features (use NgRx)
- ✖ State with complex side effects (use NgRx Effects)
- ✖ Reference data (use NgRx)

---

## Signal Store Structure

### Basic Signal Store

```typescript
import { inject } from '@angular/core';
import { patchState, signalStore, withMethods, withState } from '@ngrx/signals';
import { rxMethod } from '@ngrx/signals/rxjs-interop';
import { pipe, switchMap, tap } from 'rxjs';
import { tapResponse } from '@ngrx/operators';
import { AnalyticsService } from 'src/app/analytics/services/analytics.service';
import { IdDescriptionModel } from 'src/app/main/models/common.model';

interface FoulingGraphTypesState {
  data: IdDescriptionModel[];
  loading: boolean;
  error: string | null;
}

const initialState: FoulingGraphTypesState = {
  data: [],
  loading: false,
  error: null,
};

export const FoulingGraphTypesStore = signalStore(
  withState(initialState),
  withMethods((store, service = inject(AnalyticsService)) => ({
    loadFoulingGraphTypes: rxMethod(
      pipe(
        tap(() => patchState(store, { loading: true, error: null })),
        switchMap(() =>
          service.foulingGraphTypes$.pipe(
            tapResponse({
              next: (data) => patchState(store, { data }),
              error: ({ error }) => {
                console.error('Error loading Fouling Graph Types:', error);
                patchState(store, { error: error.message });
              },
              finalize: () => patchState(store, { loading: false }),
            })
          )
        )
      )
    ),
  }))
);
```

### Using Signal Store in Components

```typescript
import { Component, inject } from '@angular/core';
import { FoulingGraphTypesStore } from 'src/app/store/analytics/fouling-graph-type.store';

@Component({
  selector: 'vsp-analytics',
  template: `
    @if (store.loading()) {
      <div>Loading...</div>
    }
    @for (type of store.data(); track type.id) {
      <div>{{ type.description }}</div>
    }
  `,
})
export class AnalyticsComponent {
  readonly store = inject(FoulingGraphTypesStore);

  ngOnInit(): void {
    this.store.loadFoulingGraphTypes();
  }
}
```

---

## Root State Configuration

### App State Structure

**Location**: `src/app/store/app.state.ts`

```typescript
import { routerReducer, RouterReducerState } from '@ngrx/router-store';
import { ActionReducerMap, combineReducers } from '@ngrx/store';
import { commonReducer, CommonState } from './common/common.reducer';
import { RouterStateUrl } from './router/router.state';

export interface AppState {
  common: CommonState;
  router: RouterReducerState<RouterStateUrl>;
}

export const reducers: ActionReducerMap<AppState> = {
  common: combineReducers(commonReducer),
  router: routerReducer,
};
```

### Common State Structure

**Location**: `src/app/store/common/common.reducer.ts`

```typescript
import { ActionReducerMap } from '@ngrx/store';
import { vesselFuelTypesReducer, VesselFuelTypesState, initialVesselFuelTypesState } from './vessel-fuel-types/vessel-fuel-types.reducer';

export interface CommonState {
  vesselFuelTypes: VesselFuelTypesState;
  // ... other common state slices
}

export const initialState: CommonState = {
  vesselFuelTypes: initialVesselFuelTypesState,
  // ... other initial states
};

export const commonReducer: ActionReducerMap<CommonState> = {
  vesselFuelTypes: vesselFuelTypesReducer,
  // ... other reducers
};
```

---

## State Registration

### Root Level (app.state.ts)

```typescript
export const reducers: ActionReducerMap<AppState> = {
  common: combineReducers(commonReducer),
  router: routerReducer,
};
```

### Feature Level (route providers)

```typescript
import { provideState } from '@ngrx/store';
import { provideEffects } from '@ngrx/effects';

export const ROUTES_PASSAGES_ROUTES: Routes = [
  {
    path: '',
    providers: [
      provideState('routes-passages', routesPassagesReducers),
      provideEffects(routesPassagesEffects),
    ],
    loadComponent: () => import('./layout.component').then(...),
  },
];
```

---

## Best Practices

### ✅ DO

1. **Use generic factories** - For standard CRUD operations
2. **Keep state immutable** - Always return new objects in reducers
3. **Use selectors** - For derived/computed state
4. **Handle errors** - In effects, show user-friendly messages
5. **Use ApiState pattern** - For API data state
6. **Signal Stores for simple state** - When side effects aren't needed
7. **NgRx for shared state** - When state is used across features

### ✖ AVOID

1. **Don't mutate state** - Always return new objects
2. **Don't put business logic in reducers** - Keep reducers pure
3. **Don't subscribe in components** - Use async pipe or toSignal
4. **Don't use NgRx for simple state** - Use Signal Stores or component signals
5. **Don't skip error handling** - Always handle errors in effects
6. **Don't store derived state** - Use selectors instead

---

## Common Patterns

### Pattern 1: Standard CRUD with NgRx

```typescript
// actions.ts
export const customerActions = createStandardActions<Customer>({
  moduleName: 'Customers',
  entityName: 'Customer',
});

// reducer.ts
export const customerReducer = createStandardReducer<Customer>(
  initialCustomerState,
  customerActions
);

// effects.ts
export class CustomerEffects extends BaseEffects {
  loadCustomers$ = this.createLoadEffect({
    actionType: customerActions.loadList,
    successAction: (data) => customerActions.loadListSuccess({ data }),
    failureAction: (error) => customerActions.loadListFailure({ error }),
    apiCall: () => this.customerService.getCustomerList(),
  });
}
```

### Pattern 2: Signal Store for Simple State

```typescript
export const CustomerStore = signalStore(
  withState({ selectedCustomerId: null as number | null }),
  withMethods((store) => ({
    setSelectedCustomer: (id: number) =>
      patchState(store, { selectedCustomerId: id }),
    clearSelection: () => patchState(store, { selectedCustomerId: null }),
  }))
);
```

### Pattern 3: Component with NgRx State

```typescript
export class CustomerListComponent {
  private readonly store = inject(Store);
  
  readonly customers$ = this.store.select(selectCustomers);
  readonly loading$ = this.store.select(selectCustomersLoading);

  ngOnInit(): void {
    this.store.dispatch(customerActions.loadList());
  }
}
```

---

## Troubleshooting

### Issue: State not updating

**Solution**: Ensure reducer returns new object, check that action is dispatched correctly.

### Issue: Effect not running

**Solution**: Ensure effect is registered in `provideEffects`, check action type matches.

### Issue: Selector returning stale data

**Solution**: Ensure selector is memoized with `createSelector`, check state shape matches.

### Issue: Signal Store not reactive

**Solution**: Ensure using `patchState` to update state, check that signals are accessed with `()`.

---

**End of State Management Patterns Guide**

