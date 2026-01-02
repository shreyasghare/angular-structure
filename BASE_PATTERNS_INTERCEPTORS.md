# HTTP Interceptors Patterns Guide

## Overview

This project uses Angular's functional HTTP interceptors to handle authentication, error handling, request transformation, and feature-specific concerns. All interceptors are registered at the application root level.

---

## Interceptor Registration

### Root-Level Registration

Interceptors are registered in `src/main.ts` using `provideHttpClient` with `withInterceptors`:

```typescript
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { httpRequestInterceptor } from './app/core/services/http-request.interceptor';
import { httpRequestErrorInterceptor } from './app/core/services/http-request-error.interceptor';
import { VesselHttpInterceptor } from './app/core/services/vessel-http.interceptor';
import { EndDateHttpInterceptor } from './app/core/services/end-date-http.interceptor';

bootstrapApplication(AppComponent, {
  providers: [
    provideHttpClient(
      withInterceptors([
        httpRequestInterceptor,        // 1. Auth & token handling
        httpRequestErrorInterceptor,    // 2. Error handling
        VesselHttpInterceptor,          // 3. Feature-specific
        EndDateHttpInterceptor,        // 4. Request transformation
      ]),
    ),
  ],
});
```

### Interceptor Execution Order

Interceptors execute in the order they are registered:
1. **Request phase**: Last interceptor → First interceptor → HTTP call
2. **Response phase**: HTTP call → First interceptor → Last interceptor

**Important**: Order matters! Place error handling interceptors after request interceptors.

---

## Functional Interceptor Pattern

### Basic Structure

All interceptors use Angular's functional interceptor pattern:

```typescript
import { HttpEvent, HttpHandlerFn, HttpInterceptorFn, HttpRequest } from '@angular/common/http';
import { inject } from '@angular/core';
import { Observable } from 'rxjs';

export const myInterceptor: HttpInterceptorFn = (
  request: HttpRequest<unknown>,
  next: HttpHandlerFn,
): Observable<HttpEvent<unknown>> => {
  // Use inject() to get services
  const service = inject(MyService);
  
  // Transform request if needed
  const cloned = request.clone({
    headers: request.headers.set('Custom-Header', 'value'),
  });
  
  // Call next() to continue the chain
  return next(cloned);
};
```

### Key Points

- ✅ Use `inject()` for dependency injection
- ✅ Use `request.clone()` to modify requests (immutable)
- ✅ Always call `next()` to continue the interceptor chain
- ✅ Return `Observable<HttpEvent<unknown>>`

---

## Core Interceptors

### 1. HTTP Request Interceptor

**Purpose**: Handles authentication tokens, token refresh, and telemetry tracking.

**Location**: `src/app/core/services/http-request.interceptor.ts`

**Responsibilities**:
- Adds `Authorization` header with Bearer token
- Handles token expiration and refresh
- Tracks POST/PUT requests in Application Insights
- Handles 401 errors (session expired)

**Key Features**:

```typescript
export const httpRequestInterceptor: HttpInterceptorFn = (
  request: HttpRequest<unknown>,
  next: HttpHandlerFn,
): Observable<HttpEvent<unknown>> => {
  const authSvc = inject(AuthService);
  const applicationInsightsService = inject(ApplicationInsightsService);

  // Skip non-API calls
  if (!request.url.startsWith('/api/')) {
    return next(request);
  }

  // Handle token refresh if expired
  if (authSvc.isTokenExpired(token)) {
    return authSvc.refreshToken().pipe(
      mergeMap(() => {
        token = authSvc.token as string;
        return setTokenAndHandleRequest(request, token, next, ...);
      }),
    );
  }

  // Add token and track request
  const cloned = request.clone({
    headers: request.headers.set('Authorization', 'Bearer ' + token),
  });

  // Track POST/PUT requests
  if (cloned.method === 'POST' || cloned.method === 'PUT') {
    applicationInsightsService.trackEvent({
      name: cloned.method,
      properties: { request: JSON.stringify({ body: cloned.body }) },
    });
  }

  return next(cloned);
};
```

**When to Modify**:
- Token refresh logic changes
- Authentication flow changes
- Telemetry tracking requirements change

---

### 2. HTTP Request Error Interceptor

**Purpose**: Global error handling, logging, and user-facing error messages.

**Location**: `src/app/core/services/http-request-error.interceptor.ts`

**Responsibilities**:
- Logs all HTTP errors to Application Insights
- Shows user-friendly error messages for 400 (Bad Request) errors
- Handles validation error responses (multiple field errors)

**Key Features**:

```typescript
export const httpRequestErrorInterceptor: HttpInterceptorFn = (
  request: HttpRequest<unknown>,
  next: HttpHandlerFn,
): Observable<HttpEvent<unknown>> => {
  const toastSvc = inject(ToastrMessageService);
  const applicationInsightsService = inject(ApplicationInsightsService);

  return next(request).pipe(
    catchError((res: HttpErrorResponse) => {
      // Log to telemetry
      applicationInsightsService.trackException({
        error: res,
        severityLevel: SeverityLevel.Error,
      });

      // Handle validation errors (400)
      if (isBadRequestResponse(res)) {
        if (typeof res.error === 'string') {
          toastSvc.error(res.error);
        } else if (res.error?.errors) {
          // Show all validation errors
          for (const prop in res.error.errors) {
            res.error.errors[prop].forEach((error) => toastSvc.error(error));
          }
        }
      }

      return throwError(() => res);
    }),
  );
};
```

**Error Response Types**:

```typescript
interface BadRequestErrorResponse extends HttpErrorResponse {
  error: {
    errors?: { [prop: string]: string[] };  // Field-level errors
    status: 400;
    title: string;
    traceId: string;
    type: string;
  } | null;
  status: 400;
}
```

**When to Modify**:
- Error message display requirements change
- New error response formats from API
- Telemetry logging requirements change

---

### 3. Vessel HTTP Interceptor

**Purpose**: Feature-specific interceptor for vessel-related HTTP calls.

**Location**: `src/app/core/services/vessel-http.interceptor.ts`

**Responsibilities**:
- Tracks vessel PUT requests
- Emits events for vessel HTTP calls
- Feature-specific request handling

**Key Features**:

```typescript
export const VesselHttpInterceptor: HttpInterceptorFn = (
  request: HttpRequest<unknown>,
  next: HttpHandlerFn,
): Observable<HttpEvent<unknown>> => {
  const vesselEvents = inject(VesselHttpEventsService);

  // Only intercept vessel PUT requests
  if (
    request.url.toLowerCase().includes('/vessels') &&
    request.method === 'PUT'
  ) {
    return next(request).pipe(
      tap({
        next: () => {
          vesselEvents.vesselHttpCalled$.next({
            method: request.method,
            url: request.url,
          });
        },
        error: () => {
          console.error('Error in VesselHttpInterceptor');
        },
      }),
    );
  }

  return next(request);
};
```

**When to Create Feature-Specific Interceptors**:
- Feature needs to track specific HTTP calls
- Feature needs request/response transformation
- Feature needs custom error handling

**Pattern**: Check URL or headers, then apply feature-specific logic.

---

### 4. End Date HTTP Interceptor

**Purpose**: Transforms date parameters in HTTP requests (end dates +1 day, start dates normalized).

**Location**: `src/app/core/services/end-date-http.interceptor.ts`

**Responsibilities**:
- Increments end date parameters by 1 day
- Normalizes start date parameters to start of day (T00:00:00)
- Supports skipping via `HttpContextToken`

**Key Features**:

```typescript
export const SKIP_END_DATE_INTERCEPTOR = new HttpContextToken<boolean>(
  () => false,
);

export const EndDateHttpInterceptor: HttpInterceptorFn = (
  req: HttpRequest<unknown>,
  next: HttpHandlerFn,
): Observable<HttpEvent<unknown>> => {
  let params = req.params;

  // Skip if context token is set
  const skipInterceptor = req.context.get(SKIP_END_DATE_INTERCEPTOR);
  if (skipInterceptor) {
    return next(req);
  }

  // Apply transformations
  params = incrementEndDateIfExists(params);  // enddate +1 day
  params = incrementEndDateIfExists(params, 'maxdate', 'enddate');
  params = incrementEndDateIfExists(params, 'todate', 'enddate');
  
  params = adjustStartDateIfExists(params);   // startdate T00:00:00
  params = adjustStartDateIfExists(params, 'mindate', 'startdate');
  params = adjustStartDateIfExists(params, 'fromdate', 'startdate');

  return next(req.clone({ params }));
};
```

**Skipping the Interceptor**:

```typescript
import { HttpContext } from '@angular/common/http';
import { SKIP_END_DATE_INTERCEPTOR } from './end-date-http.interceptor';

// Skip interceptor for specific request
const context = new HttpContext().set(SKIP_END_DATE_INTERCEPTOR, true);

this.httpClient.get('/api/data', { context });
```

**When to Use**:
- API requires date transformations
- Backend expects specific date formats
- Date range queries need normalization

---

## Creating New Interceptors

### When to Create an Interceptor

Create an interceptor when you need to:
- ✅ Add headers to all requests (or specific requests)
- ✅ Transform request/response data globally
- ✅ Handle errors globally
- ✅ Track/log HTTP calls
- ✅ Add authentication tokens
- ✅ Retry failed requests
- ✅ Add loading indicators

**Don't create an interceptor for**:
- ✖ Feature-specific logic (use services)
- ✖ One-off request modifications (modify in service)
- ✖ Complex business logic (use services/effects)

### Step-by-Step Guide

#### 1. Create Interceptor File

**Location**: `src/app/core/services/<name>.interceptor.ts`

```typescript
import { HttpEvent, HttpHandlerFn, HttpInterceptorFn, HttpRequest } from '@angular/common/http';
import { inject } from '@angular/core';
import { Observable } from 'rxjs';

export const myInterceptor: HttpInterceptorFn = (
  request: HttpRequest<unknown>,
  next: HttpHandlerFn,
): Observable<HttpEvent<unknown>> => {
  const service = inject(MyService);
  
  // Your logic here
  
  return next(request);
};
```

#### 2. Register in main.ts

```typescript
import { myInterceptor } from './app/core/services/my.interceptor';

provideHttpClient(
  withInterceptors([
    httpRequestInterceptor,
    httpRequestErrorInterceptor,
    myInterceptor,  // Add here
    // ... other interceptors
  ]),
),
```

#### 3. Test the Interceptor

```typescript
import { TestBed } from '@angular/core/testing';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { myInterceptor } from './my.interceptor';

describe('MyInterceptor', () => {
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideHttpClient(withInterceptors([myInterceptor])),
        provideHttpClientTesting(),
      ],
    });
    httpMock = TestBed.inject(HttpTestingController);
  });

  it('should add custom header', () => {
    // Test implementation
  });
});
```

---

## Common Patterns

### Pattern 1: Conditional Interception

```typescript
export const conditionalInterceptor: HttpInterceptorFn = (
  request: HttpRequest<unknown>,
  next: HttpHandlerFn,
): Observable<HttpEvent<unknown>> => {
  // Only intercept specific URLs
  if (!request.url.includes('/api/specific')) {
    return next(request);
  }

  // Apply transformation
  const cloned = request.clone({
    headers: request.headers.set('X-Custom', 'value'),
  });

  return next(cloned);
};
```

### Pattern 2: Request Transformation

```typescript
export const transformInterceptor: HttpInterceptorFn = (
  request: HttpRequest<unknown>,
  next: HttpHandlerFn,
): Observable<HttpEvent<unknown>> => {
  // Transform request body
  if (request.body) {
    const transformedBody = transformData(request.body);
    const cloned = request.clone({ body: transformedBody });
    return next(cloned);
  }

  return next(request);
};
```

### Pattern 3: Response Transformation

```typescript
import { map } from 'rxjs/operators';

export const responseTransformInterceptor: HttpInterceptorFn = (
  request: HttpRequest<unknown>,
  next: HttpHandlerFn,
): Observable<HttpEvent<unknown>> => {
  return next(request).pipe(
    map((event) => {
      if (event instanceof HttpResponse) {
        return event.clone({
          body: transformResponse(event.body),
        });
      }
      return event;
    }),
  );
};
```

### Pattern 4: Error Retry

```typescript
import { retry, catchError } from 'rxjs/operators';
import { throwError } from 'rxjs';

export const retryInterceptor: HttpInterceptorFn = (
  request: HttpRequest<unknown>,
  next: HttpHandlerFn,
): Observable<HttpEvent<unknown>> => {
  return next(request).pipe(
    retry({
      count: 3,
      delay: 1000,
    }),
    catchError((error) => {
      // Handle retry exhaustion
      return throwError(() => error);
    }),
  );
};
```

### Pattern 5: Loading Indicator

```typescript
export const loadingInterceptor: HttpInterceptorFn = (
  request: HttpRequest<unknown>,
  next: HttpHandlerFn,
): Observable<HttpEvent<unknown>> => {
  const loadingService = inject(LoadingIndicatorService);

  // Show loading
  loadingService.show();

  return next(request).pipe(
    finalize(() => {
      // Hide loading
      loadingService.hide();
    }),
  );
};
```

### Pattern 6: Skip Interceptor with Context Token

```typescript
export const SKIP_MY_INTERCEPTOR = new HttpContextToken<boolean>(() => false);

export const myInterceptor: HttpInterceptorFn = (
  request: HttpRequest<unknown>,
  next: HttpHandlerFn,
): Observable<HttpEvent<unknown>> => {
  if (request.context.get(SKIP_MY_INTERCEPTOR)) {
    return next(request);
  }

  // Apply interceptor logic
  return next(request);
};

// Usage
const context = new HttpContext().set(SKIP_MY_INTERCEPTOR, true);
this.httpClient.get('/api/data', { context });
```

---

## Best Practices

### ✅ DO

1. **Use functional interceptors** - Modern Angular pattern
2. **Use `inject()` for DI** - Works in functional interceptors
3. **Clone requests immutably** - Use `request.clone()`
4. **Handle errors properly** - Use `catchError` and `throwError`
5. **Skip non-API calls** - Check URL before processing
6. **Use context tokens** - For conditional skipping
7. **Track telemetry** - Log important requests/responses
8. **Keep interceptors focused** - One responsibility per interceptor

### ✖ AVOID

1. **Don't mutate requests** - Always clone
2. **Don't subscribe in interceptors** - Return observables
3. **Don't put business logic** - Keep interceptors thin
4. **Don't create too many interceptors** - Consolidate when possible
5. **Don't ignore errors** - Always handle or rethrow
6. **Don't block the chain** - Always call `next()`
7. **Don't use class-based interceptors** - Use functional pattern

---

## Testing Interceptors

### Basic Test Structure

```typescript
import { TestBed } from '@angular/core/testing';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { myInterceptor } from './my.interceptor';

describe('MyInterceptor', () => {
  let httpMock: HttpTestingController;
  let httpClient: HttpClient;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideHttpClient(withInterceptors([myInterceptor])),
        provideHttpClientTesting(),
      ],
    });

    httpMock = TestBed.inject(HttpTestingController);
    httpClient = TestBed.inject(HttpClient);
  });

  afterEach(() => {
    httpMock.verify();
  });

  it('should add custom header', () => {
    httpClient.get('/api/test').subscribe();

    const req = httpMock.expectOne('/api/test');
    expect(req.request.headers.has('X-Custom')).toBeTruthy();
  });
});
```

### Testing Error Handling

```typescript
it('should handle errors', () => {
  httpClient.get('/api/test').subscribe({
    error: (error) => {
      expect(error.status).toBe(500);
    },
  });

  const req = httpMock.expectOne('/api/test');
  req.flush('Error', { status: 500, statusText: 'Server Error' });
});
```

---

## Troubleshooting

### Issue: Interceptor not running

**Solution**: Check interceptor registration order in `main.ts`, ensure it's in `withInterceptors` array.

### Issue: Request modified incorrectly

**Solution**: Ensure using `request.clone()` instead of mutating the request directly.

### Issue: Infinite loop in token refresh

**Solution**: Exclude refresh token endpoint from interceptor logic.

### Issue: Interceptor runs for static assets

**Solution**: Add URL check at the start of interceptor:

```typescript
if (!request.url.startsWith('/api/')) {
  return next(request);
}
```

---

## Interceptor Execution Flow

```
Request Flow:
┌─────────────────────────────────────────┐
│ HTTP Request                            │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│ EndDateHttpInterceptor                   │
│ (Last registered)                       │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│ VesselHttpInterceptor                   │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│ httpRequestErrorInterceptor              │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│ httpRequestInterceptor                  │
│ (First registered)                      │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│ HTTP Call                               │
└─────────────────────────────────────────┘

Response Flow (reverse order):
HTTP Call → httpRequestInterceptor → httpRequestErrorInterceptor → ...
```

---

**End of HTTP Interceptors Patterns Guide**

