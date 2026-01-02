# Directives Patterns Guide

## Overview

This project uses Angular standalone directives to extend HTML elements with reusable behavior. Directives provide a way to add functionality to elements without creating full components.

---

## When to Use Directives vs Components

### Use Directives When:
- ✅ Adding behavior to existing elements (input validation, event handling)
- ✅ Manipulating DOM attributes/styles
- ✅ Creating reusable UI behaviors (autosize, tooltip, resize)
- ✅ Form input enhancements (number formatting, integer-only)
- ✅ Simple DOM manipulation

### Use Components When:
- ✅ Creating new UI elements with templates
- ✅ Complex logic with multiple responsibilities
- ✅ Need template with multiple elements
- ✅ Creating reusable UI blocks

---

## Directive Structure

### Basic Standalone Directive

```typescript
import { Directive, ElementRef, HostListener, Input } from '@angular/core';

@Directive({
  selector: '[vspMyDirective]',
  standalone: true,
})
export class MyDirective {
  @Input() vspMyDirective?: boolean;

  constructor(private elRef: ElementRef) {}

  @HostListener('click', ['$event'])
  onClick(event: Event): void {
    // Handle click
  }
}
```

### Key Points

- ✅ Always use `standalone: true`
- ✅ Use `vsp` prefix for selector (e.g., `[vspMyDirective]`)
- ✅ Use `ElementRef` to access host element
- ✅ Use `@HostListener` for DOM events
- ✅ Use `@Input()` for configuration

---

## Directive Patterns

### Pattern 1: Input Validation Directive

**Example**: `OnlyIntegerDirective`

```typescript
import { Directive, ElementRef, HostListener, Input } from '@angular/core';

@Directive({
  selector: '[vspOnlyInteger]',
  standalone: true,
})
export class OnlyIntegerDirective {
  constructor(private elRef: ElementRef) {}
  
  @Input() vspOnlyInteger?: boolean;

  @HostListener('input', ['$event'])
  onInputChange(event: Event): void {
    if (!this.vspOnlyInteger) {
      return;
    }
    
    const initialValue = this.elRef.nativeElement.value;
    if (typeof +initialValue !== 'number') {
      return;
    }
    
    this.elRef.nativeElement.value = Math.round(initialValue);
    if (initialValue !== this.elRef.nativeElement.value) {
      event.stopPropagation();
    }
  }
}
```

**Usage**:
```html
<input [vspOnlyInteger]="true" type="number" />
```

**Key Features**:
- Validates input on `input` event
- Modifies element value directly
- Stops event propagation if value changed

---

### Pattern 2: Form Integration Directive

**Example**: `FormInputNumberDirective`

```typescript
import { Directive, ElementRef, HostListener, Input, OnInit } from '@angular/core';
import { UntypedFormControl } from '@angular/forms';
import { combineLatest } from 'rxjs';
import { distinctUntilChanged, filter, startWith } from 'rxjs/operators';

@Directive({
  selector: '[vspFormNumberInput]',
  standalone: true,
})
export class FormInputNumberDirective implements OnInit {
  @Input() vspFormNumberInput = NUMBER_FORMATS.general;
  @Input() formControl!: UntypedFormControl;

  constructor(
    private el: ElementRef<HTMLInputElement>,
    @Inject(LOCALE_ID) private locale: string,
  ) {}

  ngOnInit(): void {
    combineLatest([
      this.formControl.statusChanges,
      this.formControl.valueChanges,
    ])
      .pipe(
        startWith([this.formControl.status, this.formControl.value]),
        filter(([status]) => ['DISABLED', 'VALID'].includes(status)),
        distinctUntilChanged(),
      )
      .subscribe(([status]) => {
        if (status === 'DISABLED') {
          this.el.nativeElement.type = 'text';
          if (this.formControl.value) {
            this.el.nativeElement.value = this.getFormattedNumber(
              this.formControl.value,
            );
          }
        } else if (this.el.nativeElement.type !== 'number') {
          this.el.nativeElement.type = 'number';
          if (this.formControl.value) {
            this.el.nativeElement.valueAsNumber = parseFloat(
              this.formControl.value,
            );
          }
        }
      });
  }

  @HostListener('blur', ['$event.target.value'])
  onBlur(value: number): void {
    if (this.formControl.disabled) {
      this.el.nativeElement.value = this.getFormattedNumber(value);
    }
  }

  @HostListener('focus')
  onFocus(): void {
    this.el.nativeElement.value = this.formControl.value;
  }

  private getFormattedNumber(value: number): string {
    if (!value) {
      return '';
    }
    return formatNumber(value, this.locale, this.vspFormNumberInput);
  }
}
```

**Usage**:
```html
<input 
  [vspFormNumberInput]="NUMBER_FORMATS.currency"
  [formControl]="amountControl" 
/>
```

**Key Features**:
- Integrates with reactive forms
- Formats numbers based on form control state
- Handles focus/blur events
- Uses RxJS for reactive updates

---

### Pattern 3: DOM Manipulation Directive

**Example**: `AutosizeDirective`

```typescript
import { Directive, ElementRef, HostListener, Input, OnDestroy } from '@angular/core';
import { debounce } from 'lodash';

@Directive({
  selector: '[vspAutosize]',
  standalone: true,
})
export class AutosizeDirective implements OnDestroy {
  @Input() minRows!: number;
  @Input() maxRows!: number;
  @Input() onlyGrow = false;

  private textAreaEl!: HTMLTextAreaElement;
  private windowResizeHandler!: () => void;

  constructor(
    public element: ElementRef,
    private zone: NgZone,
  ) {
    if (this.element.nativeElement.tagName !== 'TEXTAREA') {
      this._findNestedTextArea();
    } else {
      this.textAreaEl = this.element.nativeElement;
      this.textAreaEl.style.overflow = 'hidden';
      this._onTextAreaFound();
    }
  }

  ngOnDestroy(): void {
    if (this.windowResizeHandler) {
      window.removeEventListener('resize', this.windowResizeHandler, false);
    }
  }

  @HostListener('input', ['$event.target'])
  onInput(textArea: HTMLTextAreaElement): void {
    this.adjust();
  }

  private adjust(): void {
    // Calculate height based on content
    // Apply min/max constraints
    // Update element height
  }
}
```

**Usage**:
```html
<textarea 
  [vspAutosize] 
  [minRows]="3" 
  [maxRows]="10"
></textarea>
```

**Key Features**:
- Manipulates DOM directly
- Handles window resize events
- Cleans up event listeners in `ngOnDestroy`
- Uses `NgZone` for performance

---

### Pattern 4: Event Handling Directive

**Example**: `ResizeDirective`

```typescript
import { Directive, EventEmitter, HostListener, Input, Output } from '@angular/core';

@Directive({
  selector: '[vspResize]',
  standalone: true,
})
export class ResizeDirective {
  oldY = 0;
  isGrabbing = false;

  @Input() height!: number;
  @Input() minHeight?: number;
  @Input() position: 'top' | 'bottom' = 'bottom';

  @Output() heightChange = new EventEmitter<number>();

  @HostListener('document:mousemove', ['$event'])
  onMouseMove(event: MouseEvent): void {
    if (!this.isGrabbing) {
      return;
    }

    if (this.position === 'bottom') {
      this.height -= event.clientY - this.oldY;
    } else {
      this.height += event.clientY - this.oldY;
    }

    if (this.minHeight && this.height < this.minHeight) {
      this.height = this.minHeight;
    }

    this.heightChange.emit(this.height);
    this.oldY = event.clientY;
  }

  @HostListener('mousedown', ['$event'])
  onMouseDown(event: MouseEvent): void {
    this.isGrabbing = true;
    this.oldY = event.clientY;
  }

  @HostListener('document:mouseup', ['$event'])
  onMouseUp(): void {
    this.stopGrabbing();
  }

  private stopGrabbing(): void {
    this.isGrabbing = false;
  }
}
```

**Usage**:
```html
<div 
  [vspResize] 
  [height]="panelHeight"
  [minHeight]="200"
  position="bottom"
  (heightChange)="onHeightChange($event)"
></div>
```

**Key Features**:
- Listens to document-level events
- Emits custom events via `@Output()`
- Tracks state (isGrabbing)
- Handles mouse drag operations

---

### Pattern 5: Complex Overlay Directive

**Example**: `TooltipDirective`

```typescript
import { Directive, ElementRef, HostListener, Input, OnDestroy, OnInit } from '@angular/core';
import { Overlay, OverlayRef } from '@angular/cdk/overlay';
import { ComponentPortal, TemplatePortal } from '@angular/cdk/portal';

@Directive({
  selector: '[vspTooltip]',
  standalone: true,
})
export class TooltipDirective implements OnInit, OnDestroy {
  @Input('vspTooltip') htmlContent?: string | TemplateRef<any> | ComponentType<any>;
  @Input() tooltipContext?: Record<string, any>;
  @Input() tooltipPosition: TooltipPosition = TooltipPosition.BOTTOM;

  private _overlayRef?: OverlayRef;
  private subscriptions: Subscription[] = [];

  constructor(
    private elementRef: ElementRef,
    private overlay: Overlay,
    private viewContainerRef: ViewContainerRef,
  ) {}

  ngOnInit(): void {
    if (this.htmlContent instanceof TemplateRef || this.htmlContent instanceof ComponentPortal) {
      const position = this.overlayPositionBuilder
        .flexibleConnectedTo(this.elementRef)
        .withPositions(this.getOverlayPositions());

      this._overlayRef = this.overlay.create({
        positionStrategy: position,
        scrollStrategy: this.overlay.scrollStrategies.close(),
      });
    }
  }

  ngOnDestroy(): void {
    this.subscriptions.forEach((subscription) => subscription.unsubscribe());
    if (this._overlayRef) {
      this._overlayRef.dispose();
    }
  }

  @HostListener('mouseenter')
  _show(): void {
    if (this.htmlContent instanceof TemplateRef) {
      const containerPortal = new TemplatePortal(
        this.htmlContent,
        this.viewContainerRef,
        this.tooltipContext,
      );
      this._overlayRef?.attach(containerPortal);
    }
  }
}
```

**Usage**:
```html
<div [vspTooltip]="tooltipTemplate" [tooltipContext]="{ data: item }">
  Hover me
</div>
```

**Key Features**:
- Uses Angular CDK Overlay
- Supports string, TemplateRef, or Component
- Manages overlay lifecycle
- Handles positioning and animations

---

## Available Directives

### Form Directives

1. **`vspOnlyInteger`** - Restricts input to integers only
2. **`vspFormNumberInput`** - Formats numbers based on form control state
3. **`vspFormHighlightInput`** - Highlights form inputs
4. **`vspBooleanCheckboxFormat`** - Formats boolean checkboxes

### UI Enhancement Directives

5. **`vspAutosize`** - Auto-resizes textarea based on content
6. **`vspTooltip`** - Custom tooltip with overlay support
7. **`vspResize`** - Resizable panels with drag handle
8. **`vspContenteditable`** - Enhanced contenteditable behavior

### Scroll Directives

9. **`vspScrollSpy`** - Scroll spy for navigation
10. **`vspScrollSpyListItem`** - Scroll spy list item

---

## Directive Best Practices

### ✅ DO

1. **Use standalone directives** - Always set `standalone: true`
2. **Use `vsp` prefix** - For all directive selectors
3. **Clean up resources** - Implement `OnDestroy` for subscriptions/listeners
4. **Use `Renderer2`** - For DOM manipulation (when needed)
5. **Use `@HostListener`** - For DOM events
6. **Use `ElementRef`** - To access host element
7. **Handle edge cases** - Check for element existence, null values
8. **Document inputs** - Use JSDoc comments for complex directives

### ✖ AVOID

1. **Don't mutate DOM directly** - Use `Renderer2` when possible
2. **Don't create components** - Use directives for simple behaviors
3. **Don't forget cleanup** - Always clean up subscriptions/listeners
4. **Don't access nativeElement directly** - Use `ElementRef` wrapper
5. **Don't put business logic** - Keep directives focused on DOM behavior
6. **Don't use `any` types** - Type inputs and outputs properly

---

## Directive Lifecycle

### Lifecycle Hooks

```typescript
@Directive({
  selector: '[vspMyDirective]',
  standalone: true,
})
export class MyDirective implements OnInit, OnDestroy {
  constructor(private elRef: ElementRef) {
    // 1. Constructor - Initialize, inject dependencies
  }

  ngOnInit(): void {
    // 2. OnInit - Setup after inputs initialized
  }

  ngOnDestroy(): void {
    // 3. OnDestroy - Cleanup subscriptions, listeners
  }
}
```

### When to Use Each Hook

- **Constructor**: Initialize properties, inject dependencies
- **ngOnInit**: Setup that depends on `@Input()` values
- **ngOnDestroy**: Cleanup subscriptions, event listeners, overlays

---

## Testing Directives

### Basic Test Structure

```typescript
import { Component } from '@angular/core';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { MyDirective } from './my.directive';

@Component({
  template: `<input [vspMyDirective]="true" />`,
  standalone: true,
  imports: [MyDirective],
})
class TestComponent {}

describe('MyDirective', () => {
  let fixture: ComponentFixture<TestComponent>;
  let inputElement: HTMLInputElement;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [TestComponent],
    });

    fixture = TestBed.createComponent(TestComponent);
    fixture.detectChanges();
    inputElement = fixture.nativeElement.querySelector('input');
  });

  it('should apply directive', () => {
    expect(inputElement).toBeTruthy();
    // Test directive behavior
  });
});
```

### Testing Host Listeners

```typescript
it('should handle click event', () => {
  const spy = jest.spyOn(directive, 'onClick');
  inputElement.dispatchEvent(new Event('click'));
  expect(spy).toHaveBeenCalled();
});
```

---

## Common Patterns

### Pattern 1: Conditional Behavior

```typescript
@Directive({
  selector: '[vspConditional]',
  standalone: true,
})
export class ConditionalDirective {
  @Input() vspConditional?: boolean;

  @HostListener('click')
  onClick(): void {
    if (!this.vspConditional) {
      return;
    }
    // Apply behavior
  }
}
```

### Pattern 2: Output Events

```typescript
@Directive({
  selector: '[vspEmitter]',
  standalone: true,
})
export class EmitterDirective {
  @Output() customEvent = new EventEmitter<string>();

  @HostListener('click')
  onClick(): void {
    this.customEvent.emit('clicked');
  }
}
```

### Pattern 3: Multiple Host Listeners

```typescript
@Directive({
  selector: '[vspMultiListener]',
  standalone: true,
})
export class MultiListenerDirective {
  @HostListener('mouseenter')
  onEnter(): void {
    // Handle enter
  }

  @HostListener('mouseleave')
  onLeave(): void {
    // Handle leave
  }

  @HostListener('click', ['$event'])
  onClick(event: Event): void {
    // Handle click with event
  }
}
```

### Pattern 4: Document-Level Listeners

```typescript
@Directive({
  selector: '[vspDocumentListener]',
  standalone: true,
})
export class DocumentListenerDirective {
  @HostListener('document:keydown', ['$event'])
  onKeyDown(event: KeyboardEvent): void {
    // Handle document keydown
  }

  @HostListener('window:resize', ['$event'])
  onResize(event: Event): void {
    // Handle window resize
  }
}
```

### Pattern 5: Form Control Integration

```typescript
@Directive({
  selector: '[vspFormControl]',
  standalone: true,
})
export class FormControlDirective implements OnInit {
  @Input() formControl!: FormControl;

  constructor(private elRef: ElementRef) {}

  ngOnInit(): void {
    this.formControl.valueChanges.subscribe((value) => {
      // React to form control changes
    });
  }
}
```

---

## Directive File Structure

### Standard Structure

```
src/app/shared/directives/
├── my-directive.directive.ts
└── my-directive.directive.spec.ts
```

### Naming Conventions

- **File**: `kebab-case.directive.ts` (e.g., `only-integer.directive.ts`)
- **Class**: `PascalCaseDirective` (e.g., `OnlyIntegerDirective`)
- **Selector**: `[vspKebabCase]` (e.g., `[vspOnlyInteger]`)

---

## Integration with Components

### Using Directives in Components

```typescript
import { Component } from '@angular/core';
import { OnlyIntegerDirective } from '../directives/only-integer.directive';

@Component({
  selector: 'vsp-example',
  standalone: true,
  imports: [OnlyIntegerDirective],
  template: `
    <input [vspOnlyInteger]="true" type="number" />
  `,
})
export class ExampleComponent {}
```

### Exporting Directives

```typescript
// shared/directives/index.ts
export * from './only-integer.directive';
export * from './form-number-input.directive';
export * from './autosize.directive';
```

---

## Troubleshooting

### Issue: Directive not working

**Solution**: Ensure directive is imported in component's `imports` array.

### Issue: Input not updating

**Solution**: Check input binding syntax, ensure using `[vspDirective]="value"` for dynamic values.

### Issue: Memory leak

**Solution**: Implement `OnDestroy` and clean up subscriptions/listeners.

### Issue: Directive not found

**Solution**: Check selector matches usage, ensure directive is standalone and imported.

---

**End of Directives Patterns Guide**

