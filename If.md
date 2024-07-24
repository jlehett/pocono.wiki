# `If`

A component that renders its children if its `expr` prop is truthy.

Same functionality, but shorter syntax than using a [[Cond]] component with a single `Cond.If` subcomponent as its only child.

## Props

| Prop | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `expr` | `any` | Yes | - | The expression to evaluate for truthiness. |
| `children` | `ReactNode` | No | - | The React children to render if `expr` is truthy. |

## Usage

```jsx
import { If } from '@pocono/func-comp';

function Example() {
    return (
        <If expr={isSignedIn}>
            You are signed in!
        </If>
    );
}
```