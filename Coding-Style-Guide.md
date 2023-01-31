# Coding Style Guide

>Style guides are often used in studios and businesses in order to enforce clean and readable code in their software.
>This is beneficial to any software project because it helps other developers working with you more easily read your code and utilize it.
>Additionally, if someone else is assigned to modify, or add to your code, they will be able to more quickly figure out how everything works.

## Script Header

In a comment type the name of the person who created the script,the person who last edited the script with the date, and a summary of the purpose of the script.

**Example:**
```c#
//Created by: Marshall Krueger
//Last edited by: Nate Howard 01/30/23
//Purpose: This script manages the game character, which includes movement, interactions, and attacks.
#include UnityEngine;
```
## Function Header

Using intellisense comments(shown below) document the purpose of each function in a script.

**Example:**
```c#
/// <summary>
/// Purpose: Check if character is weak to a specified element type
/// </summary>
/// <param name="elementType">an enum ElementType</param>
/// <returns>true if character is weak to the specified element</returns>
public bool CheckForWeakness(ElementType elementType)
{
    <Code for check>
}
```