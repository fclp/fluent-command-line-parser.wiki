## v1.2

### Setup Option by specifying long name only

In v1.1 and earlier, to setup an Option a short name must always be supplied. This has now been changed so Options with only long names can be created.

### Better Option Validation

The validation invoked when setting up new Options has been re-factored and improved. More meaningful error message will now be thrown when called with invalid data.

### Functional Changes (!)

Some functional changes have been made which may impact existing behaviour.

A `InvalidOptionNameException` is now thrown when setting up an Option if:

- A specified long Option name is a single char in length.
- A specified long Option name contains `:` or `=` characters anywhere within it.

### Breaking Api Changes (!!)

Changes have been kept to a minimal with the following changes made:

- `Setup<T>(string, string)` has been made obsolete, being replaced instead with `Setup<T>(char, string)`. This is to better reflect through the Api that short Options should be a single character only.
- `Setup<T>(string)` is no longer used to setup an Option with only a short name. Instead it is used to setup an Option with only a long name. This will initially result in an `InvalidOptionNameException` raised when the method is invoked as long names must now be longer than a single character in length. If you require to setup an option with a short name only you should use the `Setup<T>(char)` overload instead.