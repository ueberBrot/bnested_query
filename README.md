# bnested_query

[![BloodPkg](https://bloodpkg.org/badge/ueberbrot/bnested_query.svg)](https://bloodpkg.org/pkg/ueberbrot/bnested_query/)

A Blood library that reads a query string with nested keys, such as `filter[status]=open&ids[]=1&ids[]=2`, into a tree, and writes a tree back.

> [!WARNING]
> **Do not use `bnested_query` in production.**
>
> It is written in [Blood](https://github.com/anomalyco/blood), a new language that is not stable yet. The API can change without notice. Nobody has reviewed the security of Blood or `bnested_query`.

## Install

```sh
blood pkg add github:ueberBrot/bnested_query@v0.0.1
```

You need Blood 0.0.28. The library has no dependencies and needs no capabilities. It is tested on macOS and Linux, but not on Windows.

## Example

```blood
namespace examples.basic

test "read a filter and a list of ids" {
    let query = bnested_query.parse("filter[status]=open&ids[]=1&ids[]=2")?

    let assert .Some(filter) = query.get_view("filter")
    let assert .Some(status) = filter.get_view("status")
    assert status.as_str() == .Some("open")

    let assert .Some(.List(ids)) = query.get_view("ids")
    assert ids.len() == 2

    assert bnested_query.format(query)? == "filter[status]=open&ids[]=1&ids[]=2"
}
```

## Keys

| Query | Tree |
|---|---|
| `a=1` | `{a: "1"}` |
| `a[b][c]=1` | `{a: {b: {c: "1"}}}` |
| `a[]=x&a[]=y` | `{a: ["x", "y"]}` |
| `a[1]=y&a[0]=x` | `{a: ["x", "y"]}` |
| `a[][b]=1&a[][b]=2` | `{a: [{b: "1"}, {b: "2"}]}` |

- A part of only digits is an array index. Indexes start at 0 and have no gaps. The order does not matter.
- Each `[]` adds one item. For items with several fields, use indexes: `a[0][b]=1&a[0][c]=2`.
- Keys with the same parent use the same kind of part: names, indexes or `[]`.

## Read a query

```blood
pub fn parse(query: str, options: Options = .{}) -> Value fails { ParseError }

pub enum Value {
    Str(str),
    List(Vec<Value>),
    Object(Vec<(str, Value)>),
}

pub fn Value.get_view(value: Value, name: str) -> Option<view Value>
pub fn Value.as_str(value: Value) -> Option<view str>
```

Pass the query without the leading `?`. The result is always an `Object`, and names keep their order. Keys and values are decoded: `%XX` is a byte and `+` is a space. A key without `=` has the value `""`.

| Option | Default | Meaning |
|---|---|---|
| `repeated` | `.Fail` | What to do with `tag=a&tag=b`: `.Fail`, or keep the `.First`, the `.Last` or a `.List` of all values |
| `max_depth` | 5 | Bracket parts in one key |
| `max_params` | 1000 | Parameters, without empty ones |
| `max_index` | 999 | The highest array index |

- With `.List`, a key that is there once still gives a `Str`.
- The length of the query has no limit.
- Keep `max_depth` below 1000, because `format`, `==` and `Show` use stack space for each level. On a thread with less than 8 MB of stack, use a lower limit.

## Write a query

```blood
pub fn format(tree: Value) -> str fails { FormatError }
```

An array of only text is written with `[]`, any other array with indexes. `parse` turns the result into an equal tree, if its limits allow it.

## Errors

A query that breaks a rule fails as a whole. `ParseError` has a `kind` and `at`, the byte offset of the parameter.

| `ParseError.Kind` | Example |
|---|---|
| `Malformed` | `a=%zz`, or `a=%FF`, which is not UTF-8 |
| `Brackets` | `a[b=1`, `a]=1`, `a[[b]]=1`, `a[b]c=1` |
| `Duplicate` | `a=1&a=2`, if `repeated` is `.Fail` |
| `Conflict` | `a=1&a[b]=2`, `a[]=1&a[b]=2`, `a[]=1&a[0]=2` |
| `Gap` | `a[0]=1&a[2]=2` |
| `TooDeep`, `TooManyParams`, `IndexTooLarge` | The query goes over a limit. |

`FormatError` has a `kind` and `key`, the key of the value that fails.

| `FormatError.Kind` | Tree |
|---|---|
| `NotObject` | The top is a `Str` or a `List`. |
| `Empty` | A `List` or `Object` below the top is empty. |
| `Name` | A name has `[` or `]`. Below the top, a name is empty or has only digits. |
| `Duplicate` | An `Object` has the same name twice. |

The message of an error never contains text from the query or the tree, so you can log it.

## License

[ISC](LICENSE)
