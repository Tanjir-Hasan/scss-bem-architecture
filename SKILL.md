---
name: scss-bem-architecture
description: Generate scalable SCSS using BEM methodology with nested selectors, reusable component patterns, modern design-system conventions, and clean frontend architecture.
---

# SCSS BEM Architecture Skill

Use this skill whenever generating SCSS for frontend components, dashboards, SaaS applications, admin interfaces, CRM systems, ecommerce platforms, design systems, forms, modals, tables, or reusable UI systems.

---

# Core Rules

## Naming Convention

Use BEM methodology.

### Block

```scss
.component {
}
```

### Element

```scss
.component {
    &__header {
    }

    &__body {
    }
}
```

### Modifier

```scss
.component {
    &--active {
    }

    &--large {
    }
}
```

---

# Nesting Rules

- Always use SCSS nesting
- Keep nesting maximum 3 levels
- Avoid deep selector chains
- Never nest elements inside elements unnecessarily
- Use the parent selector `&`
- Keep selectors predictable and reusable

Correct:

```scss
.modal {
    &__header {
    }

    &__body {
    }
}
```

Incorrect:

```scss
.modal {
    .wrapper {
        .content {
            .title {
            }
        }
    }
}
```

---

# Structure Rules

- One block per file
- Use meaningful naming
- Prefer reusable layouts
- Use flex/grid utilities cleanly
- Avoid magic numbers when possible
- Prefer CSS variables
- Avoid IDs
- Avoid `!important`
- Keep components isolated
- Use modifiers for state changes
- Keep responsive styles inside components

---

# Design System Variables

```scss
:root {
    --color-primary: #465fff;
    --color-border: #dfe3e8;
    --color-text: #111827;
    --color-muted: #6b7280;
    --color-surface: #ffffff;
    --color-danger: #dc2626;
    --color-success: #16a34a;
    --color-warning: #d97706;

    --spacing-xs: 4px;
    --spacing-sm: 8px;
    --spacing-md: 16px;
    --spacing-lg: 24px;
    --spacing-xl: 32px;

    --radius-sm: 4px;
    --radius-md: 6px;
    --radius-lg: 8px;
}
```

---

# Namespace Standards

Prefix blocks with a consistent project or application namespace.

Examples:

```scss
.ui-modal {
}

.admin-dashboard {
}

.crm-table {
}

.shop-product-card {
}

.dashboard-layout {
}
```

---

# Responsive Rules

Place media queries inside the component.

Correct:

```scss
.dashboard {
    display: flex;

    @media (max-width: 768px) {
        flex-direction: column;
    }

    &__sidebar {
    }

    &__content {
    }
}
```

---

# Typography Rules

Use consistent typography hierarchy.

Example:

```scss
.component {
    &__title {
        font-size: 20px;
        font-weight: 600;
        line-height: 30px;
    }

    &__description {
        font-size: 14px;
        line-height: 20px;
    }
}
```

---

# Preferred Layout Pattern

```scss
.component {
    display: flex;
    flex-direction: column;

    &__header {
    }

    &__body {
        flex: 1;
    }

    &__footer {
        margin-top: auto;
    }
}
```

---

# Preferred Form Pattern

```scss
.form {
    &__group {
    }

    &__label {
    }

    &__field {
    }

    &__error {
    }
}
```

---

# Preferred Table Pattern

```scss
.table {
    &__head {
    }

    &__row {
    }

    &__cell {
    }
}
```

---

# Preferred Modal Pattern

```scss
.modal {
    &__overlay {
    }

    &__wrapper {
    }

    &__header {
    }

    &__body {
    }

    &__footer {
    }
}
```

---

# Preferred Dashboard Pattern

```scss
.dashboard {
    display: grid;
    grid-template-columns: 280px 1fr;

    &__sidebar {
    }

    &__content {
    }
}
```

---

# Modifier Examples

```scss
.button {
    &--primary {
    }

    &--secondary {
    }

    &--loading {
    }

    &--disabled {
    }

    &--large {
    }

    &--small {
    }
}
```

---

# Avoid

## Deep Nesting

```scss
.page .wrapper .content .card .title {
}
```

## IDs

```scss
#dashboard {
}
```

## Important

```scss
.button {
    color: red !important;
}
```

## Element Inside Element

```scss
.card {
    &__body {
        &__title {
        }
    }
}
```

---

# Architecture Philosophy

Generate SCSS that is:

- reusable
- scalable
- readable
- component-driven
- framework agnostic
- responsive
- maintainable

Prefer:
- flat structure
- clear naming
- isolated components
- predictable modifiers
- reusable layouts

Avoid:
- deep nesting
- utility abuse
- coupled selectors
- page-dependent styling

---

# Goal

Generate production-ready SCSS architecture that is:

- scalable
- maintainable
- reusable
- framework-agnostic
- application-friendly
- readable
- predictable
- component-based
- responsive
- design-system compatible
