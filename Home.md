# Here's a list of what you can find by namespaces:
## CollectionHelper:
this contains the following Classes:
### CollectionHelper:
static class with the following methods:

int FindSmallest(int[])                     returns the smallest number on a int array

int SumAll(int[])                           returns the sum of all the array

int CountOf(string[] input, string text)    returns how many times the string text was found on the array input

### Grid<T>:
static class that's supposed to carry a table of any object, but i don't garantee this work it's a wip

T Next()                       returns the next elent on the grid (T represents the object you sended to the class)

bool IsNext()                  if there is other element on the grid returns true else false

void Add(T o)                  adds a new element to the grid on the next available position if there is not space it extends it

void ExpandByStep(int step)    adds the specified number of rows and cloumns

void ExpandByStep()            expands the grid by the already stored steps

T[] GetRow(int idx)            returns the specified row

public T[] GetColumn(int idx)  returns the specified column

public T ElementAt(int CellID) returns the elemnt at a specified index (left to right and starts counting from the first row)

## NumericHelpers:
### NumericParser:
double getMultiplier(string s) returns the multiplier that corresponds to the International System of Units (ISU) multiplier sended

int getInt(string s)              returns an int, but you can send realy nasty stuff and it wont crash your program

int getIntSmart(string s)         returns an int, but you can send a ISU multiplier like M (Mega) or Y (Yotta) or y (yocto)

double getDouble(string s)        the same as getInt(string s) but the double version

double getDoubleSmart(string s)   the same as getIntSmart(string s) but the double version

int getIntByDelimiters(string input, string del1, char del2)  returns an integer that's between del1 and del2 inside of input

string GetSIUMultiplier(double value) returns a nice human readable and rounded value

string GetSIUMultiplier(double value, bool rounded, int QuantityOfToRound) return a nice human readble value with some options that explain themselves

## StringHelper.NumericStringHelper
### NumericStringExtensions
adds some useful functions to the string class

bool IsDigit(this String str, int index) returns if the specified index of the string is a digit

string AbsIntNumericFormatting(this String s) returns a nice machine readable numeric string with absolute value and no commas, useful to avoid crashes when converting a string or when filtering a textbox

string NumericFormatting(this String s) returns a nice machine readable numeric string with ONE comma (if there is any) replaces any dot with a comma and only one comma and if there is any dash (-) (minus) puts only one in front of the string (this is useful to avoid crashes when converting strings to numbers)

## StringHelper.TextStringHelper
### StringExtensions
adds some useful functions to the string class

int CountCharsToDelimiter(this String str, string[] del) counts the number of character to the first encounter with any of the sended delimiters

string SubstrByDelimiters(this String input, string del1, char del2) returns a substring with two delimiters

int CountCharsToDelimiter(this String input, char del) counts the number of character to the first encounter with the sended delimiter

int CountCharsToDelimiter(this String input, string del) counts the number of character to the first encounter with the sended delimiter

int CountCharsToDelimiter(this String input, string del, int offset) counts the number of character to the first encounter with the sended delimiter with an offset

int CountCharsToDelimiter(this String input, char del, int offset) counts the number of character to the first encounter with the sended delimiter with an offset

CountText(this String str, string find) counts the times a string is found inside the other

string[] Explode(this String str, string del) a very well known function that i had to write myself 'cause C# does not have it

that's all that i consider useful and useable that this library has except for the Grid class, i'm lazy and i actually don't know if it works, (at least it compiles so don't worry about having to remove it if you want to compile the class library)