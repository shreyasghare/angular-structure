# Service Base Classes Guide

## Overview

Services in this project follow a consistent pattern for HTTP communication, caching, and data management. All feature services extend `DataServiceBase` to provide automatic caching for static/reference data.

---

## DataServiceBase

**Purpose**: Provides automatic caching for static/reference data using RxJS `shareReplay`.

**Location**: `src/app/shared/services/data-service-base.service.ts`

**When to Use**:
- ALL feature services that make HTTP calls
- Services that fetch reference data (dropdowns, enums, lookup tables)
- Services that need to cache API responses

**When NOT to Use**:
- Services that don't make HTTP calls
- Services that need fresh data on every call (use regular HTTP methods)

---

## Architecture

### Base Class Structure

```typescript
export class DataServiceBase {
  private readonly staticDataObservables = new Map<string, Observable<any>>();

  constructor(protected httpClient: HttpClient) {}

  getStaticData<T>(url: string): Observable<T> {
    // Automatic caching with shareReplay(1)
  }
}
```

### Key Features

1. **Automatic Caching**: Static data is cached after first request
2. **ShareReplay**: Uses RxJS `shareReplay(1)` to share the observable
3. **Type Safety**: Generic method preserves TypeScript types
4. **Memory Efficient**: Single observable instance per URL

---

## Usage Pattern

### Basic Service Structure

```typescript
import { HttpClient } from '@angular/common/http';
import { Injectable } from '@angular/core';
import { Observable } from 'rxjs';
import { DataServiceBase } from 'src/app/shared/services/data-service-base.service';

const API_ENDPOINT = '/api/Customers';

@Injectable({ providedIn: 'root' })
export class CustomersService extends DataServiceBase {
  constructor(httpClient: HttpClient) {
    super(httpClient);
  }

  // Static/reference data - automatically cached
  readonly customerRoles$: Observable<IdRoleDescriptionModel[]> =
    this.getStaticData<IdRoleDescriptionModel[]>(`${API_ENDPOINT}/UserRoles`);

  // Regular API calls - fresh data each time
  getCustomerList(params: CustomerListOptionalParams): Observable<CustomerList> {
    return this.httpClient.get<CustomerList>(API_ENDPOINT, {
      params: toHttpParams(params),
    });
  }

  getCustomer(id: number): Observable<CustomerListItem> {
    return this.httpClient.get<CustomerListItem>(`${API_ENDPOINT}/${id}`);
  }
}
```

---

## Method Patterns

### 1. Static Data (Cached)

**Use `getStaticData()` for**:
- Reference data that doesn't change often
- Dropdown options
- Enum values
- Lookup tables
- Configuration data

```typescript
// ✅ DO: Use getStaticData for static/reference data
readonly customerRoles$: Observable<IdRoleDescriptionModel[]> =
  this.getStaticData<IdRoleDescriptionModel[]>(`${API_ENDPOINT}/UserRoles`);

readonly statuses$: Observable<IdDescriptionModel[]> =
  this.getStaticData<IdDescriptionModel[]>(`${API_ENDPOINT}/Statuses`);
```

**Benefits**:
- Automatic caching after first request
- Shared observable across all subscribers
- No duplicate HTTP calls
- Memory efficient

### 2. Dynamic Data (Fresh)

**Use `httpClient` directly for**:
- Data that changes frequently
- User-specific data
- Paginated lists
- Search results
- CRUD operations

```typescript
// ✅ DO: Use httpClient directly for dynamic data
getCustomerList(params: CustomerListOptionalParams): Observable<CustomerList> {
  return this.httpClient.get<CustomerList>(API_ENDPOINT, {
    params: toHttpParams(params),
  });
}

getCustomer(id: number): Observable<CustomerListItem> {
  return this.httpClient.get<CustomerListItem>(`${API_ENDPOINT}/${id}`);
}
```

---

## CRUD Operations Pattern

### Standard CRUD Methods

```typescript
@Injectable({ providedIn: 'root' })
export class CustomersService extends DataServiceBase {
  constructor(httpClient: HttpClient) {
    super(httpClient);
  }

  // READ - List with filters/pagination
  getCustomerList(
    params: CustomerListOptionalParams
  ): Observable<CustomerList> {
    return this.httpClient.get<CustomerList>(API_ENDPOINT, {
      params: toHttpParams(params),
    });
  }

  // READ - Single item
  getCustomer(id: number): Observable<CustomerListItem> {
    return this.httpClient.get<CustomerListItem>(`${API_ENDPOINT}/${id}`);
  }

  // CREATE
  addCustomer(data: AddCustomerForm): Observable<CustomerListItem> {
    return this.httpClient.post<CustomerListItem>(API_ENDPOINT, data);
  }

  // UPDATE - Full update
  updateCustomer(
    id: number,
    data: Partial<CustomerListItem>
  ): Observable<CustomerListItem> {
    return this.httpClient.put<CustomerListItem>(
      `${API_ENDPOINT}/${id}`,
      data
    );
  }

  // UPDATE - Partial update
  patchCustomer(
    id: number,
    data: Partial<CustomerListItem>
  ): Observable<CustomerListItem> {
    return this.httpClient.patch<CustomerListItem>(
      `${API_ENDPOINT}/${id}`,
      data
    );
  }

  // DELETE
  deleteCustomer(id: number): Observable<void> {
    return this.httpClient.delete<void>(`${API_ENDPOINT}/${id}`);
  }
}
```

---

## Query Parameters Pattern

### Using `toHttpParams` Utility

```typescript
import { toHttpParams } from 'src/app/shared/util/http.util';

// Convert object to HttpParams
getCustomerList(params: CustomerListOptionalParams): Observable<CustomerList> {
  return this.httpClient.get<CustomerList>(API_ENDPOINT, {
    params: toHttpParams(params), // Automatically filters undefined/null values
  });
}
```

**Benefits**:
- Filters out `undefined` and `null` values
- Handles nested objects
- Type-safe parameter conversion

---

## Nested Resource Pattern

### Sub-resources

```typescript
// Get sub-resources
getCustomerVessels(
  customerId: number,
  filterParams?: CustomerVesselsFilterParams,
  paginationParams?: PaginatorParams
): Observable<CustomerVesselsList> {
  const params = toHttpParams({
    ...paginationParams,
    ...filterParams,
  });
  
  return this.httpClient.get<CustomerVesselsList>(
    `${API_ENDPOINT}/${customerId}/Vessels`,
    { params }
  );
}

// Create sub-resource
addCustomerVesselPeriod(
  customerId: number,
  vesselImo: number,
  formData: AddCustomerVesselPeriodForm
): Observable<CustomerVesselPeriod> {
  return this.httpClient.post<CustomerVesselPeriod>(
    `${API_ENDPOINT}/${customerId}/Vessels/${vesselImo}/Periods`,
    formData
  );
}

// Update sub-resource
updateCustomerVesselPeriod(
  customerId: number,
  vesselImo: number,
  formData: UpdateCustomerVesselPeriodForm
): Observable<CustomerVesselPeriod> {
  return this.httpClient.put<CustomerVesselPeriod>(
    `${API_ENDPOINT}/${customerId}/Vessels/${vesselImo}/Periods`,
    formData
  );
}

// Delete sub-resource
deleteCustomerVesselPeriod(
  customerId: number,
  vesselImo: number,
  vesselPeriodId: number
): Observable<void> {
  return this.httpClient.delete<void>(
    `${API_ENDPOINT}/${customerId}/Vessels/${vesselImo}/Periods/${vesselPeriodId}`
  );
}
```

---

## Error Handling

### Service-Level Error Handling

**Services should NOT handle errors** - let them propagate to components/effects:

```typescript
// ✅ DO: Let errors propagate
getCustomer(id: number): Observable<CustomerListItem> {
  return this.httpClient.get<CustomerListItem>(`${API_ENDPOINT}/${id}`);
}

// ✖ AVOID: Catching errors in service
getCustomer(id: number): Observable<CustomerListItem> {
  return this.httpClient.get<CustomerListItem>(`${API_ENDPOINT}/${id}`).pipe(
    catchError((err) => {
      // Don't handle here - let component/effect handle
      return throwError(() => err);
    })
  );
}
```

**Error handling responsibility**:
- **Services**: Return observables (errors propagate)
- **Components**: Show user-facing errors (toast messages)
- **Effects**: Handle side-effect errors (retry, logging)

---

## Type Safety

### Generic Types

Always use generic types for HTTP methods:

```typescript
// ✅ DO: Use generic types
getCustomer(id: number): Observable<CustomerListItem> {
  return this.httpClient.get<CustomerListItem>(`${API_ENDPOINT}/${id}`);
}

// ✖ AVOID: Using any
getCustomer(id: number): Observable<any> {
  return this.httpClient.get<any>(`${API_ENDPOINT}/${id}`);
}
```

### Response Types

Define interfaces for all API responses:

```typescript
export interface CustomerList {
  customerList: CustomerListItem[];
  totalItems: number;
}

export interface CustomerListItem {
  id: number;
  description: string;
  isActive: boolean;
  // ... other fields
}
```

---

## Service Organization

### File Structure

```
src/app/<feature>/
├── services/
│   └── <feature>.service.ts
├── models/
│   └── <feature>.model.ts
└── ...
```

### Naming Conventions

- **Service file**: `<feature>.service.ts` (e.g., `customers.service.ts`)
- **Service class**: `<Feature>Service` (e.g., `CustomersService`)
- **API endpoint constant**: `API_ENDPOINT = '/api/<Feature>'`

---

## Best Practices

### ✅ DO

1. **Extend DataServiceBase** for all HTTP services
2. **Use `getStaticData()`** for reference/static data
3. **Use `httpClient` directly** for dynamic data
4. **Define API endpoint constant** at top of service
5. **Use generic types** for all HTTP methods
6. **Use `toHttpParams`** for query parameters
7. **Return observables** - don't subscribe in services
8. **Let errors propagate** - handle in components/effects

### ✖ AVOID

1. **Don't cache dynamic data** - use `getStaticData()` only for static data
2. **Don't handle errors in services** - let them propagate
3. **Don't subscribe in services** - return observables
4. **Don't use `any` types** - define proper interfaces
5. **Don't mutate request/response data** - keep services pure
6. **Don't store state in services** - use NgRx or Signal Stores

---

## Common Patterns

### Pattern 1: Service with Static and Dynamic Data

```typescript
@Injectable({ providedIn: 'root' })
export class CustomersService extends DataServiceBase {
  constructor(httpClient: HttpClient) {
    super(httpClient);
  }

  // Static data - cached
  readonly customerRoles$ = this.getStaticData<IdRoleDescriptionModel[]>(
    `${API_ENDPOINT}/UserRoles`
  );

  // Dynamic data - fresh each time
  getCustomerList(params: CustomerListOptionalParams): Observable<CustomerList> {
    return this.httpClient.get<CustomerList>(API_ENDPOINT, {
      params: toHttpParams(params),
    });
  }
}
```

### Pattern 2: Service with Nested Resources

```typescript
@Injectable({ providedIn: 'root' })
export class CustomersService extends DataServiceBase {
  // Parent resource
  getCustomer(id: number): Observable<CustomerListItem> {
    return this.httpClient.get<CustomerListItem>(`${API_ENDPOINT}/${id}`);
  }

  // Nested resource - list
  getCustomerVessels(
    customerId: number,
    params?: CustomerVesselsFilterParams
  ): Observable<CustomerVesselsList> {
    return this.httpClient.get<CustomerVesselsList>(
      `${API_ENDPOINT}/${customerId}/Vessels`,
      { params: toHttpParams(params) }
    );
  }

  // Nested resource - create
  addCustomerVesselPeriod(
    customerId: number,
    vesselImo: number,
    data: AddCustomerVesselPeriodForm
  ): Observable<CustomerVesselPeriod> {
    return this.httpClient.post<CustomerVesselPeriod>(
      `${API_ENDPOINT}/${customerId}/Vessels/${vesselImo}/Periods`,
      data
    );
  }
}
```

### Pattern 3: Service with Search/Autocomplete

```typescript
@Injectable({ providedIn: 'root' })
export class CustomersService extends DataServiceBase {
  searchCustomers(
    searchTerm: string,
    excludeId?: number
  ): Observable<CustomerListItem[]> {
    const params = toHttpParams({
      search: searchTerm,
      excludeLinkedCustomerId: excludeId,
    });

    return this.httpClient.get<CustomerListItem[]>(API_ENDPOINT, { params });
  }
}
```

---

## Testing Services

### Mocking HTTP Calls

```typescript
import { HttpClientTestingModule } from '@angular/common/http/testing';
import { TestBed } from '@angular/core/testing';
import { HttpTestingController } from '@angular/common/http/testing';
import { CustomersService } from './customers.service';

describe('CustomersService', () => {
  let service: CustomersService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [CustomersService],
    });

    service = TestBed.inject(CustomersService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  it('should get customer list', () => {
    const mockData: CustomerList = {
      customerList: [{ id: 1, description: 'Test' }],
      totalItems: 1,
    };

    service.getCustomerList({}).subscribe((data) => {
      expect(data).toEqual(mockData);
    });

    const req = httpMock.expectOne(`${API_ENDPOINT}?`);
    expect(req.request.method).toBe('GET');
    req.flush(mockData);
  });

  afterEach(() => {
    httpMock.verify();
  });
});
```

---

## Troubleshooting

### Issue: Static data not caching

**Solution**: Ensure you're using `getStaticData()` and not `httpClient.get()` directly.

### Issue: Cached data is stale

**Solution**: `getStaticData()` caches forever. For data that needs refresh, use `httpClient.get()` directly.

### Issue: Multiple HTTP calls for same static data

**Solution**: Ensure all subscribers use the same observable instance (use readonly property, not method).

### Issue: Query parameters not working

**Solution**: Use `toHttpParams()` utility to properly convert objects to HttpParams.

---

**End of Service Base Classes Guide**

