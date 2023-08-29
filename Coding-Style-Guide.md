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
## Variables

All variables should be verbose so it is clear what their job is. Always specify is a variable is private or public (or protected). Always use camel case (variableName), not other cases (variable_name, VariableName, variable-name) with the exception of constant variables which should be uppercase snake case (CONSTANT_NAME).

**Example:**
```c#
//Good variable examples
public int tardigradeCount;
public Elem squadType;
private bool isSelected;
const int MAXIMUM_SQUAD_SIZE = 10;

//Bad variable examples
int tardigrade_count;
public Elem type;
string name;
const int maxSize = 10;
```

Additionally, you will need to identify class variables with a prefix of '_' to avoid confusion when reading through functions.

**Example:**
```c#
public class DamageOnEnter : MonoBehaviour
{

    public float _damage;
    public LayerMask _damageMask;

    private void OnTriggerEnter(Collider other)
    {
        float newDmg = _damage;

        if (other.TryGetComponent<IDamageable>(out IDamageable otherObj))
        {
            if(other.TryGetComponent<TardigradeBase>(out TardigradeBase tard))
            {
                if (tard.GetElementType() == Elem.Fire)
                {
                    newDmg = 0;
                }
                else
                {
                    newDmg = _damage * 0.1f;
                }
            }

            otherObj.Damage(newDmg, Elem.Fire);
        }
    }
}
```

## Magic Numbers

Do not use 'magic numbers' in your code. Instead use variables to hold the numbers you need to use.

**Example:**
```c#
//Incorrect example
SquadBrain[10] squadList = GetSquadList();

for(int i = 0; i < 10; i++)
{
    squadlist[i].Populate();

    if(i == 9)
    {
        squadList[i].isLast = true;
    }
}

//Correct example
const int MAX_SQUAD_COUNT = 10;

SquadBrain[MAX_SQUAD_COUNT] squadList = GetSquadList();

for(int i = 0; i < MAX_SQUAD_COUNT; i++)
{
    squadlist[i].Populate();

    if(i == MAX_SQUAD_COUNT - 1)
    {
        squadList[i].isLast = true;
    }
}
```

Typically, the numbers '0' and '1' are not considered magic numbers, however they can be if you really try, so be conscientious. There are also other situations where any number might not be considered a magic number, but those are usually specific circumstances.

## Whitespace

Appropriate use of whitespace increases readability of code, making it easier to go back and read your own code, and easier for others to read your code.

**Example:**
```c#
//**********Incorrect examples**************

/* 1. */

float newHealth =health-1; //the equation becomes harder to understand at a glance without spaces

/* 2. */

if (!primary.activatable) return; //while this code runs well, it can be easy to skip over when reading through and miss an important line of code
base.PrimaryAbility();
DamageOnEnter explosion = Instantiate(abilityPrefab, transform.position, Quaternion.identity).GetComponent<DamageOnEnter>();
explosion._damage = damage;

/* 3. */ //This whole chunk has little to no whitespace between any lines of code. This slows down the process of reading the code, especially for someone unfamiliar with it.

    /// <summary>
    /// Purpose: Calculates the effectiveness modifier
    /// </summary>
    /// /// <returns> The modifier for type taking damage from dmgType</returns>
    public static float CalculateEffectiveDMG(Elem type, Elem dmgType)
    {
        int row = (int)type;
        int col = (int)dmgType;
        return table[row][col];
    }
    /// <summary>
    /// Purpose: Calculates the damage taken based on type effectiveness
    /// </summary>
    /// /// <returns>The calculated damage</returns>
    public static float CalculateEffectiveDMG(Elem type, Elem dmgType, float dmgNum)
    {
        float modifier = CalculateEffectiveDMG(type, dmgType);
        return modifier * dmgNum;
    }

//**********Correct examples**************

/* 1. */

float newHealth = health - 1; //spacing it out makes it more legible, reduces time spent looking at this line of code.

/* 2. */ //Using brackets on every loop or if-statement increases readability. Adding space between lines of code also helps, only grouping related chunks of code

if (!primary.activatable)
{ 
    return;
}

base.PrimaryAbility();

DamageOnEnter explosion = Instantiate(abilityPrefab, transform.position, Quaternion.identity).GetComponent<DamageOnEnter>();
explosion._damage = damage;

/* 3. */ //Functions should always have white space left above them (or above their documentation in this case). return statements should be isolated from the surrounding code to make them more noticeable.

    /// <summary>
    /// Purpose: Calculates the effectiveness modifier
    /// </summary>
    /// /// <returns> The modifier for type taking damage from dmgType</returns>
    public static float CalculateEffectiveDMG(Elem type, Elem dmgType)
    {
        int row = (int)type;
        int col = (int)dmgType;

        return table[row][col];
    }


    /// <summary>
    /// Purpose: Calculates the damage taken based on type effectiveness
    /// </summary>
    /// /// <returns>The calculated damage</returns>
    public static float CalculateEffectiveDMG(Elem type, Elem dmgType, float dmgNum)
    {
        float modifier = CalculateEffectiveDMG(type, dmgType);

        return modifier * dmgNum;
    }


```