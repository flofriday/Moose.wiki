Strings are a sequence of letters enclosed by double quotes `"`. Moose does not have characters.

---

### `String.capitalize() > String`

Returns a capitalized version of the string.

---

### `String.contains(String) > Bool`

Returns wether or not the string contains the other one.

---

### `String.getItem(Int) > String`

Returns the character at the index and returns it in a new string.

### `String.length() > Int`

Returns the length of the string.

### `String.lines() > List[String]`

Returns a list where each item is a line in the original string.

### `String.lower() > String`

Returns a version of the string without upper letters.

### `String.parseBool() > (Bool, String)`

Returns a tuple where the bool is the parsed bool and the string is `nil` if it succeeds.

On error the bool is `nil` and the string contains the reason why it failed.

### `String.parseFloat() > (Float, String)`

Returns a tuple where the float is the parsed float and the string is `nil` if it succeeds.

On error the float is `nil` and the string contains the reason why it failed.

### `String.parseInt() > (Int, String)`

Returns a tuple where the integer is the parsed integer and the string is `nil` if it succeeds.

On error the integer is `nil` and the string contains the reason why it failed.

### `String.split(String) > List[String]`

Splits the string by the separator provided.

### `String.strip() > String`

Returns a version with all whitespaces at the start and end of the string removed.

### `String.upper() > String`

Returns a version with all characters capitalized.