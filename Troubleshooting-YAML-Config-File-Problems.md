# Troubleshooting YAML Config File Problems

You should edit with a fixed width font, so you can see the alignment. It helps to have an editor that color codes the YAML. Some even allow you to collapse levels. Here are some editors that are good.

- VS Code
- Notepad++ 

If you have problems look for [MSG ERR...] type statements in the boot messages. 

Some errors may cause a crash or reboot. Look for the messages before the crash. 

### Pin is already used

### Skipping Key <key_name> indent ...

This is due to a key being indented improperly. We use 2 spaces per level, but you can use any amount. FluidNC will display with 2 spaces. Each key in a group must have exactly the same indent. Check to see if any are miss aligned. Search for the key name in the error message.