# vi.when Patterns

Vitest 5 ships conditional stubs as `vi.when`. On Vitest 4 or older, upgrade rather
than adding the `vitest-when` package.

## Basic setup

```typescript
import { vi, expect } from 'vitest';

// Automock the module
vi.mock('./some-dependency');
import { someFunction } from './some-dependency';
```

## `vi.when()` does not need `vi.mocked()`

`vi.when` accepts a mocked function directly. Passing a non-mock throws a `TypeError`.

```typescript
// Good: pass the import directly
vi.when(someFunction).calledWith('x').thenResolve(result);

// Unnecessary: vi.mocked() wrapper adds noise with no benefit
vi.when(vi.mocked(someFunction)).calledWith('x').thenResolve(result);
```

## Conditional stubs (.calledWith is required)

Always use `.calledWith()` — unconditional stubs pass even with wrong arguments.

```typescript
// Good: only resolves when called with exactly this argument
vi.when(mockRepository.findById).calledWith(123).thenResolve({ id: 123, name: 'a b' });

// Bad: passes regardless of what argument is passed
mockFn.mockReturnValue(x);
```

## Common patterns

```typescript
// Sync return
vi.when(mockFn).calledWith('input').thenReturn('output');

// Async resolve / reject
vi.when(mockFn).calledWith('input').thenResolve({ data: 'x' });
vi.when(mockFn).calledWith('bad').thenReject(new SomeError('msg'));

// Throw
vi.when(mockFn).calledWith('bad').thenThrow(new SomeError('msg'));

// Asymmetric matchers
vi.when(mockFn).calledWith(expect.any(Number)).thenResolve(null);
vi.when(mockFn)
  .calledWith(expect.objectContaining({ id: 1 }))
  .thenReturn(result);

// Sequential returns: behaviors stack last-registered first, so 'first', then 'second' forever
vi.when(mockFn).calledWith('key').thenReturn('second').thenReturnOnce('first');

// Limit to N calls
vi.when(mockFn).calledWith('key').thenReturn('value', { times: 2 });

// Throw on any call no behavior matches, instead of falling through to the original implementation
vi.when(mockFn, { onUnmatched: 'throw' }).calledWith('key').thenReturn('value');
```

## Verification

Only verify fire-and-forget calls (logging, job queues) — where there's no return value to assert.

```typescript
// Good: verifying a side effect with no observable return
expect(mockLogger.warn).toHaveBeenCalledWith('something bad happened');

// Redundant: stub + assert return value already proves the call happened correctly
vi.when(mockFn).calledWith(x).thenReturn(y);
const result = subject.run(x);
expect(result).toBe(y);
expect(mockFn).toHaveBeenCalledWith(x); // ← delete this
```

## Typed mocks

```typescript
import { type Mocked } from 'vitest';

// Use Mocked to keep TypeScript honest
const mockRepo: Mocked<Repository> = {
  save: vi.fn(),
  findById: vi.fn(),
};
```

## Vitest config

```typescript
// vitest.config.ts: reset mocks between tests automatically
export default {
  test: {
    mockReset: true,
  },
};
```
