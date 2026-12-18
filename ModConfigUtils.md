ModConfigUtils is a custom library used by Skulk for its config files. You can import it to any class by putting this at the very top:
`import me.korbyntalks.modConfigUtils.*;`

As far as I know of, this is the only library available that runs on Indev 20100223 that allows you to read, write, and create config files easily.


## Making your first Config File
### Preparation
Firstly, create a new class anywhere in your project tree. It can be named whatever you want. For simplicity, we will go with `Config.java`.

Inside your newly created class, start by making a new static String variable and assign a new `ConfValue()` to it. Be sure to import modConfigUtils.Value first.
```
public static String myCoolConfigValue = new Value().ConfValue("myCoolConfigValue", 1);
```
Lets break down what we just put in. We declare a new static String with the name "myCoolConfigValue", standard stuff. Then we assign a new `Value().ConfValue()` with the name set to "myCoolConfigValue" and the base value set to `1` which will default to an integer. You can put in Doubles or Floats as well if desired.

### Creating the Config File
Once that is done, we create a new method that we run as soon as our mod starts up. Lets do that real quick;
```
public static void initializeConfig() throws IOException {
     modConfigUtils.initializeModConfig("myModName");

     if(!modConfigUtils.configValueExists(myCoolConfigValue, "myModName")) {
          modConfigUtils.createConfigValue(myCoolConfigValue, "myModName");
     } else {
          myCoolConfigValue = modConfigUtils.readConfigValue(myCoolConfigValue, "myModName");
     }
}
```
Now what in the world did we just put in? Well let me break it down for you 🕺 wait...no, not that kind of break down.

Firstly we create a new static void called "initializeConfig", which throws an `IOException` if that is thrown at any point for whatever reason. Then we run a method from ModConfigUtils called [`initializeModConfig()`](https://github.com/KorbynTalks/Skulk/wiki/ModConfigUtils#initializemodconfigstring-modname), this simply creates your config file inside your Minecraft instances Config folder if it doesn't exist. Then we run an if statement checking if our config value exists inside our config file, if it doesn't create it, otherwise read what is in the config file already and put what is read in our variable.

Now we just run this new method inside our mods `onInitialize()` method in our initialization class...
```
public void onInitialize() {
     try {
          Config.initializeConfig();
     } catch (IOException e) {
          throw new RuntimeException(e);
     }
}
```
...and we should be good to go! Once you start your game a new file will appear inside your Config folder with your new config value we added earlier. And we should be able to change it in the file (for example, from 1 to 256) and read it using [`readConfigValue()`](https://github.com/KorbynTalks/Skulk/wiki/ModConfigUtils#readconfigvaluestring-value-string-modname) and it will show the new value we set in the file (including the text, but we can just filter it and only leave out decimals and numbers).

## Reference
#### modConfigUtils.java
### initializeModConfig(String modName)
Creates a new Config file inside the Minecraft instances Config directory with your mods name (if it doesn't exist). 

Example usage:
```
public static void initializeConfig() throws IOException {
     modConfigUtils.initializeModConfig("myModName");
}
```
```
public void onInitialize() {
     try {
          Config.initializeConfig();
     } catch (IOException e) {
          throw new RuntimeException(e);
     }
}
```

### createConfigValue(String value, String modName)
Creates a Config value. If it already exists inside the Config file, it will do nothing, however you should probably check if it is there with configValueExists(value, modName) to prevent Log Spam.

Example Usage:
```
public static String sensitivity = new Value().ConfValue("Sensitivity", 0.25);

public static void initializeConfig() throws IOException {
     if(!modConfigUtils.configValueExists(sensitivity, "myModName")) {
          /* -> */ modConfigUtils.createConfigValue(sensitivity, "myModName"); /* <- */
     } else {
          sensitivity = modConfigUtils.readConfigValue(sensitivity, "myModName");
     }
}
```

### readConfigValue(String value, String modName)
Reads a value from the Mod's Config file.
This returns the full line from the Config file, so you will have to remove the "name" from the value manually. For example, You call readConfigValue() for your value "sensitivity", which in the file is set to 0.25. It will bring back this:
`Sensitivity: 0.25`
Then you do something like
`Double.parseDouble(sensitivity.replaceAll("[^0-9.]", ""));`
to get rid of the name from the beginning so you can use the value as an actual Double.

Example Usage:
```
public static String sensitivity = new Value().ConfValue("Sensitivity", 0.25);

public static void initializeConfig() throws IOException {
     if(!modConfigUtils.configValueExists(sensitivity, "myModName")) {
          modConfigUtils.createConfigValue(sensitivity, "myModName");
     } else {
          sensitivity = /* -> */ modConfigUtils.readConfigValue(sensitivity, "myModName"); /* <- */
     }
}
```
```
public static double grabSensitivity() {
        double finalValue;

        try {
            finalValue = Double.parseDouble(sensitivity.replaceAll("[^0-9.]", ""));
        } catch (NumberFormatException e) {
            finalValue = 0.25;
        }

        if(finalValue > 2.00) {
            finalValue = 2.00;
        } else if(finalValue < 0.01) {
            finalValue = 0.01;
        }

        return finalValue;
    }
```

### writeConfigValue(String value, Object newValue, String modName)
Sets a new value to the existing value you wish to change.
This sets a new value to the Config value you specified. For example, you want to change the value "Improved Mouse Control" from what it was before (lets say it was 1) to 0, and you have your value stored in a variable called "improvedMouse".
You can do so by doing something like this:
`writeConfigValue(improvedMouse, 0, YourMod.MOD_ID)`

This is useful for in-game Config screens.
Please note, you may have to run `readConfigValue(value, modName)` for your value again to see the changes.

Example Usage:
```
private void toggleIntConfig(int confSettingInt, String confSetting) {
        if(confSettingInt == 0) {
            try {
                /* -> */ modConfigUtils.writeConfigValue(confSetting, 1, YourMod.MOD_ID); /* <- */
                Config.initializeConfig();
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        } else {
            try {
                /* -> */ modConfigUtils.writeConfigValue(confSetting, 0, YourMod.MOD_ID); /* <- */
                Config.initializeConfig();
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        }
    }
```

### configValueExists(String value, String modName)
Checks if a Config value exists inside the Config file.

Example Usage:
```
public static String sensitivity = new Value().ConfValue("Sensitivity", 0.25);

public static void initializeConfig() throws IOException {
     if(/* -> */ !modConfigUtils.configValueExists(sensitivity, "myModName") /* <- */) {
          modConfigUtils.createConfigValue(sensitivity, "myModName");
     } else {
          sensitivity = modConfigUtils.readConfigValue(sensitivity, "myModName");
     }
}
```

#### Value.java
### ConfValue(String valueName, double/float/int baseValue)
Simply returns a String with your values name and base value with some formatting so that it can be used easily with ModConfigUtils methods.

Example Usage:
```
public static String sensitivity = new Value().ConfValue("Sensitivity", 0.25);
```

#### utils.WorkingDirectory.java
### Get()
Returns Minecraft's current working directory as a Path.