# Introduction [![Analytics](https://beaconimagepaass.appspot.com/UA-116276466-2/wiki/developer-handbook/unittests?pixel)](https://github.com/spaulaus/ga-beacon)
Unit tests test functions. Functions have the same definition as in mathematics : F(X) = Y. The unit test will check to 
make sure that this equation always holds true. 

# Example
Consider a function that adds two numbers:

```c++
double Add (const double &a, const double &b) {
    return a + b;
}
```

We would like to test that we always return the proper value. A test may look like the following 

```c++
TEST(Add) {
    double a = 4.;
    double b = 5.;
    CHECK_EQUAL(a+b, Add(a,b));
}
```
What we would like to do is make sure that we have error handling in all of the functions. We can modify the above 
example to be this

```c++
double AddPositiveNumbers (const double &a, const double &b) {
    return a + b;
}
 
TEST(AddPositiveNumbers) {
    double a = 4.;
    double b = -5.;
    CHECK_THROW(AddPositiveNumbers(a,b), invalid_argument);
}
```
What would be the result of this test? How could we modify the function to pass the test?