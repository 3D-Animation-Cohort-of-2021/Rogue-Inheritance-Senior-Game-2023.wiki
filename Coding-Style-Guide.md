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
## Variables and Magic Numbers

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