# bnested_query

A Blood library that reads query strings with nested keys, such as `filter[status]=open&ids[]=1&ids[]=2`, into a tree. It also writes a tree back as a query string.

## Install

```sh
blood pkg add github:ueberBrot/bnested_query@v0.0.1
```

The library needs no capabilities and has no dependencies. It is tested with Blood 0.0.26 on macOS and Linux. Windows is untested.

## Example

This is [`examples/basic_tests.blood`](examples/basic_tests.blood).

```blood
namespace examples.basic

test "read a filter and a list of ids" {
    let query = bnested_query.parse("filter[status]=open&ids[]=1&ids[]=2")?

    let .Some(filter) = query.get_view("filter") else { assert false; return }
    let .Some(status) = filter.get_view("status") else { assert false; return }
    assert status.as_str() == .Some("open")

    let .Some(.List(ids)) = query.get_view("ids") else { assert false; return }
    assert ids.len() == 2

    assert bnested_query.format(query)? == "filter[status]=open&ids[]=1&ids[]=2"
}
```

## Keys

A key is a name and then any number of parts in brackets.

| Query | Tree |
|---|---|
| `a=1` | `{a: "1"}` |
| `a[b][c]=1` | `{a: {b: {c: "1"}}}` |
| `a[]=x&a[]=y` | `{a: ["x", "y"]}` |
| `a[1]=y&a[0]=x` | `{a: ["x", "y"]}` |
| `a[][b]=1&a[][b]=2` | `{a: [{b: "1"}, {b: "2"}]}` |

- A part of only the digits 0-9 is an array index. Indexes can come in any order, but they start at 0 and have no gaps.
- Each `[]` adds one item. For items with several fields, use indexes: `a[0][b]=1&a[0][c]=2`.
- Keys with the same parent use the same kind of part: names, indexes or `[]`.
- Each key can be there only once, except that `[]` can repeat. The option `repeated` changes this, see below.

## Read a query

```blood
pub fn parse(query: str, options: Options = .{}) -> Value
    fails { ParseError }

pub enum Value {
    Str(str),
    List(Vec<Value>),
    Object(Vec<(str, Value)>),
}

pub fn Value.get_view(value: Value, name: str) -> Option<view Value>
pub fn Value.as_str(value: Value) -> Option<view str>
```

- Pass the query without the leading `?`. The result is always an `Object`. It is empty for an empty query.
- Names keep the order in which they first appear. Values are always text.
- Keys and values are decoded: `%XX` is a byte and `+` is a space. `%5B` and `%5D` in a key are brackets too.
- A key without `=` has the value `""`. Empty parameters, as in `a=1&&b=2`, are skipped. The first name can be empty: `=1` gives `{"": "1"}`.

A query that breaks a rule fails as a whole. `ParseError` has a `kind` and the byte offset `at` where the parameter starts. If several arrays have a gap, `at` is in one of them, not always the first. For a limit, `kind` has the value of the limit too.

Print the error to get a message, such as ``too many parameters at byte 210; the option `max_params` allows 50``. It never contains text from the query, so you can log it.

| Kind | Example |
|---|---|
| `Malformed` | `a=%zz`, or `a=%FF`, which is not UTF-8 |
| `Brackets` | `a[b=1`, `a]=1`, `a[[b]]=1`, `a[b]c=1` |
| `Duplicate` | `a=1&a=2`, if `repeated` is `.Fail` |
| `Conflict` | `a=1&a[b]=2`, `a[]=1&a[b]=2`, `a[]=1&a[0]=2` |
| `Gap` | `a[0]=1&a[2]=2` |
| `TooDeep`, `TooManyParams`, `IndexTooLarge` | The query goes over a limit. |

### Repeated keys

HTML forms and many APIs repeat a plain key, as in `tag=a&tag=b`. The option `repeated` decides what `parse` does:

| `repeated` | Result for `tag=a&tag=b` |
|---|---|
| `.Fail` (default) | `Duplicate` |
| `.First` | `{tag: "a"}` |
| `.Last` | `{tag: "b"}` |
| `.List` | `{tag: ["a", "b"]}` |

With `.List`, a key that is there once still gives text: `tag=a` is `{tag: "a"}`. `format` writes the array with `[]`. That is one more bracket part, so reading it back can need a higher `max_depth`.

### Limits

Pass a limit to change it, for example `bnested_query.parse(query, max_params: 50)`.

| Option | Default | Limits |
|---|---|---|
| `max_depth` | 5 | Bracket parts in one key |
| `max_params` | 1000 | Parameters, without empty ones |
| `max_index` | 999 | The highest array index, also for arrays from `[]` or `.List` |

There is no limit for the length of the query. Keep `max_depth` below 1000, because `format`, `==` and `Show` use stack space for each level of the tree. On a thread with less than the default 8 MB of stack, use a lower limit.

## Write a query

```blood
pub fn format(tree: Value) -> str
    fails { FormatError }
```

- An array of only text is written with `[]`, any other array with indexes.
- Names and values are percent-encoded, and a space becomes `%20`. The brackets of a key are not encoded.
- `parse` turns the result into an equal tree, if its limits allow the size of the tree.

`FormatError` has a `kind` and the `key` of the value that fails. The key contains names from the tree, so the message leaves it out and gives only the level. These trees fail, because a query can't express them:

| Kind | Tree |
|---|---|
| `NotObject` | The top is text or an array. |
| `Empty` | An array or object below the top is empty. |
| `Name` | A name contains `[` or `]`. Below the top, a name is empty or has only the digits 0-9. |
| `Duplicate` | An object has the same name twice. |

## License

[ISC](LICENSE)
