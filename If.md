# `If`

A component that renders its children if its `expr` prop is truthy.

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