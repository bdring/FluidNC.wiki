# Troubleshooting YAML Config File Problems

### Editing the file

You should edit with a fixed width font, so you can see the alignment. It helps to have an editor that color codes the YAML. Some even allow you to collapse levels. Here are some editors that are good.

- VS Code
- Notepad++ 

If you have problems look for [MSG ERR...] type statements in the boot messages. 

Some errors may cause a crash or reboot. Look for the messages before the crash. 

### Be sure you are using the correct YAML

### View the config file on the ESP32

Use the **$localfs/Show=<filename>** command to view the file

Example: $Localfs/Show=config.yaml

### Pin is already used

Each pin can only be used once. Search for the pin in the file.

### Skipping Key <key_name> indent ...

example
```
[MSG:ERR: Skipping key steps_per_mm indent 8 thisIndent 4]
```

This is due to a key being indented improperly. We use 2 spaces per level, but you can use any amount. FluidNC will display with 2 spaces. Each key in a group must have exactly the same indent. Check to see if any are miss aligned. Search for the key name in the error message.