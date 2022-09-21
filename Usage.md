This page shows how you can use [cjson](https://github.com/joshiayush/cjson/) and its internal libraries in your project.

# StringStream

The instance instantiated through this structure allows you to stream data of any type to itself. This functionality is useful for parsing data which `JSON` parsing requires a lot.

* Using `StringStream` to allocate empty string.

  ```C
  #include <stdio.h>
  #include <cjson/data/sstream/sstream.h>

  int main(void) {
    // Returns a (null) terminated string that is allocated dynamically.
    StringStream sstream = StringStreamAlloc();
    // Print a (null) terminated string.
    printf("%s", sstream.data);
    return 0;
  }
  ```

* Using `StringStream` to allocate `const char*`.

  ```C
  #include <stdio.h>
  #include <cjson/data/sstream/sstream.h>

  int main(void) {
    StringStream sstream = StringStreamStrAlloc("foo");
    // Print "foo".
    printf("%s", sstream.data);
    return 0;
  }
  ```

* Using `StringStream` to allocate exactly `N` bytes of a `const char*`.

  ```C
  #include <stdio.h>
  #include <cjson/data/sstream/sstream.h>

  int main(void) {
    StringStream sstream = StringStreamStrNAlloc("foobar", 3);
    // Print "foo".
    printf("%s", sstream.data);
    return 0;
  }
  ```

