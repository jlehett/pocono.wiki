# `Switch`

A component that allows for switch-case branching logic using the subcomponents it provides as children.

## Props

| Prop | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `expr` | `any` | Yes | - | The expression to compare against the `value` prop of each `Switch.Case` subcomponent. |
| `children` | `ReactNode` | Yes | - | The React children to render; each direct child must be either a `Switch.Case` or `Switch.Default` subcomponent. |

## Usage

```jsx
import { Switch } from '@pocono/func-comp';

function Example() {
    return (
        <Switch expr={username}>
            <Switch.Case value='John' break>
                {/* Rendered if username is 'John' */}
                John
            </Switch.Case>
            <Switch.Case value='Jacob' />
            <Switch.Case value='jacob' break>
                {/* Rendered if username is 'jacob' or 'Jacob' */}
                Jacob
            </Switch.Case>
            <Switch.Default>
                {/* Rendered if username is not 'John', 'Jacob', nor 'jacob' */}
                Other name
            </Switch.Default>
        </Switch>
    );
}
```
> [!IMPORTANT]
> **Rules:**
> 1. Direct children must be `Switch.Case` or `Switch.Default` subcomponents.
> 2. All `Switch.Case` subcomponents must precede the optional `Switch.Default` subcomponent.
> 3. Optionally, a single `Switch.Default` subcomponent can be the last child.



## Subcomponents

### `Switch.Case`

Renders its children if its `value` prop matches the `Switch` component's `expr` prop or if another matching `Switch.Case` precedes it and no `break` prop has been set to `true` on any `Switch.Case` subcomponent between the matching `Switch.Case` and this one (matches switch-case behavior in JavaScript).

| Prop | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `value` | `any` | Yes | - | The value to compare against the `Switch` component's `expr` prop. |
| `break` | `boolean` | No | `false` | Whether to stop rendering subsequent `Switch.Case` subcomponents if this component's children are rendered. |
| `children` | `ReactNode` | No | - | The React children to render if conditions are met. |

---

### `Switch.Default`

Renders its children if no `Switch.Case` subcomponent matched or if no `Switch.Case` subcomponent after or including the first matching `Switch.Case` subcomponent has a `break` prop set to `true` (matches switch-case behavior in JavaScript).

| Prop | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `children` | `ReactNode` | No | - | The React children to render if no preceding cases were met or no break encountered. |