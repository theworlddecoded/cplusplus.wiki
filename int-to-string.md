### Alternative to C++ 11 function to_string()
```c++
//require #include <sstream>

string int_to_string(int value)
{
  ostringstream str;
  str<<value;
  return str.str();
}
```