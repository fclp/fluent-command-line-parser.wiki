## v1.2

### Functional Changes (!)

Some functional changes have been made which may impact existing behaviour.

A <code>InvalidOptionNameException</code> is now thrown when setting up an Option if:

- A specified long Option name is a single char in length.
- A specified long Option name contains <code>:</code> or <code>=</code> characters anywhere within it.

### Breaking Api Changes (!!)

Changes have been kept to a minimal with the following changes made:

- <code>Setup<T>(string, string)</code> has been made obsolete, being replaced instead with <code>Setup<T>(char, string)</code>. This is to better reflect through the Api that short Options should be a single character only.
- <code>Setup<T>(string)</code> is no longer used to setup an Option with only a short name. Instead it is used to setup an Option with only a long name. If you require to setup an option with a short name only you should use the <code>Setup<T>(char)</code> overload instead.