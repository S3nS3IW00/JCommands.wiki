An argument's value can be compeleted automatically by suggesting values based on several aspects. Discord limits the autocomplete to option types. Currently only options with `STRING` or `LONG` type can be completed automatically.

A suggestion is an instance of [`Choice`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/util/Choice.html) that contains a key and a value. The key is what the user sees, and the value is behind the key what the user chooses. The [`Choice`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/util/Choice.html)'s value's type must be the same as the option's. The list of suggestion can be null.

## Regular autocomplete
Serves static data. Expects a list of [`Choice`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/util/Choice.html) as parameter and returns it.

Usage:
```java
Autocomplete autocomplete = new Autocomplete(
    new Choice("One", 1),
    new Choice("Two", 2),
    new Choice("Three", 3)
);
```

## Conditional autocomplete
Returns choices based on a custom condition. Expects the custom condition in the constructor, for that it gives the current state of the autocomplete that contains the following data:
- The command,
- sender,
- channel if presents,
- current argument and its value,
- and the already specified arguments and its values

Usage:
```java
ConditionalAutocomplete autocomplete = new ConditionalAutocomplete(state -> {
    if (...) {
        return Arrays.asList(
            new Choice("One", 1),
            new Choice("Two", 2),
            new Choice("Three", 3)
        )
    }
    return null;
});
```

## Search autocomplete
Expects a datasource and searches for values in it based on the user input and the search type. It works like a search bar. There are different search types:
- For `STRING` option types
  - `STARTS_WITH`: Searches for strings that starts with the user input
  - `ENDS_WITH`: Searches for strings that ends with the user input
  - `CONTAINS`: Searches for strings that contains the user input
- For `LONG` option types
  - `GREATER_THAN`: Searches for numbers that greater than the user input
  - `LESS_THAN`: Searches for numbers that less than the user input

Settings:
- [`ignoreCase()`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/autocomplete/type/SearchAutocomplete.html#ignoreCase()): Ignores the case when searching for strings (This only can be used with `STRING` option types)
- [`limit(int)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/autocomplete/type/SearchAutocomplete.html#limit(int)): limits the displayed number of result
- [`minCharToSearch`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/autocomplete/type/SearchAutocomplete.html#minCharToSearch(int)): Sets the minimum number of characters that the input's lenght has to be
- [`sort(SortType)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/autocomplete/type/SearchAutocomplete.html#sort(me.s3ns3iw00.jcommands.argument.autocomplete.type.SearchAutocomplete.SortType)): Sorts the result by the type (`ASCENDING` or `DESCENDING`)

Usage:
```java
SearchAutocomplete autocomplete = new SearchAutocomplete(SearchAutocomplete.SearchType.CONTAINS, Arrays.asList(
    "Hello", "World"
))
.ignoreCase();
```

## Adding to autocomplete to argument
For that [`Autocompletable#addAutocomplete(Autocomplete)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/ability/Autocompletable.html#addAutocomplete(me.s3ns3iw00.jcommands.argument.autocomplete.Autocomplete)) method have to be used with an [`Autocomplete`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/autocomplete/Autocomplete.html) as parameter:
```java
autocompletable.addAutocomplete(autocomplete);
```