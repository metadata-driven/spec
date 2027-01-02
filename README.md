# MDD Metadata Specification

Metadata-Driven Development (MDD) describes a project's structure and its
supporting infrastructure in one YAML document. You can see which models the
project has, how they relate, which databases and other sources they use, and
how their data appears in the interface. Models and attributes have stable
names and can carry human-readable titles, descriptions, and icons.

Tools can use these definitions to generate application models and code,
database schemas, and user interfaces such as forms. Business and product
teams, frontend and backend developers, database administrators, DevOps teams,
and AI agents can all work from the same description and refer to the same
model and field names, even when the implementation spans several services.

Created by [Denis Glazkov (@denisskin)](https://github.com/denisskin).

[Full example (YAML)](examples/canonical.yaml)

## Start with a player

Mega Game is a fictional multiplayer gaming platform with an online store. A
player account has a login and a display name. The `invited_by` field references
the player who sent the invitation, and `friends` stores a list of players.

The first entry in `sources`, `maindb`, is the default for player data.
The `avatar` field uses `files`, and `latitude` and `longitude` use `realtime`.

```yaml
# MDD (Metadata-Driven Development) configuration
# Application models, data structures, storage and presentation.
# https://github.com/metadata-driven/spec
mdd: 1.0
revision: 1.1.1

name: mega_game
title: Mega Game
description: Mega Game sample application with multiplayer game servers and an online store
icon: 🕹️

sources:
  - name: maindb
    conn: 'mysql://app@/game'

  - name: realtime
    conn: 'redis:localhost:6379'

  - name: files
    conn: 'file:./uploads'

models:
  - name: user
    title: Player account
    description: A registered Mega Game player
    icon: 👤

    set: users
    set_title: Users
    set_description: All application users
    set_icon: 👥

    attrs:
      - name: login
        title: Login
        type: string(25)
        index: unique

      - name: name
        title: Display name
        type: string(50)

      - name: bio
        title: Bio
        description: A short introduction written by the player
        type: string
        index: fulltext

      - name: birthday
        title: Birthday
        type: datetime
        format: 'dd.MM.yyyy'

      - name: invited_by
        title: Invited by
        description: The player who sent the invitation
        type: user

      - name: friends
        title: Friends
        description: List of friends
        type: user[]

      - name: score
        type: int

      - name: preferences
        type: json

      - name: avatar
        title: Avatar
        description: The player's profile image
        icon: 🖼️
        type: file
        source: files

      - name: latitude
        title: Latitude
        type: number(9,6)
        source: realtime

      - name: longitude
        title: Longitude
        type: number(9,6)
        source: realtime
```

`user` names the model, `users` names the set you can query, and `user.login`
identifies the login field in the metadata. Declaring `set: users` adds the
model's `id` field automatically. The full-text index on `bio` supports profile
search by the text of a player's introduction. The `avatar` field exposes the
profile image as a stream.


## Present each record

The model's `title`, `description`, and `icon` describe the player account
type in places such as a type selector. The `to_title`, `to_description`, and
`to_icon` fields describe each record. Mega Game can show `Alex (@alex)` as
the title and use the icon from Alex's role. Values in braces are resolved
against the current player.

If `to_title` is omitted or set to an empty string, the runtime selects one
default per model. A stored scalar string `title` attribute takes priority over
a `name` attribute of the same type. The selected template supplies the title,
including an empty result. Models without either attribute use the instance
UID. The Go runtime compiles `{{title}}`, `{{name}}`, or `{{UID}}` with the same text
parser as an explicit `to_title`. With the default Go parser, `{{UID}}` produces
a title such as `user-123`. Rendering the UID may assign an ID and write pending
data. The title is empty if no ID is available.

```yaml
- name: user
  title: Player account
  description: A registered Mega Game player
  icon: 👤
  to_title: '{{name}} (@{{login}})'
  to_description: '{{role.title}} · Account #{{id}}'
  to_icon: '{{role.icon}}'
```

## Declare enumerations

An inline `enum` gives a field a defined set of choices. Each role has a name
used in assignments and can also have a display title and an icon.

```yaml
attrs:
  - name: role
    title: Player role
    type: enum
    items:
      - name: player
        title: Player
        icon: 🎮

      - name: moderator
        id: 2
        title: Moderator
        icon: 🛡️
```

## Query related records as sets

Mega Game stores sessions in Redis. Each session references its player and the
game host, and a compound index on `user` and `ts` supports looking up sessions
by player and time.

```yaml
models:
  - name: session
    set: sessions
    source: realtime
    attrs:
      - name: user
        type: user

      - name: host
        type: host

      - name: ts
        type: datetime

    indexes:
      - attrs: [user, ts]
```

Add `sessions` under `user.attrs` to query a player's sessions in creation
order. The query resolves `{{id}}` against the current player.

```yaml
attrs:
  - name: sessions
    type: set<session>
    query: 'from(sessions) where(user={{id}}) order(ts)'
```

## Declare order lines

An order can declare its lines [inline or under `models`](specification.md#submodels).
The parser gives each line an ID and an `owner` reference to the order. It
also filters the order's `lines` attribute by that reference. A report can
use `from(order.lines)` to query lines across all orders.

```yaml
models:
  - name: order
    set: orders
    attrs:
      - name: lines
        model:
          name: line
          attrs:
            - name: quantity
              type: int
```

## Declare predefined records

A model's `items` can declare records that come with the application. The
`game_guide` account uses the fixed ID `1`. At startup, the application
creates the record if needed and writes only the fields listed in `data`.
The ID and those fields are read-only through the model API. Other fields
keep their stored values and can be updated normally.

```yaml
items:
  - name: game_guide
    id: 1
    title: Mega Game Guide
    description: Built-in community guide account
    icon: 🧭
    data:
      login: game_guide
      name: Mega Game Guide
      role: moderator
```

## Group fields for forms

Moving `name` and `invited_by` into a “Player profile” group under `user.attrs` lets
an editor render them together as a section of the player form. Their paths
are still `user.name` and `user.invited_by`. The `group` value supplies the
section title unless `title` overrides it. Add `name: profile` to keep the
group path stable when rearranging sections.

```yaml
attrs:
  - group: Player profile
    description: Display name and invitation details
    icon: 👤
    attrs:
      - name: name
        title: Display name
        type: string(50)

      - name: invited_by
        title: Invited by
        type: user
```

## Format values in forms

New orders start with `usd` as their currency. The form shows this
`default_value` immediately and the user can change it.
In the `order` model, `format` controls how the amount is displayed and how the
form parses input. `unit` shows the selected currency next to the amount. For
example, an order for `1250` with `currency: eur` can display as `1,250.00 EUR`
in an English locale.

```yaml
attrs:
  - name: currency
    title: Currency
    type: enum
    default_value: usd
    items:
      - name: usd
        title: USD

      - name: eur
        title: EUR

  - name: amount
    title: Amount
    type: number(12,2)
    format: '#,##0.00'
    unit: '{{currency.title}}'
```

## Connect databases and add indexes

Mega Game stores player accounts in MySQL and its game server registry in
PostgreSQL. It also uses Redis for frequently updated data. A model can
override the default source with `source`. The unique index on `login` enforces
distinct player logins.

```yaml
sources:
  - name: maindb
    conn: 'mysql://app@/game'

  - name: gamedb
    conn: 'postgres://localhost/hosts'

  - name: realtime
    conn: 'redis:localhost:6379'

  - name: files
    conn: 'file:./uploads'

models:
  - name: user
    set: users
    source: maindb
    attrs:
      - name: login
        type: string(25)
        index: unique

  - name: host
    set: hosts
    source: gamedb
    attrs:
      - name: ip
        type: string(45)
        index: regular

```

## Store one model across sources

The model's `source` is the default for its fields. In `user.attrs`, the
`online` and `last_seen` fields can use `realtime` for frequently updated
presence data while the other stored account fields use `maindb`.

```yaml
attrs:
  - name: online
    type: bool
    source: realtime

  - name: last_seen
    type: datetime
    source: realtime
```

The application still works with one `user`. Both sources use the same record
ID, and the runtime coordinates reads and writes. Consistency and transaction
guarantees depend on the runtime and storage adapters.

## Store collections of values

An attribute with a `T[]` type stores a list. A player can have a list of tags
and a list of references to other players.

```yaml
attrs:
  - name: tags
    type: string[]
    default_value: [new]

  - name: best_friends
    type: user[]
```


## Reference

- [Metadata format specification](specification.md)

## Status

The specification is a draft. Changes to format rules should update the
specification and any affected examples in the same pull request.

## License

The MDD specification is licensed under [CC BY 4.0](LICENSE).

All YAML examples, including those embedded in the documentation,
are released under [CC0 1.0](examples/LICENSE). You can freely copy, modify and use
them in any project, including commercial projects, without attribution.

Links to the MDD specification are always appreciated.
