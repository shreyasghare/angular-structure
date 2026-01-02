# Component Base Classes Guide

## Overview

This project uses composable base classes to provide common functionality for components. Base classes are implemented as **factory functions** that return classes, allowing for flexible composition and type safety.

## Architecture Philosophy

- **Composition over Inheritance**: Base classes are composed using factory functions, not deep inheritance chains
- **Type Safety**: All base classes are generic and preserve TypeScript types
- **Reusability**: Base classes provide common patterns without coupling components

---

## Available Base Classes

### 1. `TableComponent`

**Purpose**: Provides table functionality for displaying paginated, filterable, sortable data.

**Location**: `src/app/main/base-classes/table-component-base.ts`

**When to Use**:
- Components that display tabular data
- Components that need pagination, filtering, or sorting
- Components that manage table column configuration

**When NOT to Use**:
- Simple lists without pagination/filtering
- Forms or detail views
- Components that don't display tabular data

#### Type Parameters

```typescript
TableComponent<A, B, C, TBase>
```

- `A`: Type of the list response (must have `totalItems: number`)
- `B`: Type of filter parameters object
- `C`: Type of individual list item
- `TBase`: Optional base class to extend from (for composition)

#### Usage Example

```typescript
import { Component } from '@angular/core';
import { TableComponent } from 'src/app/main/base-classes/table-component-base';
import { CustomerList, CustomerFilterParams, CustomerListItem } from '../models/customers.model';

@Component({
  selector: 'vsp-customer-table',
  templateUrl: './customer-table.component.html',
})
export class CustomerTableComponent extends TableComponent<
  CustomerList,
  CustomerFilterParams,
  CustomerListItem
>() {
  // Component implementation
}
```

#### Provided Properties

**Observables**:
- `recordList$: Observable<A>` - The full list response
- `records$: Observable<C[]>` - Array of records
- `filterParams$: Observable<B>` - Filter parameters observable
- `isFilterActive$: Observable<boolean>` - Whether any filters are active
- `selectedRecords$: Observable<C[]>` - Selected records
- `isAllSelected$: Observable<boolean>` - Whether all records are selected
- `columns$: Observable<TableColumn<C>[]>` - Table columns configuration
- `subColumns$: Observable<TableColumn<C>[]>` - Sub-columns for grouped headers
- `cells$: Observable<TableColumn<C>[]>` - Cell configurations

**State**:
- `paginationParams: BehaviorSubject<PaginatorParams>` - Pagination state
- `paginationParamsSignal` - Signal version of pagination params
- `filterParams: BehaviorSubject<B>` - Filter state
- `filterParamsSignal` - Signal version of filter params
- `selectedRecordsSubject: BehaviorSubject<C[]>` - Selected records state
- `isLoading: boolean` - Loading state
- `isError: boolean` - Error state
- `showFilters: boolean` - Whether filters are visible
- `showAddRecord: boolean` - Whether add record UI is shown

**Constants**:
- `Icon` - Icon enum reference
- `DEFAULT_PAGI_PARAMS` - Default pagination parameters
- `SHORT_DATE_FORMAT` - Date format string
- `PAGE_OPTIONS` - Page size options
- `SKELETON_LOADER_LINE` - Skeleton loader configuration

#### Provided Methods

**Pagination**:
```typescript
changePage(pageNumber: number): void
changePageSize(pageSize: number): void
onNextSet(): void
onPrevSet(): void
```

**Filtering**:
```typescript
updateFilter<T extends keyof B>(filterKey: T, filterValue: B[T]): void
resetFilters(): void
initIsFilterActive(filterParams$: Observable<B>, excludedKeys?: Array<keyof B>): Observable<boolean>
```

**Sorting**:
```typescript
changeSorting(sortBy: string): void
```

**Selection**:
```typescript
addItem(item: TableRowItem<C>): void
removeItem(item: TableRowItem<C>, keys: (keyof C)[]): void
updateAllItems(itemsWithConditions: TableRowItem<C>[], checked: boolean): void
checkUncheckAll(change: MatCheckboxChange, items: TableRowItem<C>[], conditions: TableRowFilterCondition<C>[], item?: TableRowItem<C>, itemKeysToMatch?: (keyof C)[]): void
```

**Table Configuration**:
```typescript
getConfigurableColumns({ columnsConfig, localStorageName, hiddenColumns }): TableColumn<C>[]
processConfigurableColumns(columns: TableColumn<C>[], data: C[]): TableColumn<C>[]
initConfigurableColumns(): void
```

**Utilities**:
```typescript
getFilterParamName(key: keyof B): keyof B
getColumnName(key: keyof C): keyof C
showErrorToast(err: any, message: string): void
```

#### Lifecycle Hooks

**`ngOnInit()`**: Automatically called, initializes filter active state and configurable columns.

#### Implementation Pattern

```typescript
export class CustomerListComponent extends TableComponent<
  CustomerList,
  CustomerFilterParams,
  CustomerListItem
>() implements OnInit {
  ngOnInit(): void {
    super.ngOnInit(); // Call base implementation
    
    // Initialize your data
    this.recordList$ = this.initRecordList(
      this.paginationParams,
      this.filterParams
    );
  }

  protected initRecordList(
    paginationParams: BehaviorSubject<PaginatorParams>,
    filterParams: BehaviorSubject<CustomerFilterParams>
  ): Observable<CustomerList> {
    return combineLatest([paginationParams, filterParams]).pipe(
      switchMap(([pagination, filters]) =>
        this.customerService.getCustomerList({
          ...pagination,
          ...filters,
        })
      )
    );
  }
}
```

---

### 2. `TablePageComponent`

**Purpose**: Extends `TableComponent` with routing integration, query parameter management, and URL synchronization.

**Location**: `src/app/main/base-classes/table-page-component-base.ts`

**When to Use**:
- Page components (route-level components) that display tables
- Components that need URL query parameter synchronization
- Components that need to persist pagination/filter state in URL

**When NOT to Use**:
- Child components within pages
- Modal components with tables
- Components that don't need URL synchronization

#### Type Parameters

```typescript
TablePageComponent<A, B, C, TBase>
```

Same as `TableComponent` - extends it.

#### Usage Example

```typescript
import { Component, inject } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';
import { TablePageComponent } from 'src/app/main/base-classes/table-page-component-base';
import { CustomerList, CustomerFilterParams, CustomerListItem } from '../models/customers.model';

@Component({
  selector: 'vsp-customer-list',
  templateUrl: './customer-list.component.html',
})
export class CustomerListComponent extends TablePageComponent<
  CustomerList,
  CustomerFilterParams,
  CustomerListItem
>() {
  private readonly route = inject(ActivatedRoute);
  private readonly router = inject(Router);

  constructor() {
    super();
    
    // Initialize pagination from query params
    this.paginationParams$ = this.initPaginationParams(
      this.route.queryParamMap
    );
    
    // Initialize filters from query params
    this.filterParams$ = this.initFilterParams(this.route.queryParamMap);
    
    // Initialize data loading
    this.recordList$ = this.initRecordListExt(this.filterParams$, {
      getRecordListFn: (pagination, filters) =>
        this.customerService.getCustomerList({ ...pagination, ...filters }),
      errMsg: 'Error loading customers',
      defaultResult: { customerList: [], totalItems: 0 },
    });
  }

  initFilterParams(
    queryParamMap: Observable<ParamMap>
  ): Observable<CustomerFilterParams> {
    return queryParamMap.pipe(
      map((params) => ({
        filterDescription: params.get('filterDescription') ?? undefined,
        filterIsActive: params.get('filterIsActive') === 'true' ? true : 
                       params.get('filterIsActive') === 'false' ? false : 
                       undefined,
      }))
    );
  }
}
```

#### Additional Properties

- `paginationParams$: Observable<PaginatorParams>` - Observable version of pagination params (synced with URL)
- `toggleExpanded: Subject<any>` - Subject for toggling expanded rows

#### Additional Methods

**Query Parameter Management**:
```typescript
initPaginationParams(queryParamMap: Observable<ParamMap>): Observable<PaginatorParams<C>>
initFilterParamsExt(queryParamMap: Observable<ParamMap>, keys: (keyof B)[]): Observable<B>
updateQueryParams(param: {}, queryParamsHandling?: QueryParamsHandling): void
```

**Filter Updates (with URL sync)**:
```typescript
updateFilterQueryParam<T extends keyof B>(filterKey: T, filterValue: B[T]): void
updateFilterDate<T extends keyof B>(value: DateFilterModel | null, opParamKey: T, startDateParamKey: T, endDateParamKey: T): void
updateFilterNumber<T extends keyof B>(value: NumberFilterModel | null, opParamKey: T, firstNumberParamKey: T, secondNumberParamKey: T): void
```

**Pagination (with URL sync)**:
```typescript
changePage(pageNumber: number): void  // Overrides base, updates URL
changePageSize(pageSize: number): void  // Overrides base, updates URL
changeSorting(sortBy: string): void  // Overrides base, updates URL
resetFilters(): void  // Overrides base, updates URL
```

**Data Loading**:
```typescript
initRecordListExt<PaginatorParams>(
  filterParams$: Observable<B>,
  {
    getRecordListFn,
    errMsg,
    loaderDelay,
    defaultResult
  }
): Observable<A>
```

**Row Management**:
```typescript
tagRowStylesAndExpanded(items: ExpandableTableRowItem<C>[], groupKeys: (keyof C)[]): void
toggleRow(item: ExpandableTableRowItem<C>, groupKey: keyof C, event: Event): void
updateRowsStyle(recordsToggle: ExpandableTableRowItem<C>[]): void
getRowClasses(item: ExpandableTableRowItem<C>): any
getMatIconName(item: ExpandableTableRowItem<C>): string
getGapClass(item: ExpandableTableRowItem<C>): string
```

**Table Layout**:
```typescript
setColumnPositions(columns: ElementRef<any>[]): void
setSubHeadersPositions(headers: ElementRef<any>[], subHeaders: ElementRef<any>[]): void
setCellsPositions(cells: ElementRef<any>[], rowsCount: number): void
setColumnsPositions(headers: ElementRef<any>[], subHeaders: ElementRef<any>[], cells: ElementRef<any>[], rowsCount: number): void
setMaxHeight(tableContainer: ElementRef): void
```

**Dynamic Columns**:
```typescript
getDynamicColumnsById(items: C[], columnMapping: IdNameKeyMapping<C>, id?: number): ColumnData<C> | null
getDynamicColumnNamesById(columnMapping: IdNameKeyMapping<C>, id?: number): string[]
```

#### Key Differences from `TableComponent`

1. **URL Synchronization**: All pagination/filter changes update URL query parameters
2. **Route Integration**: Requires `ActivatedRoute` and `Router` injection
3. **Query Parameter Parsing**: Provides helpers to parse query params into typed objects
4. **Data Loading**: Provides `initRecordListExt` with built-in error handling and loading states

---

### 3. `FormComponent`

**Purpose**: Provides form handling, validation, error management, and form state tracking.

**Location**: `src/app/main/base-classes/form-component-base.ts`

**When to Use**:
- Components with reactive forms
- Components that need form validation and error handling
- Components that need to track form changes and cancellation

**When NOT to Use**:
- Components without forms
- Simple display components
- Components using template-driven forms (use reactive forms)

#### Type Parameters

```typescript
FormComponent<A, TBase>
```

- `A`: Type of the form data model
- `TBase`: Optional base class to extend from

#### Usage Example

```typescript
import { Component, inject } from '@angular/core';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';
import { FormComponent } from 'src/app/main/base-classes/form-component-base';
import { CUSTOMER_FORM_FIELD_LABELS } from '../config/customers.config';
import { CustomerFormData } from '../models/customers.model';

@Component({
  selector: 'vsp-customer-form',
  templateUrl: './customer-form.component.html',
})
export class CustomerFormComponent extends FormComponent<CustomerFormData>(
  CUSTOMER_FORM_FIELD_LABELS
) {
  private readonly fb = inject(FormBuilder);
  private readonly toastMsgSvc = inject(ToastrMessageService);

  form!: FormGroup;

  ngOnInit(): void {
    this.form = this.fb.group({
      description: ['', [Validators.required]],
      isActive: [true],
    });

    // Load existing data if editing
    if (this.customerId) {
      this.loadCustomer();
    }
  }

  onSubmit(): void {
    if (this.form.invalid) {
      this.handleSubmit(); // Shows error toast
      return;
    }

    this.isSubmitting = true;
    this.customerService
      .saveCustomer(this.form.value)
      .subscribe({
        next: () => {
          this.setLastSavedFormValue(); // Track saved state
          this.toastMsgSvc.success('Customer saved');
          this.isSubmitting = false;
        },
        error: (err) => {
          this.handleFormError(err, 'Failed to save customer');
          this.isSubmitting = false;
        },
      });
  }

  onCancel(): void {
    this.cancelEdit(); // Resets form to last saved value
  }
}
```

#### Provided Properties

**Form State**:
- `form!: UntypedFormGroup` - The reactive form group (must be initialized)
- `isSubmitting: boolean` - Whether form is currently submitting
- `lastSavedFormValue: Readonly<A> | null` - Last confirmed saved form value

**Constants**:
- `FORM_FIELD_LABELS` - Field labels for error messages
- `Icon` - Icon enum reference
- `getInnerFormControl` - Utility function to get nested form controls
- `getFormFieldErrorMsg` - Utility function to get error messages

**Computed Properties**:
- `showFormError: boolean` - Whether to show form-level error (computed from form state)

#### Provided Methods

**Form State Management**:
```typescript
setLastSavedFormValue(): void  // Saves current form value as "last saved"
cancelEdit(disableForm?: boolean): void  // Resets form to last saved value
```

**Error Handling**:
```typescript
handleFormError(error: any, message?: string): void  // Handles form submission errors
getFormFieldError(path: string | (string | number)[], fieldName?: string, pluraliseVerb?: boolean): string  // Gets error message for a field
showErrorToast(err: any, message: string): void  // Shows error toast
```

**Form Submission**:
```typescript
handleSubmit(formDir?: FormGroupDirective, otherCondition?: boolean): void  // Validates form and shows error if invalid
```

**Form Control Management**:
```typescript
addControls(controls: { [key: string]: AbstractControl }): void  // Adds controls to form dynamically
removeUnnecessaryControls<T>(keysToKeep: (keyof T)[], optionalKeys: any): void  // Removes controls not in keysToKeep
disableAllControls(): void  // Disables all form controls
```

#### Form Field Labels Configuration

Form field labels are passed to the base class constructor and used for error messages:

```typescript
export const CUSTOMER_FORM_FIELD_LABELS = {
  description: 'Customer Name',
  isActive: 'Active Status',
  email: 'Email Address',
};
```

#### Error Message Pattern

Error messages follow this pattern: `"{Field Label} {Validation Error}"`

Example: `"Customer Name is required"`

---

### 4. `Loadable` Mixin

**Purpose**: Provides loading state management with configurable delay.

**Location**: `src/app/shared/components/loading-indicator/loadable.mixin.ts`

**When to Use**:
- Components that need to show loading indicators
- Components with multiple async operations
- Components that need to track loading state per operation

**When NOT to Use**:
- Components without async operations
- Components that only need simple boolean loading flags

#### Usage Example

```typescript
import { Component } from '@angular/core';
import { Loadable } from 'src/app/shared/components/loading-indicator/loadable.mixin';

@Component({
  selector: 'vsp-example',
  templateUrl: './example.component.html',
})
export class ExampleComponent extends Loadable() {
  loadData(): void {
    this.setIsLoading(true, 'loadData'); // Set loading with ID
    
    this.dataService.getData().subscribe({
      next: (data) => {
        this.data = data;
        this.setIsLoading(false, 'loadData'); // Clear loading
      },
      error: () => {
        this.setIsLoading(false, 'loadData');
      },
    });
  }
}
```

#### Provided Properties

- `isLoading$: Observable<boolean>` - Observable that emits true when any operation is loading
- `_isLoading: BehaviorSubject<Set<any>>` - Internal loading state (Set of operation IDs)

#### Provided Methods

```typescript
setIsLoading(value: boolean, requestId?: any): void
```

**Parameters**:
- `value`: Whether loading is active
- `requestId`: Optional identifier for the operation (allows multiple concurrent operations)

**Behavior**:
- If `requestId` is provided: Adds/removes the ID from the loading set
- If `requestId` is not provided and `value` is false: Clears all loading operations
- Loading indicator shows only if delay has passed (default 500ms)

#### Configuration

```typescript
Loadable(delayInMs?: number, Base?: TBase)
```

- `delayInMs`: Delay before showing loading indicator (default: 500ms)
- `Base`: Optional base class to extend from

---

## Composition Patterns

### Combining Multiple Base Classes

Base classes can be composed by passing one as the base to another:

```typescript
// Compose TablePageComponent with Loadable
export class CustomerListComponent extends TablePageComponent<
  CustomerList,
  CustomerFilterParams,
  CustomerListItem
>(Loadable()) {
  // Now has both table functionality and loading state
}
```

### Combining FormComponent with Other Bases

```typescript
// FormComponent with Loadable
export class CustomerFormComponent extends FormComponent<CustomerFormData>(
  CUSTOMER_FORM_FIELD_LABELS,
  Loadable()
) {
  // Has form functionality and loading state
}
```

---

## Best Practices

### ✅ DO

1. **Call `super.ngOnInit()`** when overriding lifecycle hooks
2. **Initialize form in `ngOnInit()`** for FormComponent
3. **Use query params** for TablePageComponent to persist state
4. **Provide error messages** when calling `handleFormError`
5. **Use operation IDs** with Loadable for multiple concurrent operations
6. **Override `initRecordList`** in TableComponent to provide data loading logic

### ✖ AVOID

1. **Don't skip `super.ngOnInit()`** - base classes may have important initialization
2. **Don't mutate base class state directly** - use provided methods
3. **Don't create deep inheritance chains** - prefer composition
4. **Don't use base classes for simple components** - only when you need the functionality
5. **Don't forget to inject required services** - TablePageComponent needs Router/ActivatedRoute

---

## Common Patterns

### Pattern 1: Table Page with Filters

```typescript
export class CustomerListComponent extends TablePageComponent<
  CustomerList,
  CustomerFilterParams,
  CustomerListItem
>() {
  constructor(
    private route: ActivatedRoute,
    private router: Router,
    private customerService: CustomersService,
    private toastrMsgSvc: ToastrMessageService
  ) {
    super();
    
    this.paginationParams$ = this.initPaginationParams(this.route.queryParamMap);
    this.filterParams$ = this.initFilterParams(this.route.queryParamMap);
    
    this.recordList$ = this.initRecordListExt(this.filterParams$, {
      getRecordListFn: (pagination, filters) =>
        this.customerService.getCustomerList({ ...pagination, ...filters }),
      errMsg: 'Error loading customers',
      defaultResult: { customerList: [], totalItems: 0 },
    });
  }

  initFilterParams(queryParamMap: Observable<ParamMap>): Observable<CustomerFilterParams> {
    return queryParamMap.pipe(
      map((params) => ({
        filterDescription: params.get('filterDescription') ?? undefined,
        filterIsActive: params.get('filterIsActive') === 'true' ? true : 
                       params.get('filterIsActive') === 'false' ? false : 
                       undefined,
      }))
    );
  }

  updateDescriptionFilter(value: string): void {
    this.updateFilterQueryParam('filterDescription', value);
  }
}
```

### Pattern 2: Form with Loading State

```typescript
export class CustomerFormComponent extends FormComponent<CustomerFormData>(
  CUSTOMER_FORM_FIELD_LABELS,
  Loadable()
) {
  form!: FormGroup;

  ngOnInit(): void {
    this.form = this.fb.group({
      description: ['', Validators.required],
    });
  }

  onSubmit(): void {
    if (this.form.invalid) {
      this.handleSubmit();
      return;
    }

    this.setIsLoading(true, 'submit');
    this.customerService.saveCustomer(this.form.value).subscribe({
      next: () => {
        this.setLastSavedFormValue();
        this.setIsLoading(false, 'submit');
      },
      error: (err) => {
        this.handleFormError(err, 'Failed to save');
        this.setIsLoading(false, 'submit');
      },
    });
  }
}
```

---

## Troubleshooting

### Issue: Table not updating when filters change

**Solution**: Ensure `initRecordList` or `initRecordListExt` is properly subscribed to `paginationParams` and `filterParams`.

### Issue: Form errors not showing

**Solution**: Ensure form controls are marked as `touched` or `dirty`, and `FORM_FIELD_LABELS` includes all field names.

### Issue: Loading indicator not showing

**Solution**: Check that `setIsLoading(true)` is called before async operation, and `setIsLoading(false)` is called in both success and error handlers.

### Issue: Query params not syncing

**Solution**: Ensure `Router` and `ActivatedRoute` are injected, and `updateQueryParams` is used instead of direct router navigation.

---

**End of Component Base Classes Guide**

