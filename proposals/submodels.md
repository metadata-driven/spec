# Proposal for named and inline submodels

**Status — Accepted for declarations and query normalization.**
See [Submodels](../specification.md#submodels).

An order can declare its lines as a nested model. Adding a line through
the order's set initializes the line's `owner` reference. Each line has its
own ID, so a report can query lines across all orders and other models can
reference a particular line.

The parser expands both declarations into the same existing metadata kinds.
Applications retain control of the relationship throughout a row's lifetime.
Ordinary [set attributes](../specification.md#set-attributes) such as
`user.orders` in the [canonical configuration](../examples/canonical.yaml)
keep their existing behavior.

## Inline declaration

An attribute can declare its row model in a `model` mapping. In these examples,
`product` is a separate root model.

```yaml
models:
  - name: order
    set: orders
    attrs:
      - name: lines
        title: Order lines
        model:
          name: line
          title: Order line
          attrs:
            - name: position
              type: int

            - name: product
              type: product
              index: regular

            - name: quantity
              type: int
```

The outer `name` supplies both the attribute name and the local set name.
The inner `name` supplies the model name. The parser can therefore derive
`set<order.line>` without guessing the singular of `lines`. The outer title
labels the field on the order form. The inner title describes a single row.

## Named declaration

The same model can be declared in the enclosing model's `models` sequence.
The following declaration produces the same metadata as the inline form.

```yaml
models:
  - name: order
    set: orders
    attrs:
      - name: lines
        title: Order lines
        type: set<order.line>

    models:
      - name: line
        title: Order line
        set: lines
        attrs:
          - name: position
            type: int

          - name: product
            type: product
            index: regular

          - name: quantity
            type: int
```

The entire `lines` entry in `order.attrs` is optional. If it is absent, the
parser appends a `lines` attribute of type `set<order.line>` after the declared
attributes, using the submodel's set presentation. Multiple generated
attributes follow submodel declaration order. Declaring the field explicitly
lets the author place it in a group, give it a title, or specify an order
for its rows. Neither form requires a `query`.

## Normalization and lookup

As with [inline enums](../specification.md#inline-enums), the parser collects
named and inline types before resolving references. It moves the inline
`model` into the enclosing model's `models` sequence, sets `line.set` to
`lines`, and assigns `type: set<order.line>` to the attribute. The two nodes
have kinds `KindModel` and `KindSet` and share the same enclosing model.

Each submodel gets the usual generated `id` and a stored scalar reference
named `owner` whose type is the enclosing model's full path. Line IDs are
unique across all orders. The parser reserves `owner` only on submodels.
A field named `parent` remains available for an independent hierarchy.

| Expression | Meaning |
| --- | --- |
| `Meta.Model("order.line")` or `Meta.Type("order.line")` | The model of an individual line. |
| `Meta.Attr("order.line.owner")` | The generated reference to an `order`. |
| `Meta.Attr("order.lines")` | The set attribute on an order. |
| `Meta.Lookup("order.lines")` | The model `order.line` through its set alias. |
| `from(order.lines)` | The query root for lines across all orders. |

The enclosing model's path qualifies both the local model name and the
local set name. The [default set name](../specification.md#model-fields)
still applies when a named declaration omits `set`. Nesting is recursive.
For example, `order.line.adjustment` has an `owner` of type `order.line`
and can have the query root `from(order.line.adjustments)`.

Attributes and types have separate namespaces. A submodel's set alias can
coincide with its corresponding attribute, even when the local model and
set names are identical. The parser rejects duplicate type declarations,
duplicate set names in the same scope, and a field at the expected set name
with an incompatible type. An inline declaration supplies the attribute's
type and the model's set name. Conflicting explicit values are errors.

## Queries and writes

Every `set<order.line>` attribute on `order` selects only the current order's
lines. The parser adds the owner condition to the effective query and
preserves the declared query in the raw metadata. For example, an order can expose two views of its lines.

```yaml
attrs:
  - name: lines
    type: set<order.line>
    query: 'order(position)'

  - name: bulk_lines
    type: set<order.line>
    query: 'where(quantity>1) order(position)'
```

For order 42, `bulk_lines` requires both `owner = 42` and `quantity > 1`.
An explicit `from(order.lines)` in the attribute query preserves the owner
constraint. The runtime applies it before ordering and limiting the result.
A standalone query over `order.lines` has no implicit owner.

The Go parser appends `where(owner={{id}})` to the declared expression.
The existing equality filter behavior of `Add`, `FindOrAdd` and `FindOrAddBy`
initializes the reference. Applications can also create a row through
`ctx.OrderLines().Add().SetOwner(order)`. The submodel inherits its
enclosing model's source unless it declares its own.

The reference is writable. Checking owner existence, restricting transfers
and handling deletion are application responsibilities. `Get(id)` retains
the usual direct lookup behavior. Use `order.Lines().Filter("id", id).First()`
to look up a line within an order.

## Indexes

The existing [index rules](../specification.md#indexes) apply to submodels.
In the example, `index: regular` on `product` indexes that field across all
orders. Likewise, `index: unique` on a field enforces uniqueness across the
whole submodel. To make positions unique within each order and speed up
product searches within an order, add these indexes to `line`.

```yaml
indexes:
  - type: unique
    attrs: [owner, position]

  - attrs: [owner, product]
```

Two orders can each have a line at position 1. A second line at position 1
in the same order violates the first index.

The parser supplies a regular index on `[owner]` unless an existing regular
or unique index in the same source starts with `owner`. Either index above
suffices. An index on `[product, owner]` or a full-text index does not qualify.
Declared column order and uniqueness remain unchanged.
