# Angular Project Blueprint

## 1. Purpose of This Blueprint

This blueprint defines the architectural patterns and conventions for Angular applications built with Angular 19+, NgRx, and Angular Material. It is optimized for:

- **Large-scale enterprise applications** with multiple feature domains
- **Feature-first architecture** with clear domain boundaries
- **Hybrid state management** using NgRx for complex state and Signal Stores for simpler state
- **Standalone components** exclusively (no NgModules except for third-party compatibility)
- **Type-safe development** with strict TypeScript and Angular compiler options
- **Composable component architecture** using base classes and mixins

**Non-goals:**
- This architecture intentionally avoids NgModules for application code
- No generic Angular tutorials or beginner explanations
- Not optimized for small applications (< 5 features)
- Does not support legacy Angular patterns (pre-standalone)

---

## 2. High-Level Architecture

### Architecture Philosophy

**Feature-First Organization**: The application is organized by business domains (features), not by technical layers. Each feature is self-contained with its own components, services, models, and state.

```
┌─────────────────────────────────────────────────────────┐
│                    App Root                             │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐ │
│  │   Feature A  │  │   Feature B  │  │  Feature C  │ │
│  │  (customers)  │  │   (vessels)   │  │ (emissions) │ │
│  │              │  │              │  │             │ │
│  │ pages/       │  │ pages/       │  │ pages/      │ │
│  │ components/  │  │ components/  │  │ components/ │ │
│  │ services/    │  │ services/    │  │ services/   │ │
│  │ models/      │  │ models/      │  │ models/     │ │
│  │ store/       │  │ store/       │  │ store/      │ │
│  └──────────────┘  └──────────────┘  └─────────────┘ │
│                                                         │
│  ┌──────────────┐  ┌──────────────┐                  │
│  │     Core     │  │    Shared     │                  │
│  │  (singleton) │  │  (reusable)   │                  │
│  └──────────────┘  └──────────────┘                  │
└─────────────────────────────────────────────────────────┘
```

### Dependency Direction Rules

1. **Features → Core**: Features can depend on Core services (guards, interceptors, error handling)
2. **Features → Shared**: Features can use Shared components, directives, pipes, utilities
3. **Features → Store**: Features own their store slices
4. **Features ↔ Features**: Features MUST NOT depend on other features directly
5. **Shared → Core**: Shared can depend on Core for base services
6. **Core → Nothing**: Core must not depend on features or shared

### Component Philosophy

- **Pages**: Route-level components that orchestrate feature functionality
- **Components**: Reusable UI components within a feature
- **Smart vs Presentational**: Pages are smart (contain business logic), components are presentational (receive inputs, emit outputs)
- **Composition over Inheritance**: Use base classes and mixins for shared behavior, not deep inheritance hierarchies

### State Ownership Rules

- **Global State (NgRx)**: Shared across features, reference data, application-wide settings
- **Feature State (NgRx)**: Complex state within a feature requiring actions/effects/reducers
- **Signal Stores**: Simple state, UI state, local feature state without side effects
- **Component State**: Truly local state (form values, UI toggles) stays in components

---

## 3. Recommended Folder Structure (Day Zero)

```
src/
├── app/
│   ├── core/                          # Singleton services, guards, interceptors
│   │   ├── services/
│   │   │   ├── *.guard.ts            # Route guards
│   │   │   ├── *.interceptor.ts      # HTTP interceptors
│   │   │   ├── error-handling.service.ts
│   │   │   └── *.service.ts          # Core singleton services
│   │   └── *.config.ts                # Core configuration files
│   │
│   ├── shared/                        # Reusable across features
│   │   ├── components/               # Shared UI components
│   │   │   └── <component-name>/
│   │   │       ├── <component-name>.component.ts
│   │   │       ├── <component-name>.component.html
│   │   │       ├── <component-name>.component.scss
│   │   │       └── <component-name>.component.spec.ts
│   │   ├── directives/               # Shared directives
│   │   │   └── *.directive.ts
│   │   ├── pipes/                    # Shared pipes
│   │   │   └── *.pipe.ts
│   │   ├── services/                 # Shared services (not singleton)
│   │   │   └── *.service.ts
│   │   ├── models/                   # Shared type definitions
│   │   │   └── *.model.ts
│   │   ├── util/                     # Pure utility functions
│   │   │   └── *.util.ts
│   │   ├── configs/                  # Shared configuration constants
│   │   │   └── *.config.ts
│   │   └── shared.config.ts          # Main shared config export
│   │
│   ├── store/                        # NgRx state management
│   │   ├── app.state.ts              # Root state and reducers
│   │   ├── common/                   # Global/shared state slices
│   │   │   └── <feature-name>/
│   │   │       ├── <feature-name>.actions.ts
│   │   │       ├── <feature-name>.effects.ts
│   │   │       ├── <feature-name>.reducer.ts
│   │   │       └── <feature-name>.selectors.ts (optional)
│   │   └── <feature-name>/          # Feature-specific state
│   │       ├── <feature-name>.store.ts (Signal Store)
│   │       └── <sub-feature>/       # Complex sub-features use NgRx
│   │           ├── *.actions.ts
│   │           ├── *.effects.ts
│   │           ├── *.reducer.ts
│   │           └── *.selectors.ts
│   │
│   ├── <feature-name>/               # Feature modules (e.g., customers, vessels)
│   │   ├── components/               # Feature-specific components
│   │   │   └── <component-name>/
│   │   ├── pages/                    # Route-level page components
│   │   │   └── <page-name>/
│   │   │       ├── <page-name>.component.ts
│   │   │       ├── <page-name>.component.html
│   │   │       ├── <page-name>.component.scss
│   │   │       └── <page-name>.component.spec.ts
│   │   ├── services/                # Feature-specific services
│   │   │   └── <feature-name>.service.ts
│   │   ├── models/                  # Feature-specific type definitions
│   │   │   └── <feature-name>.model.ts
│   │   ├── resolvers/                # Route resolvers
│   │   │   └── *.resolver.ts
│   │   ├── config/                  # Feature-specific configuration
│   │   │   └── <feature-name>.config.ts
│   │   ├── testing/                  # Feature-specific test utilities/mocks
│   │   │   └── <feature-name>.mock.ts
│   │   └── <feature-name>.routes.ts # Feature routing configuration
│   │
│   ├── main/                         # Main layout and base classes
│   │   ├── base-classes/            # Base component classes
│   │   │   ├── table-component-base.ts
│   │   │   ├── table-page-component-base.ts
│   │   │   └── form-component-base.ts
│   │   ├── models/                  # Main/common models
│   │   └── pages/                   # Main layout pages
│   │
│   ├── auth/                         # Authentication feature
│   │   ├── auth.component.ts
│   │   ├── auth.service.ts
│   │   └── auth.routes.ts
│   │
│   ├── app.component.ts              # Root component
│   └── app.routes.ts                 # Root routing configuration
│
├── assets/                           # Static assets
│   ├── images/
│   └── svg/
│
├── environments/                    # Environment configurations
│   ├── environment.ts
│   └── environment.prod.ts
│
├── scss/                            # Global SCSS files
│   ├── _variables.scss
│   ├── _mixin.scss
│   ├── _material.scss
│   ├── _typography.scss
│   ├── _common.scss
│   ├── _component.scss
│   ├── _form.scss
│   ├── _table.scss
│   └── variables/
│       ├── _colors.scss
│       └── _constants.scss
│
├── styles.scss                      # Main styles entry point
├── main.ts                          # Application bootstrap
└── index.html
```

### Folder Responsibilities

#### `core/`
- **Purpose**: Singleton services that exist once per application
- **Allowed**: Guards, interceptors, error handlers, telemetry, authentication
- **Forbidden**: Feature-specific logic, reusable components

#### `shared/`
- **Purpose**: Code reused across multiple features
- **Allowed**: Generic components, directives, pipes, utilities, shared models
- **Forbidden**: Feature-specific business logic, dependencies on features

#### `store/`
- **Purpose**: Application state management
- **Allowed**: NgRx actions/effects/reducers, Signal Stores, selectors
- **Forbidden**: Component logic, service logic, API calls (use effects)

#### `<feature-name>/`
- **Purpose**: Self-contained feature domain
- **Allowed**: Feature-specific components, pages, services, models, resolvers, configs
- **Forbidden**: Dependencies on other features, core business logic in components (use services)

#### `main/`
- **Purpose**: Application shell and base classes
- **Allowed**: Layout components, base component classes, common models
- **Forbidden**: Feature-specific logic

---

## 4. Module Strategy

### Standalone Components Policy

**ALL components MUST be standalone**. No NgModules for application code.

```typescript
@Component({
  selector: 'vsp-example',
  imports: [CommonModule, MatButton], // Explicit imports
  templateUrl: './example.component.html',
  styleUrls: ['./example.component.scss'],
})
export class ExampleComponent {}
```

### Lazy Loading Policy

**ALL feature routes MUST be lazy-loaded** using `loadChildren` or `loadComponent`.

```typescript
{
  path: 'customers',
  loadChildren: () =>
    import('./customers/customers.routes').then((mod) => mod.CUSTOMERS_ROUTES),
}
```

### Feature Module Boundaries

- Each feature has its own `*.routes.ts` file
- Features export route configuration, not modules
- Features can have nested child routes
- Features use `canLoad` guards for route protection

---

## 5. Component Guidelines

### When to Create a Component

Create a component when:
- ✅ The UI element is reused in 2+ places
- ✅ The UI element has its own template (> 10 lines)
- ✅ The UI element manages its own state or lifecycle
- ✅ The UI element needs to be tested independently

Do NOT create a component for:
- ✖ Single-use UI that's < 20 lines
- ✖ Simple text or static content
- ✖ Wrapper divs with no logic

### Component Size Expectations

- **Pages**: 200-800 lines (orchestration allowed)
- **Components**: 50-300 lines (prefer smaller)
- **Templates**: < 200 lines (split into child components if larger)

### Naming Conventions

- **File names**: `kebab-case.component.ts` (e.g., `customer-list.component.ts`)
- **Class names**: `PascalCaseComponent` (e.g., `CustomerListComponent`)
- **Selectors**: `vsp-<kebab-case>` (e.g., `vsp-customer-list`)
- **Directives**: `vsp<CamelCase>` (e.g., `vspAutosize`)

### Inputs / Outputs Rules

```typescript
// ✅ DO: Use @Input() and @Output() with explicit types
@Input() customerId!: number;
@Input() isActive = false;
@Output() customerSelected = new EventEmitter<Customer>();

// ✖ AVOID: Using any or implicit types
@Input() data: any; // NO
@Output() change = new EventEmitter(); // NO - specify type
```

### Change Detection Strategy

**Default: `ChangeDetectionStrategy.OnPush`** for all components unless:
- Component uses `@Input()` with mutable objects (rare)
- Component requires default change detection for specific reasons (document why)

```typescript
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush, // Default
})
```

### Signal / RxJS Usage Rules

- **Signals**: Use for reactive state within components, computed values, input/output
- **RxJS Observables**: Use for async operations, HTTP calls, event streams, NgRx selectors
- **Hybrid**: Convert Observables to Signals using `toSignal()` when needed in templates

```typescript
// ✅ DO: Use signals for component state
readonly customerId = signal(0);
readonly customerName = computed(() => `Customer ${this.customerId()}`);

// ✅ DO: Use observables for async operations
readonly customers$ = this.customerService.getCustomers();

// ✅ DO: Convert observable to signal when needed
readonly customers = toSignal(this.customers$, { initialValue: [] });
```

### What Must NEVER Go Inside a Component

- ✖ Direct HTTP calls (use services)
- ✖ Business logic (use services or store)
- ✖ Complex state management (use NgRx or Signal Stores)
- ✖ Direct DOM manipulation (use Angular APIs)
- ✖ Global state mutations (use actions/dispatches)

---

## 6. Services & Business Logic

### Service Responsibilities

Services handle:
- ✅ HTTP communication with APIs
- ✅ Business logic and data transformation
- ✅ Caching and memoization (via `DataServiceBase`)
- ✅ Cross-cutting concerns (logging, telemetry)

### API Communication Patterns

**ALL services MUST extend `DataServiceBase`** for static data caching:

```typescript
@Injectable({ providedIn: 'root' })
export class CustomersService extends DataServiceBase {
  constructor(httpClient: HttpClient) {
    super(httpClient);
  }

  // Static data is automatically cached
  readonly customerRoles$ = this.getStaticData<IdRoleDescriptionModel[]>(
    `${API_ENDPOINT}/UserRoles`
  );

  // Regular API calls
  getCustomer(id: number): Observable<CustomerListItem> {
    return this.httpClient.get<CustomerListItem>(`${API_ENDPOINT}/${id}`);
  }
}
```

### State Inside Services

- ✅ **Allowed**: Cached observables (via `DataServiceBase`), temporary request state
- ✖ **Forbidden**: Application state (use NgRx), component-specific state (use components)

### Error Handling Responsibilities

- Services return observables with errors (let them propagate)
- Components handle user-facing errors (toast messages)
- Effects handle side-effect errors (retry, logging)
- Global error handler catches unhandled errors

### Injection Scope Rules

- **`providedIn: 'root'`**: Default for all services (singleton)
- **Component providers**: Only for component-specific services (rare)
- **Feature providers**: Not used (standalone components)

---

## 7. State Management Blueprint

### Chosen State Approach

**Hybrid Strategy**:
- **NgRx Store**: Complex state with side effects, shared state, reference data
- **Signal Stores**: Simple state, UI state, local feature state
- **Component Signals**: Truly local component state

### Folder Structure for State

```
store/
├── app.state.ts                    # Root state definition
├── common/                         # Shared/global state
│   └── <entity-name>/
│       ├── <entity-name>.actions.ts
│       ├── <entity-name>.effects.ts
│       ├── <entity-name>.reducer.ts
│       └── <entity-name>.selectors.ts
└── <feature-name>/                 # Feature-specific state
    ├── <feature-name>.store.ts     # Signal Store (simple state)
    └── <sub-feature>/              # NgRx (complex state)
        ├── *.actions.ts
        ├── *.effects.ts
        ├── *.reducer.ts
        └── *.selectors.ts
```

### Action / Effect / Reducer Conventions

**Actions**: Use factory functions for standard CRUD operations

```typescript
// ✅ DO: Use generic action factory
export const vesselFuelTypesActions = createStandardActions<FuelType>({
  moduleName: COMMON_ACTION_TYPE_KEY,
  entityName: 'Vessel Fuel Type',
});

// Actions: Load, LoadSuccess, LoadFailure
```

**Effects**: Handle side effects, API calls, error handling

```typescript
loadVesselFuelTypes$ = createEffect(() =>
  this.actions$.pipe(
    ofType(vesselFuelTypesActions.load),
    switchMap(() =>
      this.service.getVesselFuelTypes().pipe(
        map((data) => vesselFuelTypesActions.loadSuccess({ data })),
        catchError((error) =>
          of(vesselFuelTypesActions.loadFailure({ error }))
        )
      )
    )
  )
);
```

**Reducers**: Pure functions, immutable updates

```typescript
export const vesselFuelTypesReducer = createReducer(
  initialVesselFuelTypesState,
  on(vesselFuelTypesActions.loadSuccess, (state, { data }) => ({
    ...state,
    data,
    loading: false,
  }))
);
```

### Selector Rules

- Create selectors for derived/computed state
- Use `createSelector` for memoization
- Export selectors from feature store files

### Signal Store Pattern

Use Signal Stores for simple state without complex side effects:

```typescript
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
              error: ({ error }) => patchState(store, { error }),
              finalize: () => patchState(store, { loading: false }),
            })
          )
        )
      )
    ),
  }))
);
```

### When Local State is Preferred

Use component signals for:
- Form values
- UI toggles (modals, dropdowns)
- Temporary user input
- Component-specific flags

---

## 8. Models, Types & Contracts

### Interface vs Type Rules

- **Interfaces**: Use for object shapes, DTOs, models (preferred)
- **Types**: Use for unions, intersections, computed types

```typescript
// ✅ DO: Use interfaces for models
export interface CustomerListItem {
  id: number;
  description: string;
  isActive: boolean;
}

// ✅ DO: Use types for unions
export type DateOperator = 'equals' | 'before' | 'after' | 'between';
```

### File Placement

- **Feature models**: `src/app/<feature>/models/<feature>.model.ts`
- **Shared models**: `src/app/shared/models/*.model.ts`
- **Main models**: `src/app/main/models/*.model.ts`

### API DTO vs UI Model Separation

- **DTOs**: Match API response structure exactly (in `models/`)
- **UI Models**: Transform DTOs for UI needs (can be in components or services)
- **Transform in services**: Convert DTOs to UI models in service methods

### Naming Conventions

- **Interfaces**: `PascalCase` (e.g., `CustomerListItem`)
- **Types**: `PascalCase` (e.g., `DateOperator`)
- **Enums**: `PascalCase` (e.g., `CustomerFormFieldName`)
- **Filter params**: `*FilterParams` (e.g., `CustomerFilterParams`)
- **List models**: `*List` (e.g., `CustomerList`)
- **List items**: `*ListItem` (e.g., `CustomerListItem`)

---

## 9. Styling & Theming

### Global Styles Strategy

- **Main entry**: `src/styles.scss` imports all global SCSS files
- **SCSS files**: Use `@use` (not `@import`) for modern SCSS
- **Variables**: Centralized in `src/scss/_variables.scss` and `src/scss/variables/`

```scss
// styles.scss
@use 'scss/bootstrap';
@use 'scss/variables';
@use 'scss/mixin';
@use 'scss/material';
@use 'scss/typography';
@use 'scss/common';
@use 'scss/component';
@use 'scss/table';
@use 'scss/form';
```

### Component SCSS Rules

- **Component styles**: Scoped automatically (Angular ViewEncapsulation)
- **File naming**: `<component-name>.component.scss`
- **No global styles**: Don't use `:host ::ng-deep` unless absolutely necessary
- **Use variables**: Reference SCSS variables from `_variables.scss`

### Variables, Mixins, Themes

- **Variables**: Define in `src/scss/variables/_colors.scss` and `_constants.scss`
- **Mixins**: Define in `src/scss/_mixin.scss`
- **Forward variables**: Use `@forward` in `_variables.scss` to export

### CSS Naming Convention

- **BEM-inspired**: Use descriptive class names (not strict BEM)
- **Component classes**: Prefixed with component selector when needed
- **Utility classes**: Can be global (e.g., `.btn-primary`, `.text-center`)

### Responsive Strategy

- **Mobile-first**: Write base styles for mobile, use `@media` for larger screens
- **Breakpoints**: Define in `_variables.scss` or `_constants.scss`
- **Material breakpoints**: Leverage Angular Material's breakpoint observables when needed

---

## 10. Routing & Navigation

### Route Definition Rules

- **Feature routes**: Defined in `<feature>.routes.ts`
- **Root routes**: Defined in `app.routes.ts`
- **Lazy loading**: ALL features use `loadChildren` or `loadComponent`
- **Named exports**: Export routes as `const FEATURE_ROUTES: Routes`

```typescript
export const CUSTOMERS_ROUTES: Routes = [
  {
    path: '',
    children: [
      {
        path: '',
        loadComponent: () =>
          import('./pages/customer-list/customer-list.component').then(
            (m) => m.CustomerListComponent
          ),
      },
    ],
  },
];
```

### Guard Placement and Responsibility

- **Guards**: Located in `core/services/`
- **Auth guards**: `LoggedInGuard`, `LoggedOutGuard`
- **Feature guards**: `FormSavedGuard` (shared), feature-specific guards in feature
- **Guard usage**: Use `canLoad`, `canActivate`, `canActivateChild`, `canDeactivate`

```typescript
{
  path: 'customers',
  canLoad: [LoggedInGuard],
  loadChildren: () => import('./customers/customers.routes').then(...),
}
```

### Resolver Usage Policy

- **Resolvers**: Use for data required before route activation
- **Placement**: `src/app/<feature>/resolvers/`
- **Function factories**: Resolvers are functions that return resolver functions
- **Error handling**: Resolvers handle errors and return `EMPTY` on failure

```typescript
export function CustomerVesselsResolver(): (
  route: ActivatedRouteSnapshot,
  state: RouterStateSnapshot
) => Observable<CustomerVesselsList> {
  return (route: ActivatedRouteSnapshot) => {
    const customerId = +route.params['customerId'];
    if (customerId) {
      return inject(CustomersService)
        .getCustomerVessels(customerId)
        .pipe(catchError((err) => {
          toastMsgSvc.error('Error loading vessels');
          return EMPTY;
        }));
    }
    return EMPTY;
  };
}
```

### Feature-Level Routing Boundaries

- Each feature owns its route configuration
- Features can have nested child routes
- Features don't know about other features' routes
- Root routes orchestrate feature routes

---

## 11. Error Handling & Observability

### Global Error Strategy

- **ErrorHandler**: Custom `ErrorHandlerService` in `core/services/`
- **Telemetry**: Log errors to Application Insights or similar
- **User feedback**: Show toast messages for user-facing errors

```typescript
@Injectable()
export class ErrorHandlerService extends ErrorHandler {
  handleError(error: Error) {
    super.handleError(error);
    // Log to telemetry
    this.applicationInsightsSvc.trackException({
      error,
      severityLevel: SeverityLevel.Critical,
    });
  }
}
```

### HTTP Interception

- **Request interceptor**: Adds auth tokens, handles token refresh
- **Error interceptor**: Handles HTTP errors globally
- **Feature interceptors**: Feature-specific interceptors (e.g., `VesselHttpInterceptor`)

```typescript
export const httpRequestInterceptor: HttpInterceptorFn = (
  request: HttpRequest<unknown>,
  next: HttpHandlerFn
): Observable<HttpEvent<unknown>> => {
  // Add auth token, handle refresh
  const cloned = request.clone({
    headers: request.headers.set('Authorization', 'Bearer ' + token),
  });
  return next(cloned);
};
```

### Logging Conventions

- **Console**: Use sparingly, only in development
- **Telemetry**: Use Application Insights or similar for production
- **Error context**: Include relevant context (user, route, action) in error logs

---

## 12. Testing Strategy

### What Must be Tested

- ✅ **Services**: All public methods, error handling
- ✅ **Components**: User interactions, input/output, template rendering
- ✅ **Guards**: Route protection logic
- ✅ **Resolvers**: Data loading, error handling
- ✅ **Effects**: Side effects, error handling
- ✅ **Reducers**: State transformations
- ✅ **Utilities**: Pure functions

### What Should NOT be Tested

- ✖ **Private methods**: Test through public API
- ✖ **Third-party libraries**: Assume they work
- ✖ **Angular framework**: Don't test Angular itself
- ✖ **Trivial getters/setters**: Unless they contain logic

### Testing Pyramid Expectations

- **Unit tests**: 70% (services, utilities, pure functions)
- **Component tests**: 25% (components, guards, resolvers)
- **Integration tests**: 5% (feature workflows, E2E)

### Mocking Rules

- **Services**: Mock with `jest.fn()` or `ng-mocks`
- **HTTP**: Use `HttpTestingController` for HTTP calls
- **NgRx**: Mock store/selectors, test effects/reducers in isolation
- **Dependencies**: Mock external dependencies (APIs, third-party services)

### Test File Naming

- **Test files**: `*.spec.ts` (e.g., `customers.service.spec.ts`)
- **Test location**: Same directory as source file
- **Test utilities**: Place in `testing/` folder within feature

---

## 13. Performance & Scalability Rules

### Lazy Loading Standards

- **ALL features**: Must be lazy-loaded
- **Route-level**: Use `loadComponent` for single components
- **Feature-level**: Use `loadChildren` for feature routes

### Change Detection Rules

- **Default**: `OnPush` for all components
- **TrackBy**: Always use `trackBy` functions in `@for` loops
- **Async pipe**: Use `async` pipe for observables in templates

```typescript
@for (customer of customers(); track trackByCustomerId($index, customer)) {
  <!-- template -->
}
```

### Large Data Rendering Rules

- **Virtual scrolling**: Use `cdk-virtual-scroll-viewport` for large lists
- **Pagination**: Always paginate server-side for large datasets
- **Infinite scroll**: Consider for mobile-friendly lists

### Bundle Size Control Strategies

- **Tree-shaking**: Ensure imports are specific (not `import *`)
- **Code splitting**: Lazy load features
- **Bundle analysis**: Use `ng build --stats-json` and analyze
- **Third-party**: Audit and remove unused dependencies

---

## 14. Code Quality Rules

### File Length Expectations

- **Components**: < 500 lines (prefer < 300)
- **Services**: < 400 lines (prefer < 200)
- **Models**: < 300 lines (split into multiple files if larger)
- **Utilities**: < 200 lines per function

### Function Size Expectations

- **Functions**: < 50 lines (prefer < 20)
- **Methods**: Extract to private methods if > 30 lines
- **Complex logic**: Move to services or utilities

### Naming Philosophy

- **Descriptive**: Names should clearly indicate purpose
- **Consistent**: Follow established patterns (e.g., `*FilterParams`, `*ListItem`)
- **Avoid abbreviations**: Use full words (`customerId` not `custId`)
- **Boolean prefixes**: Use `is`, `has`, `should` (e.g., `isActive`, `hasPermission`)

### RxJS Operator Ordering

Follow this order:
1. Creation operators (`of`, `from`, `combineLatest`)
2. Filtering (`filter`, `take`, `debounceTime`)
3. Transformation (`map`, `switchMap`, `mergeMap`)
4. Error handling (`catchError`, `retry`)
5. Finalization (`finalize`, `tap`)

```typescript
// ✅ DO: Logical operator ordering
this.data$ = combineLatest([source1$, source2$]).pipe(
  debounceTime(300),
  filter(([a, b]) => a && b),
  map(([a, b]) => transform(a, b)),
  catchError((error) => handleError(error)),
  finalize(() => cleanup())
);
```

### Signals Usage Constraints

- **Component state**: Use signals for reactive component state
- **Computed values**: Use `computed()` for derived state
- **Observable conversion**: Use `toSignal()` to convert observables when needed
- **Don't mix unnecessarily**: Prefer signals for new code, observables for existing/async

---

## 15. Anti-Patterns (Explicitly Forbidden)

### Architecture Anti-Patterns

- ✖ **Feature dependencies**: Features must not import from other features
- ✖ **NgModules**: No NgModules for application code (standalone only)
- ✖ **Deep inheritance**: Avoid inheritance chains > 2 levels (use composition)
- ✖ **God components**: Components > 800 lines must be split
- ✖ **Business logic in components**: Move to services or store

### State Management Anti-Patterns

- ✖ **Direct store access in components**: Use selectors/actions, not `Store` injection
- ✖ **State in services**: Services don't hold application state (use NgRx)
- ✖ **Mutable state**: Always use immutable updates in reducers
- ✖ **Side effects in reducers**: Use effects for side effects

### Component Anti-Patterns

- ✖ **Any type**: Never use `any` (use `unknown` if type is truly unknown)
- ✖ **Direct DOM manipulation**: Use Angular APIs (`@ViewChild`, `Renderer2`)
- ✖ **HTTP calls in components**: Always use services
- ✖ **Large templates**: Split templates > 200 lines into child components
- ✖ **Nested subscriptions**: Use operators (`switchMap`, `mergeMap`) instead

### Service Anti-Patterns

- ✖ **Stateful services**: Services should be stateless (except caching)
- ✖ **Circular dependencies**: Refactor if services depend on each other
- ✖ **God services**: Services > 400 lines must be split

### Testing Anti-Patterns

- ✖ **Testing implementation details**: Test behavior, not implementation
- ✖ **Over-mocking**: Mock only external dependencies
- ✖ **Skipping tests**: All features must have tests

---

## 16. How to Enforce This Blueprint

### PR Checklist Suggestions

Before merging, verify:
- [ ] All components are standalone
- [ ] All features are lazy-loaded
- [ ] No `any` types (use `unknown` if needed)
- [ ] Components use `OnPush` change detection
- [ ] Services extend `DataServiceBase` for static data
- [ ] No feature-to-feature dependencies
- [ ] All routes have appropriate guards
- [ ] Tests pass and coverage is maintained
- [ ] Linting passes (`npm run lint`)
- [ ] No console.log statements (use telemetry)

### Linting Recommendations

**ESLint Configuration**:
- Use `@angular-eslint` rules
- Enable strict TypeScript rules
- Enforce component selector prefix (`vsp-`)
- Enforce single quotes
- Enforce trailing commas

**Prettier Configuration**:
- Single quotes
- 2 space indentation
- Trailing commas
- Print width: 100

### Review Heuristics

When reviewing code, check:
1. **Architecture**: Does it follow feature-first structure?
2. **Dependencies**: Are dependency directions correct?
3. **State**: Is state in the right place (NgRx vs Signal Store vs component)?
4. **Naming**: Are names descriptive and consistent?
5. **Size**: Are files/functions appropriately sized?
6. **Testing**: Are critical paths tested?
7. **Performance**: Are there obvious performance issues?

---

## Appendix: Quick Reference

### Component Template

```typescript
import { Component, ChangeDetectionStrategy, Input, Output, EventEmitter } from '@angular/core';

@Component({
  selector: 'vsp-example',
  imports: [CommonModule],
  templateUrl: './example.component.html',
  styleUrls: ['./example.component.scss'],
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class ExampleComponent {
  @Input() data!: ExampleData;
  @Output() action = new EventEmitter<ActionData>();
}
```

### Service Template

```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';
import { DataServiceBase } from 'src/app/shared/services/data-service-base.service';

const API_ENDPOINT = '/api/Example';

@Injectable({ providedIn: 'root' })
export class ExampleService extends DataServiceBase {
  constructor(httpClient: HttpClient) {
    super(httpClient);
  }

  getData(): Observable<ExampleData> {
    return this.httpClient.get<ExampleData>(API_ENDPOINT);
  }
}
```

### Signal Store Template

```typescript
import { inject } from '@angular/core';
import { patchState, signalStore, withMethods, withState } from '@ngrx/signals';
import { rxMethod } from '@ngrx/signals/rxjs-interop';
import { pipe, switchMap, tap } from 'rxjs';
import { tapResponse } from '@ngrx/operators';

interface ExampleState {
  data: ExampleData[];
  loading: boolean;
  error: string | null;
}

const initialState: ExampleState = {
  data: [],
  loading: false,
  error: null,
};

export const ExampleStore = signalStore(
  withState(initialState),
  withMethods((store, service = inject(ExampleService)) => ({
    loadData: rxMethod(
      pipe(
        tap(() => patchState(store, { loading: true, error: null })),
        switchMap(() =>
          service.getData().pipe(
            tapResponse({
              next: (data) => patchState(store, { data }),
              error: ({ error }) => patchState(store, { error: error.message }),
              finalize: () => patchState(store, { loading: false }),
            })
          )
        )
      )
    ),
  }))
);
```

---

**End of Blueprint**

