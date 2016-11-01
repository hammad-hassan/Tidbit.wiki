# Welcome to the Tidbit wiki!

## Topics Covered
- [Custom Modules](#custom-modules)
   - [Custom Fields](#custom-fields)
   - [Relate Fields](#relate-fields)
   - [Control Field Data](#control-field-data)
- [Handling Relationships](#handling-relationships)
- [Using Sugar's Default ID Generation Method](#using-sugars-default-id-generation-method)

***

# Custom Modules
To generate data for Custom Modules go to [Tidbit/config/config.php](https://github.com/hammad-hassan/Tidbit/blob/master/config/config.php) locate [$modules](https://github.com/hammad-hassan/Tidbit/blob/master/config/config.php#L47) array and place the custom module entry in the respective order.

```php
$modules = array(
    ...
    '<ModuleName>' => N
    ...
);
Where N = Number Of Records To Generate
```

This will create N records against your module.

## Custom Fields
Note that the records created just by adding the Module Name in the $modules array would generate values based on types it contains e.g. if the data type of a field is varchar it would generate a Name as value for the field.* In case you want to skip populating the field or use a predefined value, go to [Tidbit/config/data](https://github.com/hammad-hassan/Tidbit/tree/master/config/data) and create a file **ModuleName.php**.

*To see the complete list of types and expected default values check [Tidbit/config/data/DefaultData.php](https://github.com/hammad-hassan/Tidbit/blob/master/config/data/DefaultData.php).

## Examples
### Predefined Values
For Example if I have a Custom Module named **rt_Tracker** and I want to set **xyz** as a value to field **abc**. The Code in Tidbit/config/data/rt_Tracker.php would be.
```php
$GLOBALS['dataTool']['rt_Tracker']['abc'] = array('value' => "'xyz'");
```

### Dependent Values
If the value of a field depends on the value of another field **"same"** index is used. Like in **EmailAddresses** Module **email_address_caps** contains same value as the field **email_address** but all in Upper Case so the syntax would be:
```php
$GLOBALS['dataTool']['EmailAddresses']['email_address_caps'] = array('same' => 'email_address', 'toUpper' => true);
```

### Skipped Values
To make Tidbit skip generating value for a field we can use the **skip** option. So that when the field's skip flag is true Tidbit returns empty string as its value and it empty strings don't get included in the insertion query.

```php
$GLOBALS['dataTool']['MyModule']['skipped_field'] = array('skip' => true);
```

### Prefixes and Suffixes
Using SeedData you are limited to not using concatenation. However, you can still use **suffix** and **prefix** options.
```php
$GLOBALS['dataTool']['MyModule']['prefixed_field'] = array(
    'list' => 'possible_values_array', 
    'prefix' => 'myprefix_'
);
```
Same is the case with Suffix
```php
$GLOBALS['dataTool']['MyModule']['suffixed_field'] = array(
    'list' => 'possible_values_array', 
    'suffix' => 'mysuffix_'
);
```

## Relate Fields
Dealing with Flex Relate Fields or such types we use the **related** option to imply that the field contains an ID that directs to a record in another module. 
```php
$GLOBALS['dataTool']['MyModule']['related_id'] = array('related' => array('module' => 'Leads'));
```
You cannot add more than one module name in the related field.

## Control Field Data
If field contains custom data e.g. a Phone field contains data in a specific format comprising different factors like area code. To generate such fields data, you can define a custom data type and refer it in the config/data file. Custom data types are stored in the form of classes. To make a custom type see the example given below.

Let's assume, we have to add field type **my_field** for field **MyField** in a custom module **MyModule**
```php
// in Tidbit/config/data/MyModule.php
// Define MyField as follows
$GLOBALS['dataTools']['MyModule']['MyField'] = array('my_field' => true);
```
Go to [Tidbit/src/FieldData](https://github.com/hammad-hassan/Tidbit/tree/master/src/FieldData) and create file MyField.php

```php
// Add namespace
namespace Sugarcrm\Tidbit\FieldData;
// Declare Class
class MyField
{
    // Declare Properties (optional)
    // Declare a get method
    public static getData()
    {
        // do calculations
        return $someValue;
    }
}
```

Now to use the class we need to include and call it in the [Tidbit/src/DataTools.php](https://github.com/hammad-hassan/Tidbit/blob/master/src/DataTool.php) file.
```php
// use the namespace declared above
use Sugarcrm\Tidbit\FieldData\MyField;

// go to the handleType() method and add the following check 
if (isset($typeData['my_field'])) {
    return "'" . MyField::getData() . "'";
}
```

***
# Handling Relationships
In Tidbits [config.php](https://github.com/hammad-hassan/Tidbit/blob/master/config/config.php) $modules array contains modules whose data is to generated, and to generate relationship data $tidbit_relationships array is used. An entry is created for the module and the entry contains an array containing arrays of relationships of the module.
Let's assume we have a module MyModule containing a relationship with Accounts Module.
In config.php 
```php
// Tidbits Relationship Array Containing Relationship Data of MyModule
$tidbit_relationships['MyModule'] = array(
    array(
        // Name of the Relationship Table
        'table' => 'table_name',
        // Name of Field Containing IDs of MyModule
        'self' => 'my_module_id',
        // Name of Field containing related Module's IDs
        'you' => 'accounts_id'
        // No. of relationships should be created for same $bean.
        'ratio' => 1,
    ),
);
```

***
# Using Sugar's Default ID generation method
IDs of the Data generated using Tidbits has specific format i.e. seed-ModuleName{{Random Number}}. It doesn't matter if you make an entry in the config/data/ file because Tidbit call its own methods to generate IDs of all the data, it doesn't include the ID field in the **handleType()** method so any changes in the data file won't be effective. In order to generate default Sugar IDs we need to replace the default method with it's own method calls. The following changes are required.

In [Tidbit/src/DataTools.php](https://github.com/hammad-hassan/Tidbit/blob/master/src/DataTool.php)
```php
// Locate the generateId method
public function generateId($includeCustomId = false)
{
    ...
    // Replace the line
    $this->installData['id'] = $this->coreIntervals->generateTidbitID($this->count, $this->module);
    // with this
    $this->installData['id'] = "'" . create_guid() . "'";
    ...
}
```
Now data generated for modules will contain the default Sugar IDs.
To generate Default IDs for relationship data go to [Tidbit/src/Core/Relationships.php](https://github.com/hammad-hassan/Tidbit/blob/master/src/Core/Relationships.php)
```php
// Locate generateRelID method
public function generateRelID($relTable)
{
    ...
    // Replace this
    return sprintf('%s-%d%d', static::PREFIX, $GLOBALS['baseTime'], $this->relationshipCounters[$relTable]);
    // With this
    return create_guid();
    ...
}
```



