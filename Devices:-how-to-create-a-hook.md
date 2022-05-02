Available hooks: `devices/value_change`.\
Available fields: 
- string `device_id` - The ID of the related device. 
- string `device_value` - The value of the related device.

An example `main.php` file might look like this:
```
<?php 
    // Construct class
    $device = new \HomioPi\Devices\Device($HOOK->device_id);
    
    // Set the name of the device to the current date and time
    $device->setProperty('name', date('Y-m-d H:i:s'));

    // Get hook data (use an empty array as fallback if no data was found)
    $data = $HOOK->getData() ?? array();
    
    // Add this change to the array
    array_push($data, "Device {$device->getProperty('name')} was changed!");

    // Save the data
    $HOOK->setData($data);
?>
```