RTLSDR-Airband's configuration is a bunch of variables and values assigned to them:

```
some_integer_variable = 5;
floating_point_variable = -3.5;
string_variable = "this is text";
```

That's all about scalar variables. But there are also compound variables - lists and groups. List is an ordered sequence of values of any scalar type, enclosed in parentheses:

```
my_list = ( 5, 10, 15, "text" );
```

A group is an unordered set of named variables and their values

```
my_group: {
  integer_variable = 0;
  text_variable = "some text";
};
another_group: {
  integer_variable = -5;
  list_variable = ( 0, 1, 2 );
};
```

Lists can contain groups as their elements:

```
a_list_of_groups = (
  group1: {
    some_var = 3;
  },
  group2: {
    another_var = "hello";
    one_more = 10;
  }
);
```

Groups inside lists can be anonymous, ie. their names might be ommitted:

```
a_list_of_groups = (
  {
    some_var = 3;
  },
  {
    another_var = "hello";
    one_more = 10;
  }
);
```

This is how hierarchical configuration structure is built. A few things to note:

* A colon `:` may be used instead of equal sign `=` basically anywhere,
* There must be a semicolon `;` at the end of each variable assignment (scalar or compound),
* List elements must be separated with commas,
* There must be no comma after the last element of the list (ie. before the closing parenthesis),
* The amount of white spaces and newlines is unimportant.

Now let's head on to [[General configuration file structure]].