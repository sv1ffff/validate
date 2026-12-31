# validate

[![BloodPkg](https://bloodpkg.org/badge/sv1ffff/validate.svg)](https://bloodpkg.org/pkg/sv1ffff/validate/)

Checks input against a schema and tells you exactly what is wrong with it.

Every failure comes back as a problem with four parts: the path inside the
input where it happened, the rule that failed, the value that actually
arrived, and a sentence a person can read.

```
age: must be at least 18, got 12 (got 12)
user.email: should be text, got a whole number (got 5)
tags[1]: must be at most 3 characters, got 7 (got "toolong")
```

It does not own your transport. It takes a `Value`, which you build from
whatever you already have: JSON text, a value `std.json` already parsed, a
query string, or a url-encoded form body. It gives the value back, or the
problems, and nothing else happens.

## Install

```sh
blood pkg add validate
```

## Use it

This program checks a signup body and prints what is wrong with it. It runs as
written, in a package whose `entry` is `validate.main`.

```blood
namespace validate

pub fn main() -> u8 needs { std.sys.Stdio } fails { std.sys.IoError } {
    let schema = Schema.record([
        Field.of("name", Schema.text_len(1, 40)),
        Field.of("age", Schema.int_between(13, 120)),
        Field.of("role", Schema.one_of(["admin", "editor", "reader"])),
    ])
    let body = "{\"name\":\"sara\",\"age\":12,\"role\":\"owner\"}"
    let input = Value.from_json_text(body) ?? Value.Null
    let outcome = check(schema, input)
    let out = std.io.StdoutWriter.new()
    if outcome.is_valid() {
        out.write_str("ok\n")?
        out.flush()?
        return 0
    }
    for issue in outcome.issues() {
        out.write_str("${issue.describe()}\n")?
    }
    out.flush()?
    0
}
```

That prints:

```
age: must be at least 13, got 12 (got 12)
role: must be one of "admin", "editor", "reader", got "owner" (got "owner")
```

Swap `from_json_text` for `parse_form` when the body is a form or a query
string, and nothing else in the program changes:

```blood
let input = validate.parse_form("name=sara&age=12")
```

## What it checks

| Schema | Accepts |
| --- | --- |
| `Schema.any()` | anything |
| `Schema.flag()` | `true` or `false` |
| `Schema.int()` | a whole number |
| `Schema.int_between(lo, hi)` | a whole number in range |
| `Schema.int_min(lo)` | a whole number at least `lo` |
| `Schema.number()` | a whole or fractional number |
| `Schema.number_between(lo, hi)` | a number in range |
| `Schema.text()` | text of any length |
| `Schema.text_len(lo, hi)` | text whose length in characters is in range |
| `Schema.one_of([...])` | one of the listed strings |
| `Schema.list(of)` | a list whose items match `of` |
| `Schema.record([...])` | an object with those fields |
| `Schema.optional(of)` | the value, or nothing at all |

Text length is counted in characters, not bytes, so `سارة` counts as four.

## Reading values

```blood
let v = validate.Value.of_str("sara")
v.as_str()        // Option<str>
v.as_int()        // Option<i64>
v.as_float()      // Option<f64>
v.as_bool()       // Option<bool>
v.as_list()       // Option<Vec<Value>>
v.as_map()        // Option<Map<str, Value>>
v.get("name")     // Option<Value>
v.at(0)           // Option<Value>
v.len()           // items in a list, keys in a map, characters in text
v.kind_name()     // "text", "a whole number", "an object", ...
v.show()          // the value as text, quoted when it is text
```

Build one with `Value.of_str`, `Value.of_int`, `Value.of_float`,
`Value.of_bool`, `Value.Null`, `Value.list_of(items)` and
`Value.map_of(entries)`.

## Checking

```blood
validate.check(schema, value)        // every problem
validate.check_first(schema, value)  // stop after the first
```

Both return an `Outcome`. `is_valid()` says which side you got, `value()`
returns the checked value, `issues()` returns the problems, and `report()`
returns them one per line, ready to log.

A problem is a plain struct, so you can put it in your own response shape:

```blood
issue.path      // "user.address.city"
issue.rule      // "required", "type", "text.min", "one_of", ...
issue.got       // the value that arrived, as text
issue.message   // "must be at most 3 characters, got 7"
issue.describe() // "tags[1]: must be at most 3 characters, got 7 (got "toolong")"
```

Rules are stable names, so a client can branch on them:
`required`, `type`, `int.min`, `int.max`, `number.min`, `number.max`,
`text.min`, `text.max`, `one_of`.

## JSON in both directions

```blood
validate.Value.from_json_text(text)  // Option<Value>, none when the text is not JSON
validate.Value.from_json(parsed)     // from a std.json.Value you already have
validate.Value.to_json(value)        // back to std.json.Value
validate.Value.to_json_text(value)   // back to JSON text
```

## Form bodies

```blood
validate.parse_form("name=sara&tag=a&tag=b")
validate.decode("sara+ali")   // "sara ali"
```

A key that appears more than once becomes a list, in the order it arrived.
Percent escapes and `+` are decoded.

## Tests

```sh
blood test
```

Seventeen tests, no network, no fixtures on disk. They cover the accessors, the
paths, every rule, the exact text of every message, Arabic length counting,
form decoding and the JSON round trip.

## Limits

- One schema per value. There is no reference to another schema by name, so a
  deeply repeated shape is spelled out where it is used.
- No coercion. A number that arrived as the text `"30"` fails `Schema.int()`
  instead of being converted, because silently changing the input is how a
  validation layer starts lying.
- Extra keys in an object are allowed and left alone. Nothing is rejected for
  being unknown.
- `Schema.one_of` compares exact strings. There is no case folding.
- No custom rules. The rule set is the table above.

## License

MIT. See LICENSE.
