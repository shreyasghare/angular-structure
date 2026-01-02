# Routing Patterns Guide

## Overview

This project uses Angular's standalone routing with lazy loading for all features. Routes are defined in feature-specific `*.routes.ts` files and exported as named constants.

---

## Route File Structure

### File Naming

- **Root routes**: `app.routes.ts`
- **Feature routes**: `<feature>.routes.ts` (e.g., `customers.routes.ts`)
- **Layout routes**: `<feature>-layout.routes.ts` (if needed)

### File Location

```
src/app/
├── app.routes.ts                    # Root routes
├── main/
│   └── main.routes.ts              # Main layout routes
├── auth/
│   └── auth.routes.ts              # Auth feature routes
├── customers/
│   └── customers.routes.ts         # Customers feature routes
└── ...
```

---

## Route Configuration Pattern

### Basic Structure

```typescript
import { Routes } from '@angular/router';

export const FEATURE_ROUTES: Routes = [
  {
    path: '',
    children: [
      // Child routes
    ],
  },
];
```

### Export Pattern

**Always export as named constant**:

```typescript
// ✅ DO: Named export
export const CUSTOMERS_ROUTES: Routes = [...];

// ✖ AVOID: Default export
export default [...];
```

---

## Route Types

### 1. Root Routes (`app.routes.ts`)

**Purpose**: Top-level routing, authentication guards, redirects.

```typescript
import { Routes } from '@angular/router';
import { LoggedInGuard } from './core/services/logged-in.guard';
import { LoggedOutGuard } from './core/services/logged-out.guard';

export const APP_ROUTES: Routes = [
  {
    path: 'login',
    redirectTo: '/auth/login',
  },
  {
    path: 'auth',
    canLoad: [LoggedOutGuard],
    loadChildren: () =>
      import('./auth/auth.routes').then((mod) => mod.AUTH_ROUTES),
  },
  {
    path: '',
    canLoad: [LoggedInGuard],
    loadChildren: () =>
      import('./main/main.routes').then((mod) => mod.MAIN_ROUTES),
  },
];
```

### 2. Layout Routes (`main.routes.ts`)

**Purpose**: Application shell with shared layout, feature routing.

```typescript
import { Routes } from '@angular/router';
import { LoggedInGuard } from '../core/services/logged-in.guard';
import { FormSavedGuard } from '../shared/services/form-saved.guard';

export const MAIN_ROUTES: Routes = [
  {
    path: '',
    loadComponent: () =>
      import('./main.component').then((m) => m.MainComponent),
    canActivateChild: [LoggedInGuard],
    children: [
      { path: '', redirectTo: 'vessels', pathMatch: 'full' },
      {
        path: 'customers',
        canLoad: [LoggedInGuard],
        loadChildren: () =>
          import('../customers/customers.routes').then(
            (mod) => mod.CUSTOMERS_ROUTES
          ),
      },
      {
        path: 'vessels',
        canLoad: [LoggedInGuard],
        loadChildren: () =>
          import('../vessels/vessels.routes').then(
            (mod) => mod.VESSELS_ROUTES
          ),
      },
    ],
  },
];
```

### 3. Feature Routes (`customers.routes.ts`)

**Purpose**: Feature-specific routing with nested child routes.

```typescript
import { Routes } from '@angular/router';
import { FormSavedGuard } from '../shared/services/form-saved.guard';
import { CustomerVesselsResolver } from './resolvers/customer-vessels.resolver';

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
      {
        path: ':customerId',
        loadComponent: () =>
          import('./pages/customer-detail/customer-detail.component').then(
            (m) => m.CustomerDetailComponent
          ),
        children: [
          {
            path: '',
            pathMatch: 'full',
            redirectTo: 'vessels',
          },
          {
            path: 'vessels',
            loadComponent: () =>
              import(
                './pages/vessel-period-list/vessel-period-list.component'
              ).then((m) => m.VesselPeriodListComponent),
          },
          {
            path: 'settings',
            loadComponent: () =>
              import(
                './pages/customer-settings/customer-settings.component'
              ).then((m) => m.CustomerSettingsComponent),
            canDeactivate: [FormSavedGuard],
            resolve: {
              customerVessels: CustomerVesselsResolver(),
            },
          },
        ],
      },
    ],
  },
];
```

---

## Lazy Loading Patterns

### Pattern 1: Lazy Load Feature Routes

```typescript
{
  path: 'customers',
  canLoad: [LoggedInGuard],
  loadChildren: () =>
    import('./customers/customers.routes').then(
      (mod) => mod.CUSTOMERS_ROUTES
    ),
}
```

**Use when**: Loading entire feature module.

### Pattern 2: Lazy Load Single Component

```typescript
{
  path: 'customer-list',
  loadComponent: () =>
    import('./pages/customer-list/customer-list.component').then(
      (m) => m.CustomerListComponent
    ),
}
```

**Use when**: Loading a single page component.

### Pattern 3: Lazy Load with Providers

```typescript
{
  path: '',
  providers: [
    provideState('routes-passages', routesPassagesReducers),
    provideEffects(routesPassagesEffects),
  ],
  loadComponent: () =>
    import('./layouts/routes-passages-layout.component').then(
      (m) => m.RoutesPassagesLayoutComponent
    ),
  children: [
    // Child routes
  ],
}
```

**Use when**: Feature needs NgRx state/effects scoped to route.

---

## Route Guards

### Guard Types

1. **`canLoad`**: Prevents loading of lazy-loaded route
2. **`canActivate`**: Controls route activation
3. **`canActivateChild`**: Controls child route activation
4. **`canDeactivate`**: Controls route deactivation (e.g., unsaved changes)

### Guard Placement

**Core guards** (in `core/services/`):
- `LoggedInGuard` - Requires authentication
- `LoggedOutGuard` - Requires no authentication

**Shared guards** (in `shared/services/`):
- `FormSavedGuard` - Prevents navigation if form has unsaved changes

**Feature guards** (in `<feature>/`):
- Feature-specific guards (e.g., `RoutesPassagesGuard`)

### Usage Examples

```typescript
// Prevent loading if not authenticated
{
  path: 'customers',
  canLoad: [LoggedInGuard],
  loadChildren: () => import('./customers/customers.routes').then(...),
}

// Prevent activation if not authenticated
{
  path: 'customer-detail',
  canActivate: [LoggedInGuard],
  loadComponent: () => import('./customer-detail.component').then(...),
}

// Prevent deactivation if form has unsaved changes
{
  path: 'customer-settings',
  canDeactivate: [FormSavedGuard],
  loadComponent: () => import('./customer-settings.component').then(...),
}
```

---

## Route Resolvers

### Resolver Pattern

Resolvers are **function factories** that return resolver functions:

```typescript
import { inject } from '@angular/core';
import { ActivatedRouteSnapshot, RouterStateSnapshot } from '@angular/router';
import { catchError, EMPTY, Observable } from 'rxjs';
import { ToastrMessageService } from 'src/app/shared/services/toastr-message.service';

export function CustomerVesselsResolver(): (
  route: ActivatedRouteSnapshot,
  state: RouterStateSnapshot
) => Observable<CustomerVesselsList> {
  return (route: ActivatedRouteSnapshot) => {
    const toastMsgSvc = inject(ToastrMessageService);
    const customerId = +route.params['customerId'];

    if (customerId) {
      return inject(CustomersService)
        .getCustomerVessels(customerId, { returnall: true })
        .pipe(
          catchError((err) => {
            console.error(err);
            toastMsgSvc.error('Error loading vessels');
            return EMPTY;
          })
        );
    }

    return EMPTY;
  };
}
```

### Resolver Usage

```typescript
{
  path: 'settings',
  loadComponent: () => import('./customer-settings.component').then(...),
  resolve: {
    customerVessels: CustomerVesselsResolver(),
  },
}
```

### Accessing Resolved Data

```typescript
export class CustomerSettingsComponent {
  private readonly route = inject(ActivatedRoute);

  ngOnInit(): void {
    const customerVessels = this.route.snapshot.data['customerVessels'];
    // Or use observable
    this.route.data.subscribe((data) => {
      const customerVessels = data['customerVessels'];
    });
  }
}
```

---

## Nested Routes Pattern

### Multi-Level Nesting

```typescript
export const CUSTOMERS_ROUTES: Routes = [
  {
    path: '',
    children: [
      {
        path: ':customerId',
        loadComponent: () => import('./customer-detail.component').then(...),
        children: [
          {
            path: 'vessels',
            loadComponent: () => import('./vessel-list.component').then(...),
          },
          {
            path: 'vessels/:vesselId',
            loadComponent: () => import('./vessel-detail.component').then(...),
            children: [
              {
                path: 'periods',
                loadComponent: () => import('./period-list.component').then(...),
              },
            ],
          },
        ],
      },
    ],
  },
];
```

---

## Redirects

### Default Redirects

```typescript
{
  path: '',
  redirectTo: 'vessels',
  pathMatch: 'full',
}
```

**`pathMatch: 'full'`**: Required for root path redirects.

### Alias Redirects

```typescript
{
  path: 'login',
  redirectTo: '/auth/login',
}
```

---

## Route Parameters

### Path Parameters

```typescript
{
  path: ':customerId',
  loadComponent: () => import('./customer-detail.component').then(...),
}
```

**Access in component**:
```typescript
const customerId = this.route.snapshot.params['customerId'];
// Or observable
this.route.params.subscribe((params) => {
  const customerId = params['customerId'];
});
```

### Query Parameters

Query parameters are handled in components using `TablePageComponent` base class or manually:

```typescript
this.route.queryParams.subscribe((params) => {
  const pageNumber = params['pageNumber'];
  const filter = params['filter'];
});
```

---

## Wildcard Routes

### 404 Handler

```typescript
{
  path: '**',
  loadComponent: () =>
    import('./pages/page-not-found/page-not-found.component').then(
      (m) => m.PageNotFoundComponent
    ),
}
```

**Placement**: Usually in layout routes (`main.routes.ts`), last route.

---

## Route Configuration Best Practices

### ✅ DO

1. **Lazy load all features** - Use `loadChildren` or `loadComponent`
2. **Export named constants** - `export const FEATURE_ROUTES: Routes`
3. **Use guards appropriately** - `canLoad` for lazy routes, `canActivate` for activation
4. **Use resolvers for required data** - Pre-load data before route activation
5. **Nest routes logically** - Group related routes under parent
6. **Use pathMatch: 'full'** - For root path redirects
7. **Provide feature state** - Use `providers` array for NgRx state when needed

### ✖ AVOID

1. **Don't eager load features** - Always use lazy loading
2. **Don't use default exports** - Use named exports
3. **Don't nest too deeply** - Max 3-4 levels of nesting
4. **Don't load data in components** - Use resolvers for required data
5. **Don't skip guards** - Protect routes appropriately
6. **Don't use string paths** - Use constants for route paths

---

## Common Patterns

### Pattern 1: List → Detail → Sub-Detail

```typescript
export const CUSTOMERS_ROUTES: Routes = [
  {
    path: '',
    children: [
      {
        path: '',
        loadComponent: () => import('./customer-list.component').then(...),
      },
      {
        path: ':customerId',
        loadComponent: () => import('./customer-detail.component').then(...),
        children: [
          {
            path: 'vessels',
            loadComponent: () => import('./vessel-list.component').then(...),
          },
          {
            path: 'vessels/:vesselId',
            loadComponent: () => import('./vessel-detail.component').then(...),
          },
        ],
      },
    ],
  },
];
```

### Pattern 2: Feature with Layout

```typescript
export const ROUTES_PASSAGES_ROUTES: Routes = [
  {
    path: '',
    providers: [
      provideState('routes-passages', routesPassagesReducers),
      provideEffects(routesPassagesEffects),
    ],
    loadComponent: () =>
      import('./layouts/routes-passages-layout.component').then(...),
    children: [
      {
        path: '',
        redirectTo: 'routes',
        pathMatch: 'full',
      },
      {
        path: 'routes',
        loadComponent: () => import('./route-detail.component').then(...),
        canDeactivate: [RoutesPassagesGuard],
      },
      {
        path: 'passages',
        loadComponent: () => import('./passage-panel.component').then(...),
        canDeactivate: [RoutesPassagesGuard],
      },
    ],
  },
];
```

### Pattern 3: Feature with Multiple Tabs

```typescript
export const CUSTOMER_DETAIL_ROUTES: Routes = [
  {
    path: ':customerId',
    loadComponent: () => import('./customer-detail.component').then(...),
    children: [
      {
        path: '',
        pathMatch: 'full',
        redirectTo: 'vessels',
      },
      {
        path: 'vessels',
        loadComponent: () => import('./vessel-list.component').then(...),
      },
      {
        path: 'users',
        loadComponent: () => import('./user-list.component').then(...),
      },
      {
        path: 'settings',
        loadComponent: () => import('./settings.component').then(...),
        canDeactivate: [FormSavedGuard],
        resolve: {
          customerVessels: CustomerVesselsResolver(),
        },
      },
    ],
  },
];
```

---

## Route Testing

### Testing Route Configuration

```typescript
import { TestBed } from '@angular/core/testing';
import { Router } from '@angular/router';
import { RouterTestingModule } from '@angular/router/testing';
import { CUSTOMERS_ROUTES } from './customers.routes';

describe('Customers Routes', () => {
  let router: Router;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [RouterTestingModule.withRoutes(CUSTOMERS_ROUTES)],
    });

    router = TestBed.inject(Router);
  });

  it('should navigate to customer list', async () => {
    await router.navigate(['']);
    expect(router.url).toBe('/');
  });
});
```

---

## Troubleshooting

### Issue: Route not loading

**Solution**: Check that:
1. Route is lazy-loaded correctly
2. Component is exported correctly
3. Guard is not blocking (check guard logic)
4. Path matches exactly (case-sensitive)

### Issue: Resolver data not available

**Solution**: Ensure:
1. Resolver function is called (not just referenced)
2. Resolver returns observable (not value)
3. Component accesses data via `route.snapshot.data` or `route.data`

### Issue: Guard blocking navigation

**Solution**: Check guard return value and ensure it returns `true` or `Observable<true>`.

### Issue: Child routes not working

**Solution**: Ensure parent route has `loadComponent` or `component` (not just `loadChildren`).

---

**End of Routing Patterns Guide**

