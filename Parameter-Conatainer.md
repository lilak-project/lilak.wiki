`LKParameterContainer` class is parameter container for lilak project. 
It is just a list of parameters (`name` `value` `comment`) with methods those are useful to handle parameters.

# Creatating parameter container
Easiest to way of using parameter container is giving input parameter file. One can print out parameters using `Print()` method. Getters are used to get parameters out of parameter container. T
```cc
auto par = new LKParameterContainer("parameter_file_name");
par -> Print();

int     index = par -> GetParInt("index");
double  value = par -> GetParDouble("value");
TString input = par -> GetParString("input");
```

# Parameter file
Parameter file is list of `header` `name` `value` `comment`
- `header` : `header` is optional and it does not have to be used in general. There are three headers that can be used `#` `*` and `@`.
  - `#` : The whole line comment.
  - `*` : `*` makes the parameter a temporary parameter. Temporary parameter can be used as usual. But the parameter will not be copied when `LKRun` is trying to copy the parameter container from input file to ouput file.
  - `@` : `@` header makes conditional parameter. If `@` header is set, the container will look for registerd parameters with `name` or `value` that has the same value of input `group`. If any is found, the parameter will be registered. If not, the parameter will be ignored.
  - `<<` : `<<` header notes that other 
- `name` : `name` is name of the parameter. One can set `group` using `/`. Group does nothing until `@` header is set.
- `value` : `value` is value of the parameter. 
  - One do not have to use `"` to define string parameter.
  - All parameters are stored in a form of `TString` and converted into specific type when getter is called.
  - Array parameter can be set by separating each element with space.
  - Value of other parameters can be referenced using `{parameter_name}` 
example parameter file:
```python
<<                /file/to/add.par  # this is comment
size              100
dimension         50 60 70
title             this is title 5
length            {dimension[2]}+10
color             kRed+1
using             e{hostuser}
@host1.user1/par  value1  # this parameter will be set if e{hostuser} is host1.user1
@host2.user2/par  value2  # this parameter will be set if e{hostuser} is host2.user2
@host3.user3/par  value3  # this parameter will be set if e{hostuser} is host3.user3
*LKRun/RunName    exp 11  # this parameter will last only within the first file that parameter was set
```


# Writting parameter file

## [comment]
 - Comments should start with "#". Lines starting with "#" are ignored.

## [name] and group
 - [name] should not contain empty spaces.
 - [name] can set group using "/". ex) group/name
 - When adding another parameter file, start [name] with "<<". ex) <<, <<par_file, <</par_file
 - If user want to define parameter but do not want to transfer parameter from input file to output file through LKRun,
   use "*" infront of [name]. ex) *name value
 - When user wants to define parameter when group name is defined as parameter-name or parameter-value,
   use "@" infront of [name]. ex) @group/name value

## [value]
 - [value] can be a single value or a list of values.
 - If [value] is a list of values, they should be separated by empty spaces.
 - [value] can reference other parameters values using {...}. ex) {[name]}, {[name][1]}.
 - [value] can reference environment variable using e{...}. ex) e{ROOTSYS}, e{HOME}, e{LILAK_PATH}

## exmpale parameter file
 <<           /file/to/add.par
 size         100                       # this is comment
 dimension    50 60 70
 title        this is title 5
 color        kRed+1
 length       {dimension[2]}+10
 using        e{hostuser}
 @host1.user1/par  value1  # this parameter will be set because it was defined previously
 @host2.user2/par  value2  # this parameter will not be set
 @host3.user3/par  value3  # this parameter will not be set
 *LKRun/Tag   test    # this parameter will last only within the first file that parameter was set.

## Get parameter

The type of parameters are decided when Getter is called.
Featured types: TString, int, double, bool, TVector3, Color_t, Width_t, Size_t.

GetParInt("size") will return parameter value 100 as int type,
GetParString("size") will return parameter value 100 as TString type,
GetParString("title") will return TString type "this is title"
GetParString("title",0) will return TString type "this"
GetParString("title",3) will return TString type "5"
GetParDouble("title",3) will return double type 5
GetParDouble("length") will return double type 80
GetParString("length") will return TString type "70+10"
GetParV3("dimension"), will return TVector3(50,60,70)
With GetParColor("color") will return Color_t(int) type 633

GetParV3 use the first 3 values as the x, y, and z coordinates of the return value TVector3(x,y,z).
The root color keyword will be converted from kRed+1 to an integer value 633 when GetParColor is called.