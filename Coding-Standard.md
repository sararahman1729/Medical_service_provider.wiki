# Coding Standards (Python)

##  Variable Names:

* Format: Variables should be named in lowercase with underscores between words.
* Boolean Variables: Use prefixes like is_, has_, and have_ when naming Booleans to indicate predicates.
* Examples:
 *  price_of_tea_in_china
 * is_student = True
 * has_access = False


# Constants Names:
* Definition: Constants are typically defined at the module level.
* Format: Constants should be in ALL CAPS with underscores separating words.
* Examples:
* MAX_OVERFLOW
* TOTAL_ITEMS



# Method Names:
* Format: Methods should also be in lowercase with underscores between words.
* Example:
 1. def calculate_total():
    print("Calculates total")


# Package and Module Names:
* Format: Names should be short and lowercase. If multiple words are necessary, underscores should be used.
* Examples:
* utilities
* data_processing



# Class Names:
* Format: Use PascalCase (or CapWords) for class names.
* Example:
1.  class ShoppingCart
def __init__(self, items):
        self.items = items



# Exception Names:
* Convention: Since exceptions are classes, use the PascalCase format. Include the suffix "Error" if the exception class represents an error.
* Example:

* class DatabaseError(Exception):
pass


# Indentation:
* Standard: Use 4 spaces per level of indentation.
* Example:
* if is_valid and has_permission:
    process_data()