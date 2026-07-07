# SCSS BEM Architecture

A reusable frontend architecture skill for generating scalable SCSS using BEM methodology, nested selectors, reusable component patterns, and modern design-system conventions.

Designed for:

- SaaS applications
- Admin dashboards
- CRM systems
- Ecommerce platforms
- Design systems
- Frontend applications
- Reusable UI libraries

---

# Features

- BEM naming convention
- Nested SCSS architecture
- Reusable component patterns
- Framework-agnostic structure
- Responsive component design
- Design-system friendly
- Scalable architecture patterns
- Clean modifier structure
- Flat and maintainable nesting

---

# Philosophy

This skill focuses on generating SCSS that is:

- reusable
- scalable
- readable
- component-driven
- framework agnostic
- responsive
- maintainable

The generated styles prioritize:

- flat architecture
- isolated components
- predictable modifiers
- reusable layouts
- clean naming conventions

Avoided patterns include:

- deep nesting
- utility abuse
- page-coupled selectors
- unpredictable inheritance
- over-specific selectors

---

# Installation

```bash
npx skills add Tanjir-Hasan/scss-bem-architecture
```

---

# Recommended Structure

```txt
scss-bem-architecture/
│
├── SKILL.md
├── README.md
│
├── anti-patterns/
│   └── bad-nesting.scss
│
├── examples/
│   ├── button.scss
│   ├── card.scss
│   ├── component.scss
│   ├── dashboard.scss
│   ├── form.scss
│   ├── modal.scss
│   ├── pricing-table.scss
│   ├── table.scss
│   └── tabs.scss
│
├── templates/
│   ├── component.scss
│   ├── dashboard.scss
│   ├── form.scss
│   ├── modal.scss
│   ├── modifier-example.scss
│   └── table.scss
│
└── conventions/
    ├── responsive.md
    ├── spacing.md
    └── typography.md
```

---

# Naming Convention

Use BEM methodology.

## Block

```scss
.component {
}
```

## Element

```scss
.component {
    &__header {
    }

    &__body {
    }
}
```

## Modifier

```scss
.component {
    &--active {
    }

    &--large {
    }
}
```

---

# Example

```scss
.ui-card {
    display: flex;
    flex-direction: column;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-lg);
    background: var(--color-surface);

    &__header {
        padding: var(--spacing-lg);
        border-bottom: 1px solid var(--color-border);
    }

    &__title {
        font-size: 20px;
        font-weight: 600;
        line-height: 30px;
        margin: 0;
    }

    &__body {
        padding: var(--spacing-lg);
    }

    &__footer {
        display: flex;
        justify-content: flex-end;
        gap: var(--spacing-sm);
        padding: var(--spacing-lg);
        border-top: 1px solid var(--color-border);
    }

    &--featured {
        border-color: var(--color-primary);
    }
}
```

---

# Best Practices

- Keep nesting shallow
- Use isolated components
- Prefer modifiers over overrides
- Use CSS variables
- Keep responsive rules inside components
- Use reusable spacing scales
- Avoid coupled selectors

---

# Anti-Patterns

Avoid:

```scss
.page .wrapper .content .card .title {
}
```

Avoid:

```scss
.card {
    &__body {
        &__title {
        }
    }
}
```

Avoid:

```scss
.button {
    color: red !important;
}
```

---

# Use Cases

This skill works well for:

- React applications
- Vue applications
- Next.js projects
- Admin dashboards
- SaaS products
- Ecommerce UIs
- Internal tools
- CRM systems
- Component libraries
- Design systems

---

# Goal

Generate production-ready SCSS architecture that is:

- scalable
- maintainable
- reusable
- responsive
- predictable
- clean
- component-based
- design-system compatible
