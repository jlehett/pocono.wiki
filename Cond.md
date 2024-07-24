# `Cond`

A component that allows for if-else branching logic using the subcomponents it provides as children.

## Props

| Prop | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `children` | `ReactNode` | Yes | - | The React children to render; each direct child must be either a `Cond.If`, `Cond.ElseIf`, or `Cond.Else` subcomponent. |

## Usage

```jsx
import { Cond } from '@pocono/func-comp';

function Example() {
    return (
        <Cond>
            <Cond.If expr={isSignedIn}>
                <p>User is signed in!</p>
            </Cond.If>
            <Cond.ElseIf expr={isLoading}>
                <p>Loading user data...</p>
            </Cond.ElseIf>
            <Cond.Else>
                <p>User is not signed in.</p>
            </Cond.Else>
        </Cond>
    );
}
```

> [!IMPORTANT]
> **Rules:**
> 1. Direct children must be `Cond` subcomponents (`Cond.If`, `Cond.ElseIf`, or `Cond.Else`).
> 2. The first child must be a `Cond.If` subcomponent.
> 3. `Cond.If` can be followed by 0 or more `Cond.ElseIf` subcomponents.
> 4. Optionally, a single `Cond.Else` subcomponent can be the last child.

## Subcomponents

### `Cond.If`

Renders its children if its `expr` prop is truthy.

| Prop | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `expr` | `any` | Yes | - | The expression to evaluate for truthiness. |
| `children` | `ReactNode` | No | - | The React children to render if `expr` is truthy. |

---

### `Cond.ElseIf`

Renders its children if its `expr` prop is truthy and no preceding `Cond.If` or `Cond.ElseIf` has rendered its children.

| Prop | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `expr` | `any` | Yes | - | The expression to evaluate for truthiness. |
| `children` | `ReactNode` | No | - | The React children to render if conditions are met. |

---

### `Cond.Else`

Renders its children if no preceding `Cond.If` or `Cond.ElseIf` has rendered its children.

| Prop | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `children` | `ReactNode` | No | - | The React children to render if no preceding conditions were met. |