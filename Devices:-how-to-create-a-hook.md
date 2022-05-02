Available hooks: `value_change`.\
Available fields: 
- string `device_id` - The ID of the related device. 
- string `device_value` - The value of the related device.

An example `main.php` file might look like this:
```
<?php 
    $device_id    = HOOK['device_id'];
    $device_value = HOOK['device_value'];

    // Construct class
    $device       = new \HomeoPi\Devices\Device($device_id);
    
    // Set the name of the device to the current date and time
    $device->setProperty('name', date('Y-m-d H:i:s'));
?>
```