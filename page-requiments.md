
# **1) Stage One**
## **a) Initialization**

**Facilitate use of a user Profile Map that maps this services settings to the frame works in use, e.g. Cu-bi, CodeIgneiter, CakePHP user profile objects/arrays**

**Initialization**

| REQUIREMENT | DESIGN|DESCRIPTION |
|---|---|---|
| **The service should be initialized with an array containing username, password,hash algorithm, password_history,  date_joined array log,is_locked,time_locked, is_first_login_after_reset** | private array user profile | an array to store all the users data |
| | final protected initialize Profile|a method which initializes the users data, as well as validate it. It is key as it initializes the service with external data. User must manipulate their user profile map to enable this service utilize it |

# **1) Password Entropy**

| REQUIREMENT | DESIGN|NOTES |
|---|---|---|
| The class should have a **default** (and base) password entropy setting, for which if any weaker one is set shall not be accepted. | private array attribute | store default settings |
| |The array indices int min_pass_Len | minimum password length | 
| |array uppercase bool toggle int min_upper_Len | the uppercase settings -toggle this on or off ,number of chars required of upper,or means no restriction (at least one) |
| |array lowercase bool toggle int min_lower_Len | the lowercase settings , toggle this on or off , number of chars required of lower, or 0 means no restriction (at least one) |
| |array numbers bool toggle int min_numbers_Len | the numbers settings , toggle this on or off , number of digits required of numbers, or 0 means no restriction (at least one) |
| |array special bool toggle int min_special_Len  | the special character settings  toggle this on or off  number of  special chars required of lower, or 0 means no restriction (at least one) |
| | final protected bool override attribute |
| | private initialize base entropy | allow the base entropy usage to be overridden e.g. in a case where we are not in production environment |
| | final protected get base entropy, returns the entropy array as an array | method to initialize the base entropy to the default settings which are a minimum requirement  method to return the base entropy data structure |
| The user defined entropy setting should be a mirror of the base entropy setting | private array attribute store udf settings |
| |final protected set udf entropy, **accepts array or object implementing Array Access interface** | method to store a user array of requirements |  
| | final protected get udf entropy, returns the entropy array as an arr | return the udf entropy array as an array |
| There should be a flag that allows the use of this base password entropy setting to be over ridden, to check if the udf is weaker and revert to the base, or to return an error if udf setting is not of required level |  final protected set base entropy override | set the toggle flag that switches base entropy enforcement on or off | 
| | final protected get base entropy override | get the current value of the toggle flag that switches base entropy enforcement on or off |
| There should be an error message string builder that brings up the error message to be returned in the exception based on the issues found in a password |  private array  or implements Array Interface entropy Validation Results | store results of the validation as we perform them one by one | 
| | get entropy Validation Results |  Get entropy validation results from the private array |
| | final protected validate entropy | validate the entropy of a provided password | 
| | private regex build pattern | build a snippet of regex for validation |


 The base entropy setting should be an array 

 The base entropy setting array should contain minimum password length in characters
 
 The base entropy setting should contain an array for toggling whether to require uppercase letters and also a setting for the minimum number of uppercase letters, if needed 

  The base entropy setting should contain an array for toggling whether to require lowercase letters and also a setting for the minimum number of lowercase letters, if needed 

 The base entropy setting should contain an array for toggling whether to require numbers and also a setting for the minimum number of numbers, if needed 

 The base entropy setting should contain an array for toggling whether to require special characters and also a setting for the minimum number of special characters, if needed
 
 The base entropy setting should contain an array for toggling whether to require that the username shall not be part of the password
 
 The base entropy setting should contain an array for toggling whether to require that part of the users name shall not be part of the password

 For any setting that can be toggled and also has a minimum number of characters required, a value of 0 means that we are not regulating the minimum number of characters that should be included.

 The user defined (udf) entropy setting should be injected to the class as an array or any object that implements the array interface

Stage 2: Allow one to define the percentage of the username or users name that cannot match the password 
Stage 2: The password should not be, or contain an anagram of the username or part of the users name
Stage 2: Combination of anagram and percentage use can be used (this is very extreme and could lead to password fatigue :P)
 
_passwords must be at least six characters long._
_Passwords must contain at least three of the following four classes of characters_
           _Upper case letters (A, B, C, ... Z)_ 
           _Lower case letters (a, b, c, ... z)_ 
           _Numbers (0, 1, 2 ... 9)_ 
           _Non-alphanumeric characters (punctuation symbols)_ 
 _Passwords can not match your username or part of your full name listed for the account._ 

# **2) Simultaneous Logins**

| REQUIREMENT | DESIGN|NOTES |
|---|---|---|
| **Add ability to choose number of simultaneous logins allowed for users.** | private user Simultaneous Logins(with setter and getter) | Attribute that stores the users simultaneous login limit, whose default is 1 | 
| | Private group Simultaneous Logins(with setter and getter) | Attribute that stores the groups simultaneous login limit, whose default is 0 (all users in a group can access) |
| | Private max User Simultaneous Logins (with setter and getter) | Attribute that stores maximum simultaneous logins user can have. This defaults to 2 | 
| | Private max Group Simultaneous Logins(with setter and getter) | Attribute that stores maximum simultaneous logins group users can have. This defaults to 0. No maximum (allow all users in the group) | 
| There should be an error message string builder that brings up the error message to be returned in the exception based on the issues found the maximum allowed logins | private array  or implements Array Interface max login Validation Results | store results of the validation as |  Get entropy validation results from the private array | 
| | final protected validate Max logins | validate the validity of  the max logins |

# **3) Login Devices**
| REQUIREMENT | DESIGN|NOTES |
|---|---|---|
| **Add ability to choose the  particular devices users are supposed to log in from** | private array / (Implements Array Interface)user Devices(with setter and getter) | Attribute that stores the devices user is allowed to login from . Default is 1, which means any device. 0 means none of the devices in a device group. Device groups are OS (operating system), Browsers, Tablets, Mobiles |
| | private array / (Implements Array Interface)group Devices(with setter and getter) | Attribute that stores the devices user is allowed to login from. Default is 1, which means any device. 0 means none of the devices in a device group. Device groups are OS (operating system), Browsers, Tablets, Mobiles. All user groups will be analyzed and the strongest group chosen e.g. guest profile cannot overdo stronger profile |
| There should be an error message string builder that brings up the error message to be returned in the exception based on the issues found the allowed login devices | private array or implements Array Interface user device Validation Results | store results of the validation as we perform them one by one | 
| | get user device Validation Results | Get user device validation results from the private array | 
| | final protected validate user Devices | validate the validity of  the allowed devices |

# **4) Login Host / IP**

| REQUIREMENT |DESIGN|NOTES |
|---|---|---|
| **Add ability to choose user allowed login IP/host** | private array / (Implements Array Interface)user Hosts(with setter and getter) | Attribute that stores the hosts a group is allowed to log in from. Can be IP addresses or host names (We’ll need to call helper function to validate these names). | 
| | private array / (Implements Array Interface)group Hosts(with setter and getter) | 
| There should be an error message string builder that brings up the error message to be returned in the exception based on the issues found the allowed login hosts |  private array or implements Array Interface host Validation Results | store results of the validation as we perform them one by one |
| | get host Validation Results | Get user device validation results from the private array |
| | final protected validate user Hosts | validate the validity of  the allowed devices |

Attribute that stores the hosts a user is allowed to log in from. Can be IP addresses or host names. (We’ll need to call helper function to validate these names). These super-cede group settings Should have two indices
  - hosts
  - addresses

# **5) 6) and 7)  Allowed Login Days and Time, and Tenor**

| REQUIREMENT | DESIGN|NOTES |
|---|---|---|
| **Add ability to choose user  allowed login days and time** | private array / (Implements Array Interface) user Days(with setter and getter) | The days a user is allowed to log in. These are 0-6, with 0 being Monday. Should have indices of 0,1,2,3,4,5,6 | 
| | private array / (Implements Array Interface) group Days(with setter and getter) | These are the days a users group is allowed to log in. These are 0-6. They will be aggregated to determine total login days e.g. can be allowed to log in Monday to wed in accounts, and Thur to Fri in risk (intern), accumulating in Mon to Fri access | 
| |  private array / (Implements Array Interface) user Time(with setter and getter) | The start and end time of a users log in allowance. Array indices are “start” and “end”, which take time string e.g. 07:00 and 23:59. These super-cede group        times | 
| |  private array / (Implements Array Interface) group Time(with setter and getter) |  * Stage 2. Allow identifying which group profile is in the current session, including resolving conflicts with multiple groups allowed based on day and time. Before |
| | private integer user Tenor(with setter and getter) |  This is an integer, representing the  groups tenor. 0 means permanent users and is the default. | 
| There should be an error message string builder that brings up the error message to be returned in the exception based on the issues found the login days allowed | private array or implements Array Interface host Validation Results | store results of the validation as we perform them one by one |
| | get host Validation Results | Get user device validation results from the private array |
| |  final protected validate user Hosts | validate the validity of  the allowed devices |

Attribute that stores the hosts a user is allowed to log in from. Can be IP addresses or host names. (We’ll need to call helper function to validate these names). These supercede group settings Should have two indices
  - hosts
  - addresses 12

# **8) Password reset application (EXTENDS I) Password Entropy)**

| REQUIREMENT |DESIGN|NOTES |
|---|---|---|
| **Add ability to reset a users password** | private string default Password (with setter and getter) | The default password to which users passwords are set |
| | Private string reset Password (with setter and getter) | A reset password, manually typed in by the admin, or generated by system random password generator  * Stage 2. Allow inbuilt random password generator, configurable to various entropies
| There should be an error message string builder that brings up the error message to be returned in the exception based on the issues found the login days allowed |  private array or implements Array Interface reset Validation Results | store results of the validation as we perform them one by one |
| | get reset Validation Results | Get user device validation results from the private array |
| | final protected validate password Reset |  validate the validity of  the password reset |

Attribute that stores the hosts a user is allowed to log in from. Can be IP addresses or host names. (We’ll need to call helper function to validate these names). These supercede group settings Should have two indices
  - hosts
  - addresses 13

# **9) Ability to AUTOMATICALLY lock out a users account based on violations**

| REQUIREMENT |DESIGN|NOTES |
|---|---|---|
| **Lock out a users account (and optionally for a period of time or until an admin unlocks it) based on violation of system rules** | private integer seconds Lockout (with setter and getter) | The number of seconds for which to lockout a users account |  
| | Private integer attempts Thresh hold (with setter and getter) | The thresh hold of user login attempts at which a users account is locked out |
| |  private array or implements Array Interface user Lockout Rules | The system rules for which a user may be locked out for. have indices for  - attempts - location The attempts counter must be incremented on each violation of rules in all validations.And the lockout Validation Results method called to evaluate whether the user account should be locked |
| | private function lock User | Lock the user after violation of rules |
| | protected function unlock User | Unlock user before expiry of lock period, or on notification to administrator |
| There should be an error message string builder that brings up the error message to be returned in the exception based on the issues found the login days allowed | private array or implements Array Interface lockout Validation Results |store results of the validation as we perform them one by one |  
| | get lockout Validation Results | Get user lockout validation results from the private array |
| | final protected validate lockout | validate the validity of  the users lockout situation |

Attribute that stores the hosts a user is allowed to log in from. Can be IP addresses or host names. (We’ll need to call helper function to validate these names). These supercede group settings Should have two indices
  - hosts
  - address 14

# **10) 12) and 13) Two factor authentication and RSA One time Password and LDAP**

| REQUIREMENT |DESIGN|NOTES |
|---|---|---|
| **Implement Two factor authentication and RSA one time password option** | private integer authentication Method (with getters and setters) | The authentication method to use. Validate against the supported authentication methods |
| | private function set Authentication Method By Host() | 
| |  private function set Authentication Method By OS() |
| | private function set Authentication Method By Browser() |
| | private function set Authentication Method By Device() |
| | private array or implements Array Interface supported Authentication Methods | Indices are (defined constants or enums)- * PASSWORD - LDAP - OATH_TOKEN GRID - OATH_HOT P - OATH_TOT P - SECURED |
| | protected function authenticate Login() | This method implements strategy pattern by deciding which authentication methodology to call based on the settings |
| | private function authenticate Password Login() | 
| | private function authenticate Ldap Login() |
| | private function authenticate Oath Token grid Login() |
| | private function authenticate Oath Hotp Login() |
| | private function authenticate Oath Totp Login() |
| | private function authenticate Oath Secured Login() |
| | private function authenticate Ldap Login() |
| | private function authenticate Password Login() |
| | private integer attempts Thresh-hold (with setter and getter) |
| | private array or implements Array Interface user Lockout Rules |
| | private function lock User |
| | protected function unlock User |
| There should be an error message string builder that brings up the error message to be returned in the exception based on the issues found the login days allowed | private array or implements Array Interface lockout Validation Results | store results of the validation as we perform them one by one |
| | get lockout Validation Results | Get user lockout validation results from the private array |
| | final protected validate lockout | validate the validity of  the users lockout situation |

Attribute that stores the hosts a user is allowed to log in from. Can be IP addresses or host names. (We’ll need to call helper function to validate these names). These super-cede group settings Should have two indices
  - hosts
  - address 16

# **11. Password expiry frequency component**

| REQUIREMENT |DESIGN|NOTES |
|---|---|---|
| **Password expiry frequency component** | private array password History[] | The password history of the user |
| | private int udf Password Validity Days (with setter and getter) | The days for which a password is valid (with setter and getter) |
| | private int base Password Validity Days | private int base Password Validity Days |
| | private int udf Password Repeats (with setter and getter) | User defined password repeat attempts |
| | private int base Password Repeats | The base password repeats counter, which is default 5. If you use a value less than 5, then this attribute will be used as the password repeats limit |
 
Attribute that stores the hosts a user is allowed to log in from. Can be IP addresses or host names. (We’ll need to call helper function to validate these names). These super-cede group settings Should have two indices
  - hosts 
  - address 17

# **13. SSO {v1.1}**
# **14. The password hash algorithm should be at least sha256**

| REQUIREMENT |DESIGN|NOTES |
|---|---|---|
| **The password hash algorithm should be at least sha256** | private array safe Hash Algorithms[] | Array to store safe password has algorithms. Algorithms such as md5 and sha1 will not be included |
| | private string base Hash Algorithm | the default hash algorithm “sha256” as at time of writing | 
| | private string udf Hash Algorithm (with setter and getter) | The user defined hash algorithm |
| | * add other stuff like password salting etc |

Attribute that stores the hosts a user is allowed to log in from. Can be IP addresses or host names. (We’ll need to call helper function to validate these names). These supercede group settings Should have two indices
  - hosts
  - address 18
 
# **15. Enforce simple password option when an admin is resetting a users account**

| REQUIREMENT | DESIGN|NOTES |
|---|---|---|
| **Simple password option** | private bool simple Password Option | Toggle simple password option on and off. The instruction that this is a password reset is if an actual user who is admin sets password for another user. Admin cannot do this for admin but merely reset the password |
| | private string base Hash Algorithm | the default hash algorithm “sha256” as at time of writing |
| | private string udf Hash Algorithm (with setter and getter) | The user defined hash algorithm |
| | * add other stuff like password salting etc |

Attribute that stores the hosts a user is allowed to log in from. Can be IP addresses or host names. (We’ll need to call helper function to validate these names). These supercede group settings Should have two indices
  - hosts
  - address 19

# **17.Enforce password change on first log in when an admin changes a users account (not negotiable)**

| REQUIREMENT | DESIGN|NOTES |
|---|---|---|
| **Enforce password change on first log in when an admin changes a users account (not negotiable) | private bool is First Login After Reset** | Set to true if this is the users first login. This is determined by the system which stores this param in a secure table database side, and flushes the table often |
| | private function verify First Login After Reset() | Function to verify if this is the first log in after password reset |
| | private function expire Pending Reset() | Expire this password reset and set user status to suspended | 
| | private int first Login After Reset Wait Seconds | Number of seconds to wait for a user to reset his account before locking it again | 

Attribute that stores the hosts a user is allowed to log in from. Can be IP addresses or host names. (We’ll need to call helper function to validate these names). These supercede group settings Should have two indices
  - hosts
  - address 20

# **16 and 18. Enforce simple password generator**

| REQUIREMENT |DESIGN|NOTES |
|---|---|---|
| **Enforce simple password generator when resetting user accounts** | private bool using Simple Password | if set to true, allows simpler password to be set for user and skip the rigorous validation that would usually take place |
| | private bool using Simple Generator | Set to true for app to generate a simple password, which admin can then send ot user |  
| | private int base Simple Generator Length | The base length for a simple generated password, which is random. Should be 4 digits |
| | private int udf Simple Generator Length | Udf length for simple generated password, which is random. Will be discarded if less than 4 digits |

Attribute that stores the hosts a user is allowed to log in from. Can be IP addresses or host names. (We’ll need to call helper function to validate these names). These supercede group settings Should have two indices
  - hosts
  - address 21











































 
