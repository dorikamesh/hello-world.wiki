
# 1) Stage One
## a) Initialization

Facilitate use of a userProfileMap that maps this services settings to the frameworks in use, e.g. Cubi, CodeIgneiter, CakePHP userprofile objects/arrays

|REQUIREMENT   |   DESIGN|DESCRIPTION|
|---|---|---|
| The service should be initialized with an array containing username, password,hash algorithm, password_history,  date_joined array log,is_locked,time_locked, is_first_login_after_reset | private array userprofile | an array to store all the users data |
| | final protected initializeProfile|a method which initializes the users data, as well as validate it. It is key as it initializes the service with external data. User must manipulate their userprofile map to enable this service utilize it |

# 1) Password Entropy

|REQUIREMENT    |   DESIGN|NOTES|
|---| ---| ---|
| The class should have a default (and base) password entropy setting, for which if any weaker one is set shall not be accepted. | private array attribute | store default settings |
| |The array indices int min_pass_len | minimum password length | 
| |array uppercase bool toggle int min_upper_len | the uppercase settings -toggle this on or off ,number of chars required of upper,or means no restriction (at least one) |
| |array lowercase bool toggle int min_lower_len | the lowercase settings , toggle this on or off , number of chars required of lower, or 0 means no restriction (at least one) |
| |array numbers bool toggle int min_numbers_len | the numbers settings , toggle this on or off , number of digits required of numbers, or 0 means no restriction (at least one) |
| |array special bool toggle int min_special_len  | the special character settings  toggle this on or off  number of  special chars required of lower, or 0 means no restriction (at least one) |
| | final protected bool override attribute |
| | private initialize base entropy | allow the base entropy usage to be overridden e.g. in a case where we are not in production environment |
| | final protected get base entropy, returns the entropy array as an array | method to initialize the base entropy to the default settings which are a minimum requirement  method to return the base entropy data structure |
| The user defined entropy setting should be a mirror of the base entropy setting | private array attribute store udf settings |
| |final protected set udf entropy, accepts array or object implementing Array Access interface | method to store a user array of requirements |  
| | final protected get udf entropy, returns the entropy array as an arr | return the udf entropy array as an array |
| There should be a flag that allows the use of this base password entropy setting to be overridden, to check if the udf is weaker and revert to the base, or to return an error if udf setting is not of required level |  final protected set base entropy override | set the toggle flag that switches base entropy enforcement on or off | 
| | final protected get base entropy override | get the current value of the toggle flag that switches base entropy enforcement on or off |
| There should be an error message string builder that brings up the error message to be returned in the exception based on the issues found in a password |  private array  or implements Array Interface entropyValidationResults | store results of the validation as we perform them one by one | 
| | get entropyValidationResults |  Get entropy validation results from the private array |
| | final protected validate entropy | validate the entropy of a provided password | 
| | private regex build pattern | build a snippet of regex for validation |

## 2) Simultaneous Logins

REQUIREMENT    |    DESIGN|NOTES

|--- |---| ---|
| Add ability to choose number of simultaneous logins allowed for users | private userSimultaneousLogins(with setter and getter) | Attribute that stores the users simultanesous login limit, whose default is 1 | 
| | private group Simultaneous Logins(with setter and getter) | Attribute that stores the groups simultaneous login limit, whose default is 0 (all users in a group can access) | 
| | private max User Simultaneous Logins (with setter and getter | Attribute that stores maximum simultaneous logins user can have. This defaults to 2 | 
| |  private max Group Simultaneous Logins(with setter and getter) | Attribute that stores maximum simultaneous logins group users can have. This defaults to 0. No maximum (allow all users in the group) | 









 






 
   






