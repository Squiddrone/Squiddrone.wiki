# Comment styles
When creating doxygen annotations the comment styles described below should be used.
## Documentation for classes, class members, files, etc.
Use multiline comment style.
Example:
```
/**
* @class BestClassInWorld 
* @brief This is the description for the best class in the world.
*
*/
class BestClassInWorld {
    public:
      /** 
      * @brief Default constructor may not be used.
      * 
      */
      /** 
      
      /** 
      * @brief This is the description for the best member function in the world.
      * 
      * @param my_first_parameter This is a description.
      * @param my_second_parameter This is also a description.
      * @return some_type This is a description of the functions' return value.
      */
      auto best_member_function_in_world(auto my_first_parameter, auto my_second_parameter) -> some_type;
};
```