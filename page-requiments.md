
# 1) Stage One
## a) Initialization

Facilitate use of a userProfileMap that maps this services settings to the frameworks in use, e.g. Cubi, CodeIgneiter, CakePHP userprofile objects/arrays

|REQUIREMENT   |   DESIGN|DESCRIPTION|
|---|---|---|
| The service should be initialized with an array containing username, password,hash algorithm, password_history,  date_joined array log,is_locked,time_locked, is_first_login_after_reset | private array userprofile | an array to store all the users data |
| | final protected initializeProfile|a method which initializes the users data, as well as validate it. It is key as it initializes the service with external data. User must manipulate their userprofile map to enable this service utilize it |

# 1) Password Entropy

|REQUIREMENT    |   DESIGN|NOTES|
|---|---|---|
|The class should have a default (and base) password entropy setting, for which if any weaker one is set shall not be accepted.|private array attribute|store default settings|
||The array indices int min_pass_len|minimum password length| 
|||array uppercase bool toggle int min_upper_len|the uppercase settings|toggle this on or off|number of chars required of upper, or means no restriction (at least one)|
||||array lowercase bool toggle int min_lower_len|
|||||array numbers bool toggle int min_numbers_len|
||||||array special bool toggle int min_special_len|
|||||||final protected bool override attribute|
|||||||||private initialize base entropy|
||||||||||final protected get base entropy, returns the entropy array as an array|





 
   






