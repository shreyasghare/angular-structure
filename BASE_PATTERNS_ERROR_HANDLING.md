# Error Handling Patterns Guide

## Overview

This project uses a comprehensive error handling strategy with global error handlers, HTTP error interceptors, and user-facing error messages. Errors are logged to telemetry and displayed to users appropriately.

---

## Error Handling Architecture

### Layers of Error Handling

```
┌─────────────────────────────────────────┐
│  Global Error Handler                   │
│  (Unhandled errors, exceptions)         │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│  HTTP Error Interceptor                 │
│  (HTTP errors, validation errors)       │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│  Component/Service Error Handling       │
│  (Feature-specific errors)              │
└─────────────────────────────────────────┘
```

---

## Global Error Handler

### Location: `src/app/core/services/error-handling.service.ts`

### Implementation

```typescript
import { ErrorHandler, inject, Injectable, Injector } from '@angular/core';
import { SeverityLevel } from '@microsoft/applicationinsights-web';
import { ApplicationInsightsService } from './telemetry.service';

@Injectable()
export class ErrorHandlerService extends ErrorHandler {
  private injector = inject(Injector);

  handleError(error: Error) {
    super.handleError(error);

    const applicationInsightsSvc = this.injector.get(
      ApplicationInsightsService,
    );

    applicationInsightsSvc.trackException({
      error,
      severityLevel: SeverityLevel.Critical,
    });
  }
}
```

### Registration

Registered in `src/main.ts`:

```typescript
import { ErrorHandler } from '@angular/core';
import { ErrorHandlerService } from './app/core/services/error-handling.service';

bootstrapApplication(AppComponent, {
  providers: [
    { provide: ErrorHandler, useClass: ErrorHandlerService },
  ],
});
```

### Responsibilities

- ✅ Catches unhandled errors
- ✅ Logs to Application Insights
- ✅ Prevents application crash
- ✅ Provides error context

---

## HTTP Error Interceptor

### Location: `src/app/core/services/http-request-error.interceptor.ts`

### Implementation

```typescript
import { HttpErrorResponse, HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { SeverityLevel } from '@microsoft/applicationinsights-web';
import { throwError } from 'rxjs';
import { catchError } from 'rxjs/operators';
import { ToastrMessageService } from 'src/app/shared/services/toastr-message.service';
import { ApplicationInsightsService } from './telemetry.service';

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

### Error Response Types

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

function isBadRequestResponse(
  res: HttpErrorResponse,
): res is BadRequestErrorResponse {
  return res.status === 400;
}
```

### Responsibilities

- ✅ Logs all HTTP errors to telemetry
- ✅ Shows user-friendly error messages
- ✅ Handles validation errors (400)
- ✅ Displays field-level errors
- ✅ Re-throws errors for component handling

---

## Error Handling in Services

### Pattern: Let Errors Propagate

Services should **not** handle errors - let them propagate to components/effects:

```typescript
@Injectable({ providedIn: 'root' })
export class CustomersService extends DataServiceBase {
  getCustomer(id: number): Observable<Customer> {
    // ✅ DO: Return observable, let errors propagate
    return this.httpClient.get<Customer>(`${API_ENDPOINT}/${id}`);
  }
}
```

### Pattern: Error Handling in Effects

Handle errors in NgRx Effects:

```typescript
export class CustomerEffects extends BaseEffects {
  loadCustomer$ = createEffect(() =>
    this.actions$.pipe(
      ofType(customerActions.load),
      switchMap(({ id }) =>
        this.customerService.getCustomer(id).pipe(
          map((customer) => customerActions.loadSuccess({ customer })),
          catchError((error) => {
            this.toastrService.error('Failed to load customer');
            return of(customerActions.loadFailure({ error: error.message }));
          }),
        ),
      ),
    ),
  );
}
```

### Pattern: Error Handling in Signal Stores

Handle errors in Signal Store `rxMethod`:

```typescript
export const CustomerStore = signalStore(
  withState(initialState),
  withMethods((store, service = inject(CustomersService)) => ({
    loadCustomer: rxMethod<{ id: number }>(
      pipe(
        switchMap(({ id }) =>
          service.getCustomer(id).pipe(
            tapResponse({
              next: (customer) =>
                patchState(store, { customer }),
              error: ({ error }) => {
                toastMsgSvc.error('Failed to load customer');
                patchState(store, { error: error.message });
              },
            }),
          ),
        ),
      ),
    ),
  })),
);
```

---

## Error Handling in Components

### Pattern: Handle Errors in Subscribe

```typescript
export class CustomerComponent {
  loadCustomer(id: number): void {
    this.customerService.getCustomer(id).subscribe({
      next: (customer) => {
        this.customer = customer;
      },
      error: (error) => {
        this.toastrService.error('Failed to load customer');
        console.error('Error loading customer:', error);
      },
    });
  }
}
```

### Pattern: Use Async Pipe with Error Handling

```typescript
export class CustomerComponent {
  readonly customer$ = this.customerService.getCustomer(this.id).pipe(
    catchError((error) => {
      this.toastrService.error('Failed to load customer');
      return of(null);
    }),
  );
}
```

**Template**:
```html
@if (customer$ | async; as customer) {
  <div>{{ customer.name }}</div>
}
```

---

## Error Message Patterns

### User-Facing Error Messages

**Location**: `src/app/shared/configs/text.config.ts`

```typescript
export const AppText = {
  Customers: {
    Customers: {
      CustomerDeleted: 'Customer deleted successfully',
      CustomersListRetrievalErrorMessage: 'Failed to load customers',
      CustomerTagsRetrievalErrorMessage: 'Failed to load customer tags',
    },
  },
};
```

### Using Error Messages

```typescript
// In services/effects/components
this.toastrService.error(AppText.Customers.Customers.CustomersListRetrievalErrorMessage);
```

---

## Error Types

### HTTP Error Status Codes

| Status | Meaning | Handling |
|--------|---------|----------|
| 400 | Bad Request | Show validation errors |
| 401 | Unauthorized | Redirect to login |
| 403 | Forbidden | Show access denied message |
| 404 | Not Found | Show not found message |
| 500 | Server Error | Log to telemetry, show generic error |
| 503 | Service Unavailable | Show service unavailable message |

### Error Handling by Status

```typescript
catchError((error: HttpErrorResponse) => {
  switch (error.status) {
    case 400:
      // Validation errors - show field errors
      this.handleValidationErrors(error);
      break;
    case 401:
      // Unauthorized - redirect to login
      this.authService.logout();
      break;
    case 403:
      // Forbidden - show access denied
      this.toastrService.error('Access denied');
      break;
    case 404:
      // Not found - show not found message
      this.toastrService.error('Resource not found');
      break;
    case 500:
      // Server error - log and show generic message
      this.toastrService.error('Server error. Please try again later.');
      break;
    default:
      // Generic error
      this.toastrService.error('An error occurred');
  }
  return throwError(() => error);
})
```

---

## Telemetry Integration

### Logging Errors to Application Insights

```typescript
import { ApplicationInsightsService } from './telemetry.service';
import { SeverityLevel } from '@microsoft/applicationinsights-web';

// In interceptor or service
applicationInsightsService.trackException({
  error: error,
  severityLevel: SeverityLevel.Error,
});
```

### Severity Levels

- **Critical**: Unhandled exceptions, application crashes
- **Error**: HTTP errors, handled exceptions
- **Warning**: Recoverable errors, deprecation warnings
- **Information**: General information

---

## Best Practices

### ✅ DO

1. **Let errors propagate** - Don't catch in services unless necessary
2. **Handle errors at boundaries** - Components, effects, interceptors
3. **Show user-friendly messages** - Use text config for messages
4. **Log to telemetry** - All errors should be logged
5. **Handle validation errors** - Show field-level errors
6. **Use typed errors** - Define error interfaces
7. **Provide error context** - Include relevant information

### ✖ AVOID

1. **Don't swallow errors** - Always handle or rethrow
2. **Don't show technical errors** - Show user-friendly messages
3. **Don't log sensitive data** - Exclude passwords, tokens
4. **Don't ignore errors** - Always handle appropriately
5. **Don't catch and do nothing** - At least log the error
6. **Don't use `any` for errors** - Type error objects

---

## Error Recovery Patterns

### Pattern 1: Retry on Failure

```typescript
import { retry, catchError } from 'rxjs/operators';

this.httpClient.get('/api/data').pipe(
  retry({
    count: 3,
    delay: 1000,
  }),
  catchError((error) => {
    this.toastrService.error('Failed to load data after retries');
    return throwError(() => error);
  }),
);
```

### Pattern 2: Fallback Value

```typescript
import { catchError, of } from 'rxjs';

this.httpClient.get<Data[]>('/api/data').pipe(
  catchError((error) => {
    console.error('Error loading data:', error);
    return of([]); // Return empty array as fallback
  }),
);
```

### Pattern 3: Conditional Error Handling

```typescript
catchError((error) => {
  if (error.status === 404) {
    // Handle not found
    return of(null);
  } else {
    // Re-throw other errors
    return throwError(() => error);
  }
})
```

---

## Testing Error Handling

### Testing Error Interceptor

```typescript
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { httpRequestErrorInterceptor } from './http-request-error.interceptor';

describe('HttpRequestErrorInterceptor', () => {
  let httpMock: HttpTestingController;
  let httpClient: HttpClient;
  let toastrService: ToastrMessageService;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideHttpClient(withInterceptors([httpRequestErrorInterceptor])),
        provideHttpClientTesting(),
        ToastrMessageService,
      ],
    });

    httpMock = TestBed.inject(HttpTestingController);
    httpClient = TestBed.inject(HttpClient);
    toastrService = TestBed.inject(ToastrMessageService);
  });

  it('should handle 400 errors', () => {
    const errorSpy = jest.spyOn(toastrService, 'error');

    httpClient.get('/api/test').subscribe({
      error: () => {},
    });

    const req = httpMock.expectOne('/api/test');
    req.flush(
      { errors: { name: ['Name is required'] } },
      { status: 400, statusText: 'Bad Request' },
    );

    expect(errorSpy).toHaveBeenCalledWith('Name is required');
  });
});
```

### Testing Service Error Handling

```typescript
describe('CustomersService', () => {
  it('should propagate errors', (done) => {
    service.getCustomer(1).subscribe({
      error: (error) => {
        expect(error.status).toBe(404);
        done();
      },
    });

    const req = httpMock.expectOne('/api/Customers/1');
    req.flush('Not found', { status: 404, statusText: 'Not Found' });
  });
});
```

---

## Troubleshooting

### Issue: Errors not being logged

**Solution**: Check ErrorHandler registration, ensure ApplicationInsightsService is injected.

### Issue: Error messages not showing

**Solution**: Check ToastrMessageService is injected, ensure error interceptor is registered.

### Issue: Errors being swallowed

**Solution**: Ensure errors are re-thrown with `throwError(() => error)`.

### Issue: Too many error messages

**Solution**: Check error interceptor logic, ensure not duplicating error handling.

---

**End of Error Handling Patterns Guide**

