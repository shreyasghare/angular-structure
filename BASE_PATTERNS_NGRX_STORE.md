# NgRx Store Patterns Guide

## Overview

This project uses NgRx Store for complex state management with side effects, shared state, and reference data. NgRx provides a predictable state container with time-travel debugging capabilities.

---

## When to Use NgRx Store

### ✅ Use NgRx When:

- **Shared state across multiple features** - State used by multiple features
- **Complex state with multiple operations** - CRUD operations, complex transformations
- **State requiring side effects** - API calls, logging, navigation
- **Reference data** - Dropdowns, enums, lookup tables
- **Time-travel debugging** - Need to debug state changes
- **Complex state logic** - Multiple reducers, selectors, effects

### ✖ Don't Use NgRx When:

- **Simple UI state** - Use component signals
- **Form state** - Use reactive forms
- **Truly local component state** - Use component signals
- **State without side effects** - Consider Signal Store
- **Feature-specific simple state** - Use Signal Store

---

## NgRx Architecture

### Core Concepts

```
┌─────────────────────────────────────────┐
│  Component                              │
│  - Dispatches Actions                  │
│  - Subscribes to Selectors             │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│  Actions                                │
│  - Events/Commands                     │
│  - Dispatched by Components            │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│  Effects                                │
│  - Side Effects                        │
│  - API Calls                           │
│  - Navigation                          │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│  Reducers                               │
│  - Pure Functions                      │
│  - State Transformations               │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│  Store                                 │
│  - Single Source of Truth              │
│  - Immutable State                     │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│  Selectors                             │
│  - Derived State                       │
│  - Memoized Queries                    │
└─────────────────────────────────────────┘
```

---

## File Structure

### Standard NgRx Structure

```
store/
├── app.state.ts                    # Root state definition
├── app.utils.ts                    # ApiState utilities
├── common/                         # Shared/global state
│   ├── common.actions.ts          # Common action type keys
│   ├── common.effects.ts          # Combined effects
│   ├── common.reducer.ts         # Combined reducers
│   ├── common.selectors.ts      # Combined selectors
│   └── <entity-name>/            # Entity-specific state
│       ├── <entity-name>.actions.ts
│       ├── <entity-name>.effects.ts
│       ├── <entity-name>.reducer.ts
│       └── <entity-name>.selectors.ts (optional)
│
└── <feature-name>/                # Feature-specific state
    ├── <feature-name>.actions.ts
    ├── <feature-name>.effects.ts
    ├── <feature-name>.reducer.ts
    └── <feature-name>.selectors.ts
```

---

## Actions Patterns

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

The factory creates these standard actions:

```typescript
// Load single entity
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

For actions beyond CRUD, extend the standard actions:

```typescript
import { createAction, props } from '@ngrx/store';
import { createStandardActions } from '../../utils/generic-action-factory';
import { COMMON_ACTION_TYPE_KEY } from '../common.actions';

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
  
  filterByType: createAction(
    `[${COMMON_ACTION_TYPE_KEY}] Filter Vessel Fuel Types`,
    props<{ filterType: string }>()
  ),
};
```

### Action Naming Convention

**Format**: `[Module] Action Entity`

**Examples**:
- `[Common] Load Vessel Fuel Type`
- `[Common] Load Vessel Fuel Type Success`
- `[Common] Load Vessel Fuel Type Failure`
- `[Customers] Create Customer`
- `[Routes Passages] Select Route`

---

## Reducers Patterns

### Using Generic Reducer Factory

**Location**: `src/app/store/utils/generic-reducer-factory.ts`

**Purpose**: Creates standard reducer logic automatically.

```typescript
import { createStandardReducer } from '../../utils/generic-reducer-factory';
import { ApiState, initializeApiState } from '../app.utils';
import { vesselFuelTypesActions } from './vessel-fuel-types.actions';
import { FuelType } from 'src/app/main/models/common.model';

export type VesselFuelTypesState = ApiState<FuelType[]>;

export const initialVesselFuelTypesState: VesselFuelTypesState =
  initializeApiState<FuelType[]>();

export const vesselFuelTypesReducer = createStandardReducer<FuelType>(
  initialVesselFuelTypesState,
  vesselFuelTypesActions,
);
```

### Custom Reducers

For custom reducer logic:

```typescript
import { createReducer, on } from '@ngrx/store';
import { vesselFuelTypesActions } from './vessel-fuel-types.actions';

export const vesselFuelTypesReducer = createReducer(
  initialVesselFuelTypesState,
  
  // Standard actions
  on(vesselFuelTypesActions.loadList, (state) => ({
    ...state,
    isLoading: true,
    error: null,
  })),
  
  on(vesselFuelTypesActions.loadListSuccess, (state, { data }) => ({
    ...state,
    data,
    isLoading: false,
    error: null,
  })),
  
  on(vesselFuelTypesActions.loadListFailure, (state, { error }) => ({
    ...state,
    isLoading: false,
    error,
  })),
  
  // Custom reducer
  on(vesselFuelTypesActions.reset, () => ({
    ...initialVesselFuelTypesState,
  })),
  
  on(vesselFuelTypesActions.setSelected, (state, { id }) => ({
    ...state,
    selectedId: id,
  })),
);
```

### ApiState Pattern

**Location**: `src/app/store/app.utils.ts`

Standard state shape for API data:

```typescript
export interface ApiState<T> {
  data: T | null;
  isLoading: boolean;
  error: string | null;
}

export const initializeApiState = <T>(): ApiState<T> => ({
  data: null,
  isLoading: false,
  error: null,
});

export const setLoadingApiState = <T>(state: ApiState<T>): ApiState<T> => ({
  ...state,
  error: null,
  isLoading: true,
});

export const setSuccessApiState = <T>(
  state: ApiState<T>,
  data: T,
): ApiState<T> => ({
  ...state,
  data,
  error: null,
  isLoading: false,
});

export const setErrorApiState = <T>(
  state: ApiState<T>,
  error: string,
): ApiState<T> => ({
  ...state,
  error,
  isLoading: false,
});
```

---

## Effects Patterns

### Using BaseEffects

**Location**: `src/app/store/utils/base-effects.ts`

**Purpose**: Provides helper method for creating load effects.

```typescript
import { Injectable } from '@angular/core';
import { BaseEffects } from '../utils/base-effects';
import { vesselFuelTypesActions } from './vessel-fuel-types.actions';
import { CommonService } from 'src/app/main/services/common.service';

@Injectable()
export default class VesselFuelTypesEffects extends BaseEffects {
  private readonly commonService = this.injector.get(CommonService);

  loadVesselFuelTypes$ = this.createLoadEffect({
    actionType: vesselFuelTypesActions.loadList,
    successAction: (data) => vesselFuelTypesActions.loadListSuccess({ data }),
    failureAction: (error) =>
      vesselFuelTypesActions.loadListFailure({ error: error.message }),
    apiCall: () => this.commonService.getVesselFuelTypes(),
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
import { Router } from '@angular/router';
import { vesselFuelTypesActions } from './vessel-fuel-types.actions';
import { VesselFuelTypesService } from './vessel-fuel-types.service';
import { ToastrMessageService } from 'src/app/shared/services/toastr-message.service';

@Injectable()
export class VesselFuelTypesEffects {
  private readonly actions$ = inject(Actions);
  private readonly service = inject(VesselFuelTypesService);
  private readonly toastr = inject(ToastrMessageService);
  private readonly router = inject(Router);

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
          }),
        ),
      ),
    ),
  );

  createVesselFuelType$ = createEffect(() =>
    this.actions$.pipe(
      ofType(vesselFuelTypesActions.create),
      switchMap(({ data }) =>
        this.service.createVesselFuelType(data).pipe(
          map((created) => {
            this.toastr.success('Vessel fuel type created');
            this.router.navigate(['/vessel-fuel-types']);
            return vesselFuelTypesActions.createSuccess({ data: created });
          }),
          catchError((error) => {
            this.toastr.error('Failed to create vessel fuel type');
            return of(
              vesselFuelTypesActions.createFailure({ error: error.message })
            );
          }),
        ),
      ),
    ),
  );
}
```

### Effect Patterns

#### Pattern 1: Load Effect

```typescript
loadData$ = createEffect(() =>
  this.actions$.pipe(
    ofType(actions.loadList),
    switchMap(() =>
      this.service.getData().pipe(
        map((data) => actions.loadListSuccess({ data })),
        catchError((error) =>
          of(actions.loadListFailure({ error: error.message }))
        ),
      ),
    ),
  ),
);
```

#### Pattern 2: Create Effect with Navigation

```typescript
createData$ = createEffect(() =>
  this.actions$.pipe(
    ofType(actions.create),
    switchMap(({ data }) =>
      this.service.createData(data).pipe(
        map((created) => {
          this.toastr.success('Created successfully');
          this.router.navigate(['/list']);
          return actions.createSuccess({ data: created });
        }),
        catchError((error) =>
          of(actions.createFailure({ error: error.message }))
        ),
      ),
    ),
  ),
);
```

#### Pattern 3: Update Effect

```typescript
updateData$ = createEffect(() =>
  this.actions$.pipe(
    ofType(actions.update),
    switchMap(({ data }) =>
      this.service.updateData(data).pipe(
        map((updated) => {
          this.toastr.success('Updated successfully');
          return actions.updateSuccess({ data: updated });
        }),
        catchError((error) =>
          of(actions.updateFailure({ error: error.message }))
        ),
      ),
    ),
  ),
);
```

#### Pattern 4: Delete Effect

```typescript
deleteData$ = createEffect(() =>
  this.actions$.pipe(
    ofType(actions.delete),
    switchMap(({ id }) =>
      this.service.deleteData(id).pipe(
        map(() => {
          this.toastr.success('Deleted successfully');
          return actions.deleteSuccess({ id });
        }),
        catchError((error) =>
          of(actions.deleteFailure({ error: error.message }))
        ),
      ),
    ),
  ),
);
```

#### Pattern 5: Effect with Multiple Actions

```typescript
loadAndRefresh$ = createEffect(() =>
  this.actions$.pipe(
    ofType(actions.load),
    switchMap(() =>
      this.service.getData().pipe(
        switchMap((data) => [
          actions.loadSuccess({ data }),
          actions.refreshRelatedData(),
        ]),
        catchError((error) =>
          of(actions.loadFailure({ error: error.message }))
        ),
      ),
    ),
  ),
);
```

---

## Selectors Patterns

### Basic Selectors

```typescript
import { createSelector, createFeatureSelector } from '@ngrx/store';
import { AppState } from '../app.state';
import { CommonState } from './common.reducer';
import { VesselFuelTypesState } from './vessel-fuel-types/vessel-fuel-types.reducer';

// Feature selector
export const selectCommonState = createFeatureSelector<CommonState>('common');

// Entity state selector
export const selectVesselFuelTypesState = createSelector(
  selectCommonState,
  (state: CommonState) => state.vesselFuelTypes,
);

// Data selector
export const selectVesselFuelTypes = createSelector(
  selectVesselFuelTypesState,
  (state: VesselFuelTypesState) => state.data ?? [],
);

// Loading selector
export const selectVesselFuelTypesLoading = createSelector(
  selectVesselFuelTypesState,
  (state: VesselFuelTypesState) => state.isLoading,
);

// Error selector
export const selectVesselFuelTypesError = createSelector(
  selectVesselFuelTypesState,
  (state: VesselFuelTypesState) => state.error,
);
```

### Derived Selectors

```typescript
// Filtered selector
export const selectVesselDualFuelTypes = createSelector(
  selectVesselFuelTypes,
  (fuelTypes) => fuelTypes.filter((fuelType) => fuelType.isDualFuel),
);

// Find by ID selector
export const selectVesselFuelTypeById = (id: number) =>
  createSelector(selectVesselFuelTypes, (fuelTypes) =>
    fuelTypes.find((ft) => ft.id === id),
  );

// Count selector
export const selectVesselFuelTypesCount = createSelector(
  selectVesselFuelTypes,
  (fuelTypes) => fuelTypes.length,
);

// Combined selector
export const selectVesselFuelTypesWithLoading = createSelector(
  selectVesselFuelTypes,
  selectVesselFuelTypesLoading,
  (fuelTypes, isLoading) => ({
    fuelTypes,
    isLoading,
  }),
);
```

### Memoized Selectors

Selectors are automatically memoized - they only recalculate when inputs change:

```typescript
// This selector only recalculates when fuelTypes changes
export const selectActiveFuelTypes = createSelector(
  selectVesselFuelTypes,
  (fuelTypes) => fuelTypes.filter((ft) => ft.isActive),
);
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
import {
  vesselFuelTypesReducer,
  VesselFuelTypesState,
  initialVesselFuelTypesState,
} from './vessel-fuel-types/vessel-fuel-types.reducer';
// ... other imports

export interface CommonState {
  vesselFuelTypes: VesselFuelTypesState;
  vesselVendors: VesselVendorsState;
  // ... other state slices
}

export const initialState: CommonState = {
  vesselFuelTypes: initialVesselFuelTypesState,
  vesselVendors: initialVesselVendorsState,
  // ... other initial states
};

export const commonReducer: ActionReducerMap<CommonState> = {
  vesselFuelTypes: vesselFuelTypesReducer,
  vesselVendors: vesselVendorsReducer,
  // ... other reducers
};
```

---

## State Registration

### Root Level Registration

**Location**: `src/main.ts`

```typescript
import { provideStore } from '@ngrx/store';
import { provideEffects } from '@ngrx/effects';
import { reducers } from './app/store/app.state';
import commonEffects from './app/store/common/common.effects';

bootstrapApplication(AppComponent, {
  providers: [
    provideStore(reducers),
    provideEffects(commonEffects),
  ],
});
```

### Feature Level Registration

**Location**: Route configuration files

```typescript
import { provideState } from '@ngrx/store';
import { provideEffects } from '@ngrx/effects';
import { routesPassagesReducers } from './store/routes-passages/routes-passages.reducer';
import { RoutesPassagesEffects } from './store/routes-passages/routes-passages.effects';

export const ROUTES_PASSAGES_ROUTES: Routes = [
  {
    path: '',
    providers: [
      provideState('routes-passages', routesPassagesReducers),
      provideEffects(RoutesPassagesEffects),
    ],
    loadComponent: () =>
      import('./layouts/routes-passages-layout.component').then(
        (m) => m.RoutesPassagesLayoutComponent
      ),
    children: [
      // Child routes
    ],
  },
];
```

---

## Using NgRx in Components

### Pattern 1: Using Store with Selectors

```typescript
import { Component, inject } from '@angular/core';
import { Store } from '@ngrx/store';
import { Observable } from 'rxjs';
import { selectVesselFuelTypes } from '../store/common/common.selectors';
import { vesselFuelTypesActions } from '../store/common/vessel-fuel-types/vessel-fuel-types.actions';

@Component({
  selector: 'vsp-example',
  template: `
    @if (fuelTypes$ | async; as fuelTypes) {
      @for (type of fuelTypes; track type.id) {
        <div>{{ type.description }}</div>
      }
    }
  `,
})
export class ExampleComponent {
  private readonly store = inject(Store);

  readonly fuelTypes$: Observable<FuelType[]> = this.store.select(
    selectVesselFuelTypes
  );

  ngOnInit(): void {
    this.store.dispatch(vesselFuelTypesActions.loadList());
  }
}
```

### Pattern 2: Using Store.selectSignal (Angular 19+)

```typescript
import { Component, inject } from '@angular/core';
import { Store } from '@ngrx/store';
import { selectVesselFuelTypes } from '../store/common/common.selectors';
import { vesselFuelTypesActions } from '../store/common/vessel-fuel-types/vessel-fuel-types.actions';

@Component({
  selector: 'vsp-example',
  template: `
    @if (fuelTypes(); as fuelTypes) {
      @for (type of fuelTypes; track type.id) {
        <div>{{ type.description }}</div>
      }
    }
  `,
})
export class ExampleComponent {
  private readonly store = inject(Store);

  readonly fuelTypes = this.store.selectSignal(selectVesselFuelTypes);

  ngOnInit(): void {
    this.store.dispatch(vesselFuelTypesActions.loadList());
  }
}
```

### Pattern 3: Multiple Selectors

```typescript
export class ExampleComponent {
  private readonly store = inject(Store);

  readonly fuelTypes$ = this.store.select(selectVesselFuelTypes);
  readonly loading$ = this.store.select(selectVesselFuelTypesLoading);
  readonly error$ = this.store.select(selectVesselFuelTypesError);

  ngOnInit(): void {
    this.store.dispatch(vesselFuelTypesActions.loadList());
  }
}
```

### Pattern 4: Dispatching Actions

```typescript
export class ExampleComponent {
  private readonly store = inject(Store);

  createFuelType(data: FuelType): void {
    this.store.dispatch(vesselFuelTypesActions.create({ data }));
  }

  updateFuelType(data: FuelType): void {
    this.store.dispatch(vesselFuelTypesActions.update({ data }));
  }

  deleteFuelType(id: string): void {
    this.store.dispatch(vesselFuelTypesActions.delete({ id }));
  }
}
```

---

## Effects Registration

### Combining Effects

**Location**: `src/app/store/common/common.effects.ts`

```typescript
import VesselFuelTypesEffects from './vessel-fuel-types/vessel-fuel-types.effects';
import VesselVendorsEffects from './vessel-vendors/vessel-vendors.effects';
// ... other effects

const commonEffects = [
  VesselFuelTypesEffects,
  VesselVendorsEffects,
  // ... other effects
];

export default commonEffects;
```

### Registering Effects

```typescript
import { provideEffects } from '@ngrx/effects';
import commonEffects from './app/store/common/common.effects';

bootstrapApplication(AppComponent, {
  providers: [
    provideEffects(commonEffects),
  ],
});
```

---

## Best Practices

### ✅ DO

1. **Use generic factories** - For standard CRUD operations
2. **Keep state immutable** - Always return new objects in reducers
3. **Use selectors** - For derived/computed state
4. **Handle errors** - In effects, show user-friendly messages
5. **Use ApiState pattern** - For API data state
6. **Use selectSignal** - In Angular 19+ for reactive selectors
7. **Combine related effects** - Group effects by feature
8. **Memoize selectors** - Use `createSelector` for derived state
9. **Type everything** - Use TypeScript types for state, actions, selectors

### ✖ AVOID

1. **Don't mutate state** - Always return new objects
2. **Don't put business logic in reducers** - Keep reducers pure
3. **Don't subscribe in components** - Use async pipe or selectSignal
4. **Don't dispatch actions in effects** - Use `switchMap` with array of actions
5. **Don't skip error handling** - Always handle errors in effects
6. **Don't store derived state** - Use selectors instead
7. **Don't use NgRx for simple state** - Use Signal Stores or component signals
8. **Don't create actions manually** - Use generic factory when possible

---

## Testing NgRx

### Testing Actions

```typescript
import { vesselFuelTypesActions } from './vessel-fuel-types.actions';

describe('VesselFuelTypesActions', () => {
  it('should create loadList action', () => {
    const action = vesselFuelTypesActions.loadList();
    expect(action.type).toBe('[Common] Load Vessel Fuel Type List');
  });

  it('should create loadListSuccess action', () => {
    const data: FuelType[] = [{ id: 1, description: 'Test' }];
    const action = vesselFuelTypesActions.loadListSuccess({ data });
    expect(action.type).toBe('[Common] Load Vessel Fuel Type List Success');
    expect(action.data).toEqual(data);
  });
});
```

### Testing Reducers

```typescript
import { vesselFuelTypesReducer, initialVesselFuelTypesState } from './vessel-fuel-types.reducer';
import { vesselFuelTypesActions } from './vessel-fuel-types.actions';

describe('VesselFuelTypesReducer', () => {
  it('should return initial state', () => {
    const state = vesselFuelTypesReducer(undefined, { type: 'Unknown' });
    expect(state).toEqual(initialVesselFuelTypesState);
  });

  it('should handle loadList', () => {
    const state = vesselFuelTypesReducer(
      initialVesselFuelTypesState,
      vesselFuelTypesActions.loadList()
    );
    expect(state.isLoading).toBe(true);
    expect(state.error).toBeNull();
  });

  it('should handle loadListSuccess', () => {
    const data: FuelType[] = [{ id: 1, description: 'Test' }];
    const state = vesselFuelTypesReducer(
      { ...initialVesselFuelTypesState, isLoading: true },
      vesselFuelTypesActions.loadListSuccess({ data })
    );
    expect(state.data).toEqual(data);
    expect(state.isLoading).toBe(false);
    expect(state.error).toBeNull();
  });
});
```

### Testing Effects

```typescript
import { TestBed } from '@angular/core/testing';
import { provideMockActions } from '@ngrx/effects/testing';
import { Observable, of, throwError } from 'rxjs';
import { VesselFuelTypesEffects } from './vessel-fuel-types.effects';
import { vesselFuelTypesActions } from './vessel-fuel-types.actions';

describe('VesselFuelTypesEffects', () => {
  let actions$: Observable<any>;
  let effects: VesselFuelTypesEffects;
  let service: CommonService;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        VesselFuelTypesEffects,
        provideMockActions(() => actions$),
        {
          provide: CommonService,
          useValue: {
            getVesselFuelTypes: jest.fn(),
          },
        },
      ],
    });

    effects = TestBed.inject(VesselFuelTypesEffects);
    service = TestBed.inject(CommonService);
  });

  it('should load fuel types', (done) => {
    const fuelTypes: FuelType[] = [{ id: 1, description: 'Test' }];
    (service.getVesselFuelTypes as jest.Mock).mockReturnValue(of(fuelTypes));

    actions$ = of(vesselFuelTypesActions.loadList());

    effects.loadVesselFuelTypes$.subscribe((action) => {
      expect(action).toEqual(
        vesselFuelTypesActions.loadListSuccess({ data: fuelTypes })
      );
      done();
    });
  });
});
```

### Testing Selectors

```typescript
import {
  selectVesselFuelTypes,
  selectVesselDualFuelTypes,
} from './common.selectors';
import { VesselFuelTypesState } from './vessel-fuel-types/vessel-fuel-types.reducer';

describe('VesselFuelTypesSelectors', () => {
  const initialState: VesselFuelTypesState = {
    data: [
      { id: 1, description: 'Diesel', isDualFuel: false },
      { id: 2, description: 'LNG', isDualFuel: true },
    ],
    isLoading: false,
    error: null,
  };

  it('should select fuel types', () => {
    expect(selectVesselFuelTypes.projector(initialState)).toEqual(
      initialState.data ?? []
    );
  });

  it('should select dual fuel types', () => {
    const fuelTypes = initialState.data ?? [];
    expect(selectVesselDualFuelTypes.projector(fuelTypes)).toEqual([
      { id: 2, description: 'LNG', isDualFuel: true },
    ]);
  });
});
```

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

// selectors.ts
export const selectCustomers = createSelector(
  selectCustomerState,
  (state) => state.data ?? []
);
```

### Pattern 2: Feature State with NgRx

```typescript
// Feature-level state registration
export const FEATURE_ROUTES: Routes = [
  {
    path: '',
    providers: [
      provideState('feature', featureReducers),
      provideEffects(FeatureEffects),
    ],
    loadComponent: () => import('./feature.component').then(...),
  },
];
```

### Pattern 3: Complex State with Multiple Slices

```typescript
export interface FeatureState {
  list: ApiState<Item[]>;
  selected: ApiState<Item>;
  filters: FilterState;
  ui: UIState;
}

export const featureReducer = combineReducers({
  list: listReducer,
  selected: selectedReducer,
  filters: filterReducer,
  ui: uiReducer,
});
```

---

## Troubleshooting

### Issue: State not updating

**Solution**: Ensure reducer returns new object, check that action is dispatched correctly.

### Issue: Effect not running

**Solution**: Ensure effect is registered in `provideEffects`, check action type matches.

### Issue: Selector returning stale data

**Solution**: Ensure selector is memoized with `createSelector`, check state shape matches.

### Issue: Circular dependency

**Solution**: Check imports, ensure effects don't import from components.

### Issue: Type errors in selectors

**Solution**: Ensure state types match, use `createFeatureSelector` for feature state.

---

**End of NgRx Store Patterns Guide**

