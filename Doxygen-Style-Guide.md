# Comment styles

When creating doxygen annotations the comment styles described below should be used.

## Documentation for classes, member functions, files, etc.

Use multiline comment style.

Avoid restating the information that can be inferred from the API name.

Example:

```cpp
/**
 * @brief This is the description for the best class in the world.
 */
class BestClassInWorld {
  public:
    /**
     * @brief This is the description for the best member function.
     *
     * @param my_first_parameter This is a description.
     * @param my_second_parameter This is also a description.
     *
     * @return some_type This is a description of the functions' return value.
     *
     */
    auto best_member_function(auto my_first_parameter, auto my_second_parameter) -> some_type;
};
```

## Documentation for data members, definitions, etc.

Use single line comment style.

Example:

```cpp
struct my_struct{
  /// This is the first description.
  first_member;
  /// This is the second description.
  second_member;
};
```
