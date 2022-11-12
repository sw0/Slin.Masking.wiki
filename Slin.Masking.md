# Overview
Masking sensitive information is a mandatory to meet compliance or security requirements, either on UI or in logs. `Slin.Masking` provides fundamental and powerful implementations to mask sensitive information in .NET applications. It supports:
* Sensitive string in-place masking
* Object masking
* Formatted data masking, like JSON format, XML format and URL.

If you're using NLog for logging, you can directly use `Slin.Masking.NLog`, 

Please report issues when you encountered problems using it. 

# Get Started
## Firstly, you need to install the package
```
dotnet add package Slin.Masking
```

## Introduction of masking formats
Please refer to page [Masking Format](https://github.com/sw0/Slin.Masking/wiki/Masking-Format) about masking format.

## Basic Usages
### Introduction of masking formats
Please refer to page [Masking Format] about masking format

### In-place sensitive string masking
There is built-in extension method `Mask`, so you can use it as you want:

Example 1, mask all characters
```csharp
var ssn = "101123456";
var masked = ssn.Mask(); //ssn.Mask("*")
Console.WriteLine(masked);
//output: *********
```

Example 2, mask some of the characters
```csharp
var cardNumber = "5148000011113333";
var masked1 = cardNumber.Mask("####********####");
Console.WriteLine(masked1);
//Output: 5148********3333

var masked2 = cardNumber.Mask("L4R4");// upper case of **L**eft and **R**ight.
Console.WriteLine(masked2);
//Output: 5148********3333
```

```
var firstName = "Steve";

var masked = firstName.Mask("L2"); 
Console.WriteLine(masked);
//output: St***
```

### Object masking
To masking object, we need to know which properties are sensitive properties. To do this, we need to know the definitions of sensitive keys and the masking format for them.

  