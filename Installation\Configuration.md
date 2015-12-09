## Config.cfg 
***
### Email Settings 
|Key            |Description                           |
|---------------|--------------------------------------|
|SMTPEmailFrom  |The "From" field in the Email         |
|EmailTo        |Email will be sent the alert          |
|SMTPServer     |Smtp Server Hostname, IP              |
|SMTPLogin      |Smtp Username, Login                  | 
|SMTPPass       |Smtp Password                         |
|Send_Email     |0=Disable sending email/1=Enabled it  |

### Sensors Settings
|Key            |Description                           |
|---------------|--------------------------------------|
|SensorList     |A list of senators to be monitored, each name separated by space. |

### Sensor Setting Keys
|Key            |Description                           |Value Kind                      |
|---------------|--------------------------------------|------------------------------- |
|SENSOR_[MYSENSORNAME]|Set a description for the sensor|String|
|SENSOR_[MYSENSORNAME]_WARN|Set the warning value|Integer (Number)|
|SENSOR_[MYSENSORNAME]_CRIT|Set the critical value|Integer (Number)|
|SENSOR_[MYSENSORNAME]_POWEROFF|Threshold value, when exceeded the computer shuts down.|Integer (Number)|
|SENSOR_[MYSENSORNAME]_CANPOFF|If enabled powers off the machine  when the sensor exceeds the value from SENSOR_[MYSENSORNAME]_POWEROFF.|(0=Disabled/1=Enabled)|
|SENSOR_[MYSENSORNAME]_SEWARNING|Send email for Warnings?|(0=Disabled/1=Enabled)|
|SENSOR_[MYSENSORNAME]_KEY|Key that stores the value of the reading for this sensor|String|

### Tips
SENSOR_[MYSENSORNAME]_KEY and sensor name can be found by running the command:

`sensors -u -A`